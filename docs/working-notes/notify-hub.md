# Notify hub

**Status:** Done — live at `notify.vyoh.gg` since 2026-10-10, all five chunks
landed. Scoped 2026-10-09; chunk 1, the scaffold, landed the same day, and
chunks 2 to 5 the day after. Engram sends, and status.vyoh.gg did until 2026-12-29. vyoh.gg's price
drops are planned, and nothing there posts yet.

Engram decides when a followed show's new episode is ready, and vyoh.gg will
decide when a wishlist game drops in price. Delivering either is the same
problem: a Discord webhook URL to keep secret, a message that must not arrive
twice, a burst that should arrive as one. This service solves it once, for
every project.

The contract senders post to, and the rule for what earns an alert at all, are
shared across projects and live in commonplace's `notify-hub.md`. This note is
the implementation.

## Settled

- **2026-10-09 — Built before any sender delivers.** Engram had a Discord
  sender half-planned inside it; the owner chose the hub first, so nothing is
  built only to be replaced. Engram's alerts wait in its `alert` table until
  chunk 5.
- **2026-10-09 — A tenant of its own on the shared box**, at
  `notify.vyoh.gg`, rather than a route inside an existing app: a route in
  Engram would tie vyoh.gg's alerts to Engram's uptime. Senders reach it over
  its public URL, since containers on the box do not share a network.
- **2026-10-09 — Engram's stack.** TypeScript, Fastify, Drizzle and zod, with
  Postgres in its own compose stack, per the box's one-cluster-per-project
  rule. NestJS weighed and not taken: one route and a delivery loop do not
  need its modules. Dependencies pinned to the exact versions Engram's
  lockfile resolved.
- **2026-10-09 — It cannot report the box being down.** Nothing on the box
  can. ~~The status page's alerts go through healthchecks.io for that reason,
  not through here.~~ ~~Replaced 2026-10-10: the status page posts here like any
  other source, from GitHub Actions. When it cannot reach the hub its workflow
  fails, and GitHub's email is the box-down alert.~~ Replaced 2026-12-29: pulse
  tells it, from the second server.

## What it does

- **Delivers a `(source, key)` once.** A repeat post is a no-op, so senders
  retry freely and scheduled checks re-send on every run.
- **Holds every Discord webhook URL**, one per source, so each project has its
  own channel and none holds a URL. A URL is a credential and never reaches a
  log.
- **Collapses bursts.** Messages from one source arriving close together go
  out as one.
- **Records what it delivered**, so "did it tell me?" has an answer.

## Chunk 1 · The scaffold

Landed 2026-10-09: pnpm, TypeScript at Engram's strictness, Biome, Vitest, the
`:cc` scripts, `buildApp` with injected dependencies, `/health` and `/ready`,
the error handler that never echoes, Postgres on `127.0.0.1:55433` for
development, and the supply-chain posture — install scripts denied by
default, AI-config paths force-tracked.

## Chunk 2 · Accepting messages

`POST /messages`, authenticated per source, and a `message` table unique on
`(source, key)`. Landed 2026-10-10, settling:

- **The secret names the source.** A post carries `authorization: Bearer
  <secret>`, and the secret maps to one source; the body has no `source`, and
  one that names a source is refused, so a leaked secret cannot post under
  another project's name. Every configured secret is compared in constant
  time, not just until the first match.
- **Sources come from the environment**, one `SOURCE_<NAME>_SECRET` each —
  `SOURCE_ENGRAM_SECRET` is the source `engram` — so adding or rotating one
  is one line of `.env`. A secret under 32 characters, one with anything but
  printable ASCII — a header could not carry it intact — or two sources
  sharing one stops the boot and names the variable, never the value. None
  set, and the hub boots and refuses every post. Chunk 3 adds a Discord URL
  per source beside each.
- **A message is `key`, `title`, and optionally `body` and `url`**, strict:
  a misspelt field is refused with the path, not silently dropped. Discord's
  limits bound them — 256 characters of title, 2000 of body — and a key has
  no whitespace and at most 200 characters. None may hold NUL, which Postgres
  would refuse with a 500, a blank body is stored as none, and a url is
  normalised so a space reaches Discord as `%20`. A request is capped at
  16 KB.
- **The secret is checked before the body is read**, as Engram's ingest
  route does, so a caller without one is refused as that whatever it sent.
- **Every accepted post answers 202 `{ duplicate }`**, a repeat included,
  since a sender's only question is whether the hub has it. A refused secret
  is 401 and logs the scheme and lengths only — the scheme only when it looks
  like one, since a header that is the bare secret has no space.

Run end to end against the local database the same day: the first post of a
key was written, the second answered `duplicate: true`, a wrong secret 401.

## Chunk 3 · Delivering

A loop in the process that sends what is undelivered, collapsing a source's
burst once it has been quiet for a short window, marking each message
delivered after Discord accepts it, and leaving it for the next pass when
Discord refuses or rate-limits. A test command posts one message to check a
URL before any real alert exists.

Landed 2026-10-10, settling:

- **Each source's webhook is `SOURCE_<NAME>_DISCORD_URL`**, beside its
  secret, and must be a Discord webhook — https, `discord.com`,
  `discordapp.com`, `canary.` or `ptb.discord.com`, `/api/webhooks/` with or
  without an API version — so a typo cannot post alerts to some other host.
  One with no secret beside it is a misspelt name and stops the boot. A
  source with no webhook keeps its messages, accepted and held, and a pass
  never reads them; every boot logs which sources have none. Each source with
  one is read on its own, at most 100 rows a pass, so no source's backlog —
  a webhook refused for days — can crowd out the others.
- **Every 15 seconds, a pass**, never two at once, started in `server.ts`
  rather than `buildApp` so no test can reach Discord. A source goes out once
  it has been quiet for 60 seconds, so a burst arrives as one post, or once
  its oldest message has waited five minutes, so a steady stream is late
  rather than held for ever. Each message is an embed — title, body, url, the
  time it arrived — up to Discord's ten embeds and 6000 characters a post,
  with `allowed_mentions` empty so a title can never ping anyone.
- **What Discord answers decides what happens.** A 2xx marks the batch
  delivered. Anything that is the webhook's trouble rather than the
  message's counts nothing and leaves that source for the next pass while the
  others carry on: no answer, a 5xx, a 429, or a 401, 403 or 404 — a webhook
  deleted or rotated before `.env` caught up. A 429 Discord marks global ends
  the pass for everyone. Any other 4xx is about what was sent: the batch is
  retried a message at a time, so one bad message does not count against the
  rest, and the one Discord refuses alone has an attempt counted. After five,
  the hub stops trying; the row keeps `last_status` to say why.
- **Shutdown waits for a pass in flight**, so a send is recorded before the
  database closes rather than going out again after the restart.
- **The URL is never logged.** The sender returns a status, not an error,
  and every log line names the source.
- **`pnpm discord:test <source>`** posts one embed to that source's channel —
  `docker compose exec api node dist/discord-test-cli.js <source>` on the
  box.

Run against the local database the same day, with Discord stubbed: a refused
two-message batch was split, the good message marked delivered and the bad
one held with one attempt and `last_status` 400; and 600 older rows from a
source with no webhook did not keep either from being sent.

## Chunk 4 · Deploying

An image built in CI and pulled on the box, the compose stack, a loopback
port asked of the box, the nginx vhost and certificate for `notify.vyoh.gg`,
DNS, and `/srv/notify/.env` by hand. Whether its data earns a backup is
decided here: it is a delivery log, not a record.

Built 2026-10-10, and live the same day:

- **The image** (`Dockerfile`) runs migrations on boot, then the server, as
  the `node` user, with a health check on `/health`. Built and smoked in CI
  against a real Postgres before it is pushed to `ghcr.io/sergeantjonas/notify`
  as `sha-<commit>` and `main` (`.github/workflows/ci.yml`), which also fails
  a run whose migrations do not match the schema. Run locally the same day
  against the development database: migrated, ready, 390 MB.
- **`compose.prod.yaml`**: Postgres with no published port, the API on
  `127.0.0.1:2013` — free on the box when asked the same day — and memory
  limits of 512m and 256m. Each source's two variables are listed there as
  well as in `.env`, since Compose passes only what it is told to.
- **`deploy/nginx/notify.vyoh.gg.conf`**: plain HTTP for certbot to upgrade,
  and a 32 KB body ceiling so nothing larger is spooled on its way to the
  API's own 16 KB refusal.
- **`scripts/deploy.sh`** mirrors Engram's: the manifest checked before the
  box is touched, the ops surface copied and never `.env`, pull and
  `up --wait`, loopback then public smoke, and a prune scoped to this repo's
  images. `/health` names the service, because without the vhost nginx
  answers `notify.vyoh.gg` from another tenant's server block, whose own
  health check says `ok` too.
- **No backup.** The senders keep what they decided until the hub has taken
  it — Engram marks an alert delivered only after a 202 — so losing this
  database loses its duplicate history and the messages accepted but not
  yet sent — at most five minutes' worth while every webhook works, more for
  a source whose webhook is missing or refused — not a record. The volume survives every deploy.
- **DNS** for `notify.vyoh.gg` points at the box, both families, checked the
  same day against Engram's records.

Going live, 2026-10-10:

- `/srv/notify` made by root and owned by `deploy`, like the other tenants;
  `.env` written on the box, 0600, its password and Engram's secret drawn
  from `openssl rand -hex 32` there and never printed, the webhook pasted in
  by the owner.
- The vhost installed and certbot run by the owner.
- The `notify` package came out of its first CI run public, so the box —
  which holds no GHCR login — pulls it as it pulls Engram's.
- `scripts/deploy.sh` put `sha-458223f` up: both containers healthy, the
  migrations applied on boot, the loopback and public smokes passed, and an
  unauthenticated post answered 401. `discord-test-cli.js engram` on the box
  reached the channel.

## Chunk 5 · Engram sends

Engram drains its `alert` table to `POST /messages`, which is chunk 5 of
Engram's `episode-alerts.md`.

Deployed 2026-10-10 in Engram's `sha-485209d`, with `SOURCE_ENGRAM_SECRET`
copied into `/srv/engram/.env` as `NOTIFY_SECRET`. From Engram's container,
over the public name: `/health` answered 200, a post with no secret 401, and
an empty body under Engram's secret 400, so the secret is accepted and nothing
was queued. Nothing on the hub's side changed for it. A test alert from
Engram reached the channel at 16:13 that day.

## The second sender

status.vyoh.gg posted when a site went down or came back, until 2026-12-29.
Since then [pulse](https://github.com/sergeantjonas/pulse) checks the sites and
posts to Discord itself. Its two variables here,
`SOURCE_STATUS_SECRET` and `SOURCE_STATUS_DISCORD_URL`, went into
`compose.prod.yaml` on 2026-10-10 and into `/srv/notify/.env`. Its first message
arrived 2026-10-17. By 2026-12-24 the hub had delivered 105 from it and 31 from
Engram, with none left undelivered.
