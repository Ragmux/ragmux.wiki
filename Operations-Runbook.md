# Operations Runbook

Second-day tasks for a running Ragmux, whichever shape it's deployed in — see
[Deployment Recipes](Deployment-Recipes) if you haven't picked one yet.

**Which Compose file.** Every bare `docker compose` command below — and
`scripts/backup.sh` / `scripts/restore.sh`, which call `docker compose` themselves —
targets whatever `COMPOSE_FILE` says, or `docker-compose.yml` alone if it's unset.
Deployment Recipes 3–5 tell you to set `COMPOSE_FILE` in `.env` once for exactly this
reason; if you skipped that, add the matching flags to every command on this page
yourself:

| Layout | Add |
|---|---|
| Recipe 1/2 — all-in-one (default) | nothing |
| Recipe 3 — split | `-f docker-compose.split.yml` |
| Recipe 4 — ParadeDB | `-f docker-compose.paradedb.yml` |
| Recipe 5 — replicas | `-f docker-compose.split.yml -f docker-compose.scale.yml` |

Getting this wrong on a running split or ParadeDB install is not cosmetic:
`docker compose stop ragmux` without the matching flags (or `COMPOSE_FILE`) targets
the default all-in-one service definition **under the same project name**. It can stop
your real gateway, and a follow-up `up -d` can recreate it as a fresh, empty all-in-one
deployment while the split stack's `postgres` and `backup` containers sit orphaned —
see [Moving between layouts](Deployment-Recipes#moving-between-layouts) if that
already happened.

## 1. Back up

`scripts/backup.sh` runs `pg_dump` in custom format and picks the layout itself from
the Compose services it can see: `split` when a `postgres` service exists (this is
also what the ParadeDB recipe looks like to it — same shape, different image), `aio`
otherwise. That detection only works if `docker compose` is already pointed at the
right file — see the Compose-file note above.

```bash
scripts/backup.sh
# or: make backup
```

Env: `BACKUP_DIR` (default `./backups`), `KEEP_DAYS` (`14`; `0` keeps everything),
`LAYOUT` (`auto` / `split` / `aio`), `INCLUDE_SECRET_KEY`, `SECRET_KEY_DIR`.

**`SECRET_KEY` isn't part of the dump unless you ask for it, and a dump without it is
not a usable backup** — it decrypts every provider credential stored in the database;
restore it and the gateway comes back with model connections it can't use. Either set
`INCLUDE_SECRET_KEY=1` (written to `<name>.key`, mode `600`, preferably to a
`SECRET_KEY_DIR` other than `BACKUP_DIR` so a stolen disk doesn't hand over both at
once) or keep the key backed up separately and reliably.

Scheduled alternative: the Compose `backup` profile —
`docker compose --profile backup up -d`, `prodrigestivill/postgres-backup-local`,
`BACKUP_SCHEDULE` (default `@daily`).

## 2. Restore

`scripts/restore.sh --yes <dump>` — refuses to do anything without `--yes` (prints
its plan and exits `2` instead). It verifies the dump (`pg_restore --list`), stops the
gateway, runs `pg_restore --clean --if-exists --no-owner --no-privileges`, hands
ownership of the restored tables to `APP_ROLE` (default `ragmux_app` — `pg_restore`
runs as the superuser, and without this handover the gateway can neither read the
tables nor apply the next migration, which needs `ALTER TABLE`), restarts the gateway
and waits on `/healthz`. With `ADMIN_USER` and `ADMIN_PASSWORD` set in the
environment it also logs in and prints `migrations_version` from
`/admin/api/system`; without them it stops at the healthy gateway and skips that
check.

```bash
scripts/restore.sh --yes backups/ragmux-20260919-120000.dump
# or: make restore FILE=backups/ragmux-20260919-120000.dump YES=1
```

Without `YES=1` (or `--yes`), `make restore` and the script only print the plan —
every table in the target database is dropped and replaced by the dump's content, so
that gate is deliberate.

## 3. Disaster-recovery drill

Run this quarterly and before any major upgrade — full checklist:
[Backup and restore](https://ragmux.com/docs/backup-restore/#disaster-recovery-drill).

- `scripts/backup.sh` on production (or grab the latest scheduled dump).
- Bring up a scratch stack (`COMPOSE_PROJECT_NAME=ragmux-drill`, different ports).
- `scripts/restore.sh --yes <dump>` with production's `SECRET_KEY`; time it — that's
  your RTO.
- Once, restore **without** the key — see the decryption failure, so the team knows
  what "lost the key" looks like before it happens for real.
- Tear the drill stack down.

## 4. Rotate `SECRET_KEY`

Back up first and keep the dump with the *old* key — a dump taken before rotation
still needs it. Then stop the gateway, run `ragmux rotate-key --new <64-hex>` with the
**current** `SECRET_KEY` still in the environment (it re-encrypts every stored
provider credential in one transaction), put the new key where the gateway reads it,
and only then start it back up. Add your layout's `-f` flags to every `docker compose`
call below if `COMPOSE_FILE` isn't set (see the note at the top of this page).

```bash
scripts/backup.sh
docker compose stop ragmux
NEW_KEY=$(openssl rand -hex 32)
docker compose run --rm ragmux rotate-key --new "$NEW_KEY"
# rotate-key: re-encrypted 3 model connection(s); start the gateway with the new SECRET_KEY
echo "$NEW_KEY"
```

**Edit `.env` and set `SECRET_KEY` to the value just printed, before running anything
else.** The gateway refuses to start with the old one once rotation has committed —
pasting the whole block above without stopping here is the mistake to avoid. Then:

```bash
docker compose up -d ragmux
```

With several replicas, all of them move to the new key at the same time — a replica
still holding the old one can't decrypt what a rotated one just wrote. If the gateway
starts with the wrong key it refuses outright
(`SECRET_KEY does not match the one this database was written with`); nothing is
lost, put the right key back.

## 5. Upgrade

```bash
docker compose pull && scripts/backup.sh && docker compose up -d
```

(add your layout's `-f` flags, or rely on `COMPOSE_FILE` — see the note at the top of
this page)

Migrations run at gateway start, under an advisory lock so only one replica applies
them. During a rolling update, `/readyz` compares the applied schema against what the
binary embeds — **in one direction only** (ADR-001):

| Applied vs. embedded | `/readyz` |
|---|---|
| database unreachable | `503`, `"status":"db unavailable"` |
| behind | `503`, `"status":"migrating"` |
| equal | `200` |
| ahead | `200`, with a `degraded` entry in the body |

A replica that's fallen behind the new schema can't serve and drops out of rotation; a
replica still running old code against an already-migrated schema keeps serving
instead — that's the point of the `degraded` entry rather than a `503` for it too:
failing it would empty the fleet the moment the first new pod migrates the database.

**Alert on the schema-ahead `degraded` entry persisting past the deploy window, not on
any `degraded` entry appearing.** The `degraded` array carries a second, unrelated
reason: a RAG store configured for `search_backend: pg_search` on a server without
`pg_search` installed (a plain split layout, [Deployment Recipes](Deployment-Recipes)
recipe 3, without the ParadeDB image of recipe 4) adds its own entry and keeps it
there permanently — that one has nothing to do with a deploy and never clears on its
own. Match on the schema-ahead wording, or the response body's `migrations` exceeding
`expected_migrations`, rather than on `degraded` being non-empty.

This depends on migrations staying additive and non-narrowing. A migration that drops
or renames a column, narrows a type, or adds a constraint or unique index to an
*existing* column breaks an old replica still serving against the new schema, and
needs a staged expand/contract rollout instead of a single migration — see
[Scaling](https://ragmux.com/docs/scaling/#readyz-during-a-rolling-upgrade).

## 6. Retention

`LOG_RETENTION_DAYS` (default `90`) and `AUDIT_RETENTION_DAYS` (default `365`) — `0`
keeps rows forever. An hourly job deletes what's past them; with several replicas, one
leader runs each pass (`pg_try_advisory_lock`), the others skip it — see
[PgBouncer](#9-pgbouncer) below for what this needs from a pooler in front.

## 7. Metrics and traces

`METRICS_ENABLED=true` **refuses to start without `METRICS_TOKEN`** unless
`METRICS_LISTEN` binds a loopback address — the metric set names every project and
model and reports per-project spend, so an unauthenticated `/metrics` would hand that
out for free.

```bash
METRICS_ENABLED=true
METRICS_TOKEN=$(openssl rand -hex 24)
```

`METRICS_TOKEN` is the practical choice for every recipe on this wiki — they all run
the gateway in a container, and a `METRICS_LISTEN=127.0.0.1:9090` binds *the
container's own* loopback, unreachable from the host or from Prometheus next to it.
`METRICS_LISTEN` on a loopback address only helps when you run the bare `ragmux`
binary directly on a host next to Prometheus, outside any of these recipes — there, a
token adds nothing.

Traces go out over OTLP/HTTP; bring up a Collector with the overlay:

```bash
docker compose -f docker-compose.yml -f docker-compose.otel.yml up -d
# split or scaled layout, where several replicas export into one Collector:
docker compose -f docker-compose.split.yml -f docker-compose.otel.yml up -d
```

Full metric set and trace configuration:
[Observability](https://ragmux.com/docs/observability/).

Since 0.4.2, chat completion spans carry the OpenTelemetry GenAI attributes
(`gen_ai.operation.name`, `gen_ai.provider.name`, `gen_ai.request.model`,
`gen_ai.response.model`, `gen_ai.response.finish_reasons`,
`gen_ai.usage.cache_read.input_tokens`); no prompt or completion text is exported.
**`gen_ai.system` is deprecated** in favour of `gen_ai.provider.name`. Both are emitted
in 0.4.2 and `gen_ai.system` is removed in a later release, so move any trace dashboard
or query over to `gen_ai.provider.name` now.

## 8. What to alert on

- **`increase(ragmux_metrics_series_dropped_total[1h]) > 0`.** The series cap has no
  eviction: once it's full, every *new* legitimate series (a project created today, a
  model added today) is refused from then on. Existing series keep updating, so
  nothing looks broken until someone goes looking for the new project's numbers and
  they aren't there.
- **Budget exhaustion approaching.** Watch `ragmux_budget_used_ratio{project}`, the share
  of the project's tightest token budget already used; `RagmuxBudgetNearlyExhausted`
  fires above `0.9` for five minutes. `ragmux_limits_denied_total{reason=~"budget_daily|budget_monthly"}`
  is the second signal — by the time it's non-zero, requests are already being turned
  away.
- **`/readyz`'s schema-ahead `degraded` entry persisting past the deploy window** —
  see [Upgrade](#5-upgrade) above for why this has to be the *schema-ahead* reason
  specifically. `/readyz` still returns `200` while `degraded`, so nothing pages on it
  by itself; this is the one alert here you have to wire up yourself. A RAG store
  configured for `pg_search` on a server without it adds its own, permanent
  `degraded` entry that isn't a deploy signal — alerting on any non-empty `degraded`
  array pages forever on a split install with `pg_search` selected somewhere.

A ready-made Prometheus rule file covering the gateway being down or unready, 5xx and
upstream error rates, a stuck ingest backlog, dropped metric series, budgets nearly
exhausted and retention lag ships with the repository as
[`deploy/prometheus/alerts.yaml`](https://github.com/Ragmux/ragmux/blob/main/deploy/prometheus/alerts.yaml)
(from v0.4.2). Load it as a starting point and tune the thresholds to your traffic.

Full metric reference: [Observability](https://ragmux.com/docs/observability/).

## 9. PgBouncer

Retention's leader lock is a session-scoped advisory lock — it needs **session
mode**. In transaction mode the lock can't be held across statements, but every
retention step is an idempotent `DELETE ... WHERE created_at < cutoff`, run in batches
of 5000 rows per statement, so nothing breaks; several replicas just each run a redundant pass.

pgx v5 (the gateway's driver) prepares and caches statements per connection; in
transaction mode a cached statement can land on a connection that never prepared it.
Either stay on session mode, or disable the cache in the connection string:

```
DATABASE_URL=postgres://user:pass@pgbouncer:6432/ragmux?default_query_exec_mode=exec&statement_cache_capacity=0
```

---

## Next

- [Deployment Recipes](Deployment-Recipes) — the layouts these tasks apply to.
- [Troubleshooting](Troubleshooting) — a rotation, restore or upgrade that didn't go
  as expected.
- [Security Hardening](Security-Hardening) — locking down a public installation
  beyond what's here.
