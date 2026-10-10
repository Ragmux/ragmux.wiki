# Deployment Recipes

Five ways to run Ragmux, roughly in order of how much infrastructure you want to
operate yourself. Recipe 1 is the same container [Quickstart](Quickstart) walks
through step by step; this page is for picking a shape, not for the first login.

Each recipe: when to reach for it → commands → required `.env` → how to verify it
came up → where to go next.

## 1. Single container (`docker run`)

**When:** the fastest path, nothing to clone — the gateway and its own PostgreSQL 17
+ pgvector in one container (`Dockerfile.aio`). Evaluation, a single host, a small
team that doesn't want to operate a database.

```bash
docker run -d --name ragmux \
  -p 127.0.0.1:8765:8765 \
  -e SECRET_KEY="$(openssl rand -hex 32)" \
  -v ragmux-data:/data \
  ragmux/ragmux:latest
```

State is the `ragmux-data` volume plus `SECRET_KEY`: `/data/pg` is the PostgreSQL
cluster (`PGDATA`), `/data/ragmux` holds the `secret.key` fallback if `SECRET_KEY`
isn't passed in (back that up too, then). PostgreSQL has no TCP listener inside the
container — 8765 is the only port.

**`.env`:** none required; `SECRET_KEY` is strongly recommended.

**Verify:**
```bash
curl localhost:8765/healthz
```

**Next:** can't be scaled — see recipe 5. Want your own PostgreSQL instead — recipe 3,
but moving there from data you already have here is a backup-and-restore, not a
Compose file swap; see [Moving between layouts](#moving-between-layouts) below.

## 2. Compose, default layout

**When:** the same all-in-one image, managed through Compose instead of `docker run`
— the default once you've cloned the repo. Adds an optional scheduled-backup
service.

```bash
git clone https://github.com/Ragmux/ragmux.git && cd ragmux
cp .env.example .env
# set SECRET_KEY=$(openssl rand -hex 32) in .env
docker compose up -d
```

`docker-compose.yml` runs one service, `ragmux` (port `127.0.0.1:8765:8765`, volumes
`ragmux-data:/data` and `ragmux-pgsocket:/var/run/postgresql`), plus an optional
`backup` profile (`prodrigestivill/postgres-backup-local:17`, reaching the embedded
Postgres over the shared socket):

```bash
docker compose --profile backup up -d
```

**`.env`:** nothing required; `SECRET_KEY` recommended.

**Verify:**
```bash
curl localhost:8765/healthz
```

**Next:** [Operations Runbook](Operations-Runbook) for backups, upgrades, rotation.
Need your own PostgreSQL or more than one replica — recipe 3, but see
[Moving between layouts](#moving-between-layouts) below before you switch Compose
files on a running install.

## 3. Split layout — your own PostgreSQL

**When:** an existing or managed PostgreSQL, a database you want to back up and
upgrade on its own schedule, or the prerequisite for scaling the gateway
independently.

```bash
git clone https://github.com/Ragmux/ragmux.git && cd ragmux
cp .env.example .env
# .env needs SECRET_KEY, POSTGRES_PASSWORD, RAGMUX_DB_PASSWORD
docker compose -f docker-compose.split.yml up -d
```

`docker-compose.split.yml` runs `ragmux` (the distroless `-app` image, `Dockerfile`),
`postgres` (`pgvector/pgvector:pg17`) and the same optional `backup` profile. On the
database's first start, `docker/postgres-init/01-ragmux.sh` / `01-ragmux.sql` create
the least-privilege role `ragmux_app`, which the gateway connects as —
`POSTGRES_PASSWORD` (the superuser) is only used for that init step, plus backups and
restores. The gateway container is stateless; all state is the `pgdata` volume plus
`SECRET_KEY`.

**`.env`** (all three are `:?`-required — Compose refuses to start without them):
`SECRET_KEY`, `POSTGRES_PASSWORD`, `RAGMUX_DB_PASSWORD`. Also add
`COMPOSE_FILE=docker-compose.split.yml` — Compose only reads `docker-compose.yml` by
default, and every command in [Operations Runbook](Operations-Runbook) and every
script (`scripts/backup.sh`, `scripts/restore.sh`) assumes plain `docker compose`
targets *this* stack. Setting it once here means you don't have to add `-f` to every
command by hand later — see the warning at the top of the Operations Runbook.

**Verify:**
```bash
curl localhost:8765/healthz
```

**Next:** BM25 lexical search — recipe 4 (same volume, just an image swap). Several
replicas — recipe 5.

## 4. ParadeDB (BM25 lexical retrieval)

**When:** hybrid or BM25 search on top of vector search for a RAG store
(`search_backend: pg_search`).

```bash
docker compose -f docker-compose.paradedb.yml up -d
```

Identical to the split layout — same volumes, same environment variables, same
`ragmux_app` role — with one image swapped: `postgres` is
`paradedb/paradedb:latest-pg17`, pinned by digest, carrying `pg_search` (BM25) next to
`pgvector`. **Coming from recipe 3, this is an image swap and a restart on the same
`pgdata` volume, plus one manual SQL step** — no dump/restore, no reprocessing
documents, existing chunks and embeddings are untouched. (Coming from recipe 1 or 2
instead, `pgdata` doesn't exist yet — see
[Moving between layouts](#moving-between-layouts) below.)

The Postgres init hooks only run on an empty data volume, so on your existing `pgdata`
the `pg_search` extension and its grants are not created by the swap. Run the idempotent
script once, after the new stack is up:

```bash
docker compose -f docker-compose.paradedb.yml exec postgres \
  psql -v ON_ERROR_STOP=1 -U ragmux -d ragmux -f /ragmux-init/02-extensions.sql
```

Skip it and the BM25 backend stays unavailable; stores set to `pg_search` fall back to
`pgvector`. The extension is detected at startup, so restart the gateway afterwards. Then
set a RAG store's `search_backend` to `pg_search` in the dashboard.
Tuning chunking, hybrid search and reranking: [RAG Cookbook](RAG-Cookbook).

**`.env`:** the same three as recipe 3 — `SECRET_KEY`, `POSTGRES_PASSWORD`,
`RAGMUX_DB_PASSWORD` — plus `COMPOSE_FILE=docker-compose.paradedb.yml` for the same
reason as recipe 3.

**Verify:**
```bash
curl localhost:8765/healthz
```

**Next:** [RAG Cookbook](RAG-Cookbook) for tuning search once it's running.

## 5. Several replicas

**When:** more throughput or high availability for the gateway. **The all-in-one
image can't do this** — PostgreSQL runs inside it, so a second replica would start a
second, empty database on its own volume. Start from the split layout (recipe 3).

```bash
# .env needs SECRET_KEY, POSTGRES_PASSWORD and RAGMUX_DB_PASSWORD — the SAME
# SECRET_KEY on every replica, or none of them can read what the others wrote
docker compose -f docker-compose.split.yml -f docker-compose.scale.yml \
    up -d --scale ragmux=3
```

`docker-compose.scale.yml` is an overlay, not a standalone file. It drops
`container_name` (`!reset null`) and overrides the fixed host port (`!override`) —
either alone stops `--scale` from working — adds an `nginx:1.27-alpine` `proxy`
service (config `docker/nginx/ragmux.conf`) that round-robins across the replicas,
sets `TRUST_PROXY_HEADERS=true`, `stop_grace_period: 90s` for a clean shutdown
sequence, and the ingestion lease variables that coordinate replicas working the same
document queue: `INGEST_LEASE`, `INGEST_POLL_INTERVAL`, `INGEST_MAX_ATTEMPTS`,
`MAX_PENDING_DOCUMENTS`.

**The proxy is not the only way in unless you make it so.** The overridden `ports:`
entry (`"8765"`, no host IP) still publishes *every* replica on an ephemeral host port
on all interfaces — `docker ps` shows them. Anyone who can reach the host directly can
hit a replica past the proxy and forge `X-Forwarded-For`, which `TRUST_PROXY_HEADERS`
then trusts for login rate limiting and the audit log (the exact scenario
[Behind a reverse proxy](#behind-a-reverse-proxy) below warns about). Set
`TRUSTED_PROXY_CIDRS` to the Compose network so only the proxy's traffic is honoured
(`docker network inspect <project>_default` shows the subnet), and firewall the host
if the published replica ports shouldn't be reachable at all.

**`.env`:** the same three as recipe 3, `COMPOSE_FILE=docker-compose.split.yml:docker-compose.scale.yml`
(Windows: `;` instead of `:` — Compose's path separator follows the OS, and a `:`
there is read as one bad filename), `TRUSTED_PROXY_CIDRS=<compose network>`, plus every replica must share one
`SECRET_KEY` — a replica that starts with a different or missing key can't decrypt
the provider credentials the others wrote (fails to boot; see
[Troubleshooting](Troubleshooting)).

**Verify:**
```bash
docker compose -f docker-compose.split.yml -f docker-compose.scale.yml ps
curl localhost:8765/healthz
```

**Next:** [Operations Runbook](Operations-Runbook) for what changes operationally
with several replicas — retention, the ingestion queue, rolling upgrades.

---

## Moving between layouts

All-in-one (volume `ragmux-data`, `/data/pg`) and split/ParadeDB (volume `pgdata`) are
**different volumes**. Switching Compose files on a running install does not migrate
data into the new one — it starts a second, empty database next to it, or, if the
`-f` flags don't match what's already running under that Compose project name, it can
tear down and replace the live stack (see the warning at the top of
[Operations Runbook](Operations-Runbook)). Moving from recipe 1 or 2 to recipe 3 or 4
(or back) is always a backup and restore, never just a Compose file change:

```bash
scripts/backup.sh                                # on the OLD layout, while it's still up
docker compose down                              # stop the OLD layout — add its own -f flags first if it wasn't the default

export COMPOSE_FILE=docker-compose.split.yml     # every command below targets the NEW layout instead
docker compose up -d                             # bring it up on its own fresh volume
scripts/restore.sh --yes <dump>                  # restore onto it — same SECRET_KEY in .env as before
```

`export` only sets `COMPOSE_FILE` for the current shell — add the same line to `.env`
afterward (recipe 3/4 already tell you to) so it sticks for every later command,
including the ones in [Operations Runbook](Operations-Runbook). Skipping the `down`
step, or restoring before switching `COMPOSE_FILE`, leaves `docker compose` still
pointed at `docker-compose.yml`: the restore then lands back in the old all-in-one
volume instead of the new one, and the new stack stays empty. Full steps, including
the `secret.key`-fallback case (no `SECRET_KEY` set on the old all-in-one install):
[Moving between layouts](https://ragmux.com/docs/backup-restore/#moving-between-layouts).

**Split ↔ ParadeDB (recipe 3 ↔ recipe 4) is the one exception** — both use the same
`pgdata` volume and the same `ragmux_app` role, so switching between
`docker-compose.split.yml` and `docker-compose.paradedb.yml` is an image swap and a
restart: no dump/restore, no reprocessing documents. Going from split to ParadeDB adds
one manual step on the existing volume, running `02-extensions.sql` once (see recipe 4).

## Which image

Three variants, published to Docker Hub and GHCR with identical tags:

| Image | Dockerfile | Used by |
|---|---|---|
| `ragmux/ragmux:<version>` / `:latest` | `Dockerfile.aio` | recipes 1–2 |
| `ragmux/ragmux:<version>-app` / `:latest-app` | `Dockerfile` | recipes 3, 5 |
| `ragmux/ragmux:<version>-paradedb` / `:latest-paradedb` | `Dockerfile.aio.paradedb` | recipe 4's all-in-one equivalent — recipe 4 itself reaches ParadeDB through the split layout's `postgres` image instead |

`:latest` (and its `-app` / `-paradedb` siblings) is for trying Ragmux out. Pin a
version or a manifest digest for anything you deploy.

## Verify the image

Images from **v0.3.1 onward** are signed with [cosign](https://docs.sigstore.dev/)
(keyless, through the release workflow's GitHub OIDC identity):

```bash
cosign verify ghcr.io/ragmux/ragmux:<tag> \
  --certificate-identity-regexp '^https://github.com/[Rr]agmux/ragmux/.github/workflows/release.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

A successful run prints the certificate identity, which must be `release.yml` in
this repository for a `v*` tag. The same check works against
`docker.io/ragmux/ragmux:<tag>` — the registry every recipe above actually pulls
from — since Docker Hub carries the identical signed manifest; only the registry
host in the command changes. All three variants are signed the same way, and the
signature covers every floating tag pointing at the same manifest digest — pin to
that digest to guard against a tag being moved later. Details:
[Security](https://ragmux.com/docs/security/).

## Behind a reverse proxy

Every recipe above binds `127.0.0.1:8765` — put a TLS-terminating reverse proxy
(nginx, Caddy, Traefik) in front for anything beyond local evaluation, then:

- `TRUST_PROXY_HEADERS=true` and `TRUSTED_PROXY_CIDRS=<proxy network>` — without the
  CIDR restriction, anyone who can reach the gateway directly can spoof the address
  used for login rate limiting and the audit log.
- `SECURE_COOKIES=true`, or send `X-Forwarded-Proto` from the proxy so the gateway
  can mark the session cookie `Secure` itself.
- Forward the original `Host` header — cookie-authenticated writes to `/admin/api`
  check it against `Origin`.
- Turn response buffering **off** for `/v1/` — the gateway already sends
  `X-Accel-Buffering: no` for SSE streaming, but a proxy other than nginx may need it
  set explicitly, and the proxy's read timeout must outlast your longest completion.

Full variable reference:
[Configuration](https://ragmux.com/docs/configuration/#behind-a-reverse-proxy).

## Kubernetes notes

A plain `Deployment`, no `StatefulSet`, no volume — the all-in-one image isn't used
here (it can't scale, see recipe 5). Readiness on `GET /readyz`, liveness on
`GET /healthz`, `SECRET_KEY` from a `Secret`. `/readyz`'s rolling-update behavior
(ADR-001) matters here specifically:

- A replica whose applied schema is **behind** what the binary expects returns
  `503 migrating` — it can't serve yet.
- A replica whose applied schema is **ahead** (an old pod, a newer schema already
  migrated by a new one) returns `200` with a `degraded` entry in the body — it keeps
  serving. That's what keeps a rolling update from emptying the fleet the moment the
  first new pod migrates the database.

**A third, unrelated reason can add a `degraded` entry too, and it has nothing to do
with a rollout:** a RAG store configured for `search_backend: pg_search` on a server
that doesn't have `pg_search` installed (a plain split layout, recipe 3, without
recipe 4's ParadeDB image) reports itself there as well, permanently, not just during
a deploy. Alert on the schema-ahead reason specifically, not on any `degraded` array —
see [Operations Runbook](Operations-Runbook#5-upgrade).

Full walkthrough, including which kind of migration breaks this guarantee:
[Operations Runbook](Operations-Runbook#5-upgrade),
[Scaling](https://ragmux.com/docs/scaling/#readyz-during-a-rolling-upgrade).

## Observability overlay

```bash
docker compose -f docker-compose.yml -f docker-compose.otel.yml up -d
# split layout, the usual case with several replicas:
docker compose -f docker-compose.split.yml -f docker-compose.otel.yml up -d
# scaled layout (recipe 5):
docker compose -f docker-compose.split.yml -f docker-compose.scale.yml \
    -f docker-compose.otel.yml up -d --scale ragmux=3
```

Adds an `otel/opentelemetry-collector-contrib` service (config `otel-collector.yaml`)
that the gateway exports OTLP/HTTP traces to; layers onto any of the recipes above,
including the scaled one. Setup and what it buys you:
[Operations Runbook](Operations-Runbook#7-metrics-and-traces).
