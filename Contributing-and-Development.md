# Contributing and Development

House rules, issue etiquette and the pull request checklist live in
[CONTRIBUTING.md](https://github.com/Ragmux/ragmux/blob/main/CONTRIBUTING.md) — read
that first. This page is the part specific to Ragmux: what to install, what the local
loop looks like, and the contract (additive migrations) a pull request is expected
to respect.

## Prerequisites

**Go 1.27.1+** (`go.mod` requires go 1.27.1) and **Docker**
— Docker only for the local Postgres, not for running the gateway itself; `make run`
builds a plain binary.

## The loop

```bash
git clone https://github.com/Ragmux/ragmux.git && cd ragmux
make dev-db     # pgvector Postgres on localhost:5433 (docker-compose.dev.yml)
make test       # unit + end-to-end tests, against that database
make run        # builds and runs on :8765 against ragmux_test (TEST_DATABASE_URL)
```

Working on the ParadeDB (`pg_search`) path instead: `make dev-db-paradedb` brings up a
second Postgres on `localhost:5434` (`docker-compose.dev.paradedb.yml`, one port up so
both databases can run at once), and `make test-paradedb` runs the same suite against
it. The capability-gated BM25 tests skip themselves on the plain database and only run
here — a change to `internal/store` search code isn't proven until both targets pass.

## Tests

Tests read `TEST_DATABASE_URL` — the Makefile defaults it to
`postgres://ragmux:ragmux@localhost:5433/ragmux_test?sslmode=disable`, `make dev-db`'s
own connection string — and each test creates its own throwaway schema, so the whole
suite runs in parallel against one server. **They are skipped, not failed, when the
variable is unset**, so check that your tests actually ran rather than trusting a green
`go test` on a machine with no database up.

## What CI runs

Everything below is what `.github/workflows/ci.yml` runs on every pull request; a green
local run before pushing saves a round-trip:

```bash
gofmt -l .                  # must print nothing
go vet ./...
golangci-lint run ./...     # v2, config in .golangci.yml
govulncheck ./...
make test
make test-paradedb          # CI runs this as a separate job, against a ParadeDB service
node --check /tmp/dash.js   # after extracting web/index.html's inline <script> block
promtool check rules deploy/prometheus/alerts.yaml   # when you touch the alert rules
```

The workflow has more jobs than the commands above. `test` carries the formatting, vet, lint and
`govulncheck` steps, the test suite and the dashboard syntax check; `test-paradedb` is the same suite against ParadeDB;
`alert-rules` runs `promtool check rules` on `deploy/prometheus/alerts.yaml` (CI uses the
`promtool` inside the Prometheus image, so there is nothing to install to match it); and
`locale` compares full-text lexemes between the all-in-one and the split PostgreSQL
servers, because Turkish case folding depends on each database's locale. A `docker` job
builds all three Docker images (`Dockerfile`, `Dockerfile.aio`, `Dockerfile.aio.paradedb`)
without pushing them, so a change that breaks one of the builds still fails CI even though
`make test` never touches Docker. On pull requests, `docs-sync-reminder` also warns
(without failing) when the change touches files that ragmux.com copies into its docs. Touching the
dashboard's inline script in `web/index.html`: the `node --check` step above is what
actually catches a syntax error in it — `make test` never parses that file.

## Repository layout

```
cmd/ragmux/           entrypoint, HTTP server, admin bootstrap
internal/config/      environment configuration
internal/store/       PostgreSQL schema, migrations, encryption, pgvector search
internal/provider/    OpenAI-compatible, Anthropic, Gemini, Ollama adapters + embedders + rerankers
internal/rag/         parsing, chunking, ingestion worker, retrieval, reranking
internal/gateway/     /v1 proxy, RAG injection
internal/limits/      per-project rate limits, token budgets, usage counters
internal/admin/       /admin REST API + dashboard hosting
web/                  dashboard (index.html, vanilla JS) and its fonts, embedded in the binary
docker/aio/           entrypoint of the all-in-one image (Postgres + gateway supervision)
```

That's the short version; the rest of the tree — including `auth`, `metrics`, `tracing`,
`obs`, `maintenance`, `netguard` and `bm25`, which the table above leaves out — is on
[Architecture Overview](Architecture-Overview#package-map), whose table isn't exhaustive
either.

## Images

Three `make` targets, three Dockerfiles, same gateway binary each time:

| Target | Dockerfile | What it builds |
|---|---|---|
| `make docker-build` | `Dockerfile.aio` | All-in-one: gateway + embedded PostgreSQL. What `docker-compose.yml` runs. |
| `make docker-build-app` | `Dockerfile` | Gateway only, distroless, no database — the image that scales to several replicas. |
| `make docker-build-paradedb` | `Dockerfile.aio.paradedb` | All-in-one on ParadeDB (`pg_search` + `pgvector`) instead of plain `pgvector`. |

`VERSION` comes from `git describe`; override it with `make docker-build VERSION=...` if
you need a specific tag on a local build.

## Schema changes

Migrations are embedded SQL files under
[`internal/store/migrations/`](https://github.com/Ragmux/ragmux/tree/main/internal/store/migrations),
applied at startup under an advisory lock so concurrent replicas don't race each other.
Add a new file numbered one past the last one — **never edit a migration that has
already shipped** — `TestMigrationNumbersUniqueAndContiguous` fails the build on a gap or
a duplicate number, so there's nothing to update by hand for the numbering itself.

The contract that matters is **additive**: no migration may drop a column, rename one,
or narrow a type. That's what lets an old replica keep serving correctly against a
schema a newer replica has already migrated during a rolling update (see
[Architecture Overview → ADR-001](Architecture-Overview#decisions-on-record)). A change
that genuinely needs one of those — dropping a column that's no longer read, say —
needs a staged expand/contract rollout across releases instead of a single migration;
raise it as a design question before writing the SQL.

A constraint or unique index added to an *existing* column is not forbidden — `0014`
adds one to `api_keys` — but it needs care: it can reject rows an old, still-serving
replica tries to write during a rolling update, which the additive contract above does
not by itself protect against. Check what the column can already hold before adding one.

## How decisions are recorded

The maintainers number the architecture decisions they take and never delete a reverted
one. A handful of the decisions currently in force are summarized on
[Architecture Overview → Decisions on record](Architecture-Overview#decisions-on-record).
If your change touches behavior one of them covers, say so in the pull request.

## Pull requests

Open an issue first for a feature — not for a typo, a broken link or an obviously wrong
default, which can go straight to a pull request. A behavior change belongs in
`CHANGELOG.md` under `Unreleased`, and the pull request description says where the test
for it lives. The full checklist — commit style, licensing, one topic per pull request —
is in [CONTRIBUTING.md](https://github.com/Ragmux/ragmux/blob/main/CONTRIBUTING.md).

## Security issues

Don't open a public issue for a vulnerability. See
[SECURITY.md](https://github.com/Ragmux/ragmux/blob/main/SECURITY.md) for how to report
one and which versions still receive fixes.

---

## Next

- [Architecture Overview](Architecture-Overview) — the package map and the design
  invariants a change is expected to hold.
- [Operations Runbook](Operations-Runbook) — what running the thing you just built
  looks like day to day.
