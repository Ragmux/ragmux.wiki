# Architecture Overview

This page answers "why is it built this way," without reading the code. For the file
surface itself, the repository is linked throughout — start at
[github.com/Ragmux/ragmux](https://github.com/Ragmux/ragmux) if you want to go further
than a package name and a responsibility.

## The shape

Ragmux is one binary and one PostgreSQL database (with the `pgvector` extension). No
Redis, no separate vector database, no message queue — the job queue for document
ingestion is the `documents` table itself, polled by workers rather than pushed to by a
broker.

The cost of that choice is that everything scales with what PostgreSQL can do, and a
replica restart mid-ingestion relies on the table's own state rather than a broker
re-delivering a message. The payoff is an operator surface with one moving part to back
up, monitor and reason about failure in — there's no second datastore that can drift out
of sync with the first, and no broker to lose messages from.

## Life of a request

`POST /v1/chat/completions` runs through a fixed pipeline:

1. **Auth and project selection.** The bearer key resolves to a principal and a project:
   directly for a project key, or — for a gateway key — narrowed from the set of
   projects it's granted, by the `X-Ragmux-Project` header, the key's default project, or
   a lone grant. Every later step acts on that project's model connection, RAG store and
   limits.
2. **Connection and provider adapter.** The project's model connection is loaded and
   handed to the matching provider adapter (OpenAI, Anthropic, Gemini, DeepSeek, Ollama,
   or a custom OpenAI-compatible endpoint).
3. **Limit check.** Requests-per-minute, tokens-per-minute and the daily/monthly budgets
   are checked here — **before** RAG retrieval runs. A request that's about to be
   rejected shouldn't first spend an embedding call finding context for an answer it will
   never produce.
4. **System prompt and RAG injection.** The project's `system_prompt` is injected first;
   if the project has a linked RAG store, the last user message is embedded, the store is
   searched, and the resulting passages are injected as additional context ahead of the
   upstream call.
5. **Provider call.** The adapter sends the (now-augmented) request upstream, as a single
   JSON response or an SSE stream depending on what the client asked for.
6. **Response normalization.** Whatever shape the upstream provider actually returned is
   translated back into the OpenAI schema, so every provider looks the same to the
   client.
7. **Accounting.** Token counts, estimated cost, the request log row, metrics and the
   trace span are all recorded after the response is known — win, error, or a client that
   disconnected mid-stream all pass through the same accounting path.

## Package map

| Package | Responsibility |
|---|---|
| `gateway` | Serves the OpenAI-compatible `/v1` API: auth, project routing, RAG injection, the request pipeline above |
| `provider` | Translates OpenAI-shaped requests into each upstream provider's own format and back |
| `rag` | Document parsing, chunking, ingestion workers, retrieval, reranking |
| `limits` | Per-project rate limits, token budgets, usage counters |
| `store` | The persistence layer: PostgreSQL schema, migrations, credential encryption, pgvector and lexical search |
| `admin` | The management REST API and the embedded dashboard |
| `auth` | Dashboard login sessions, password hashing, login rate limiting, and the single source of truth for what each role may do |
| `metrics` | A dependency-free Prometheus registry and text exposition |
| `tracing` | OTLP/HTTP span export over the standard library |
| `obs` | The metric set itself, its labels, and the HTTP middleware that records them |
| `maintenance` | The periodic retention job that trims request logs |
| `pricing` | The built-in price table (`prices.json`) behind cost estimates |
| `netguard` | Keeps outbound provider calls away from private and local networks (SSRF protection for operator-entered base URLs) |
| `bm25` | The ParadeDB BM25 analyser/tokenizer configuration |

## State

Everything lives in one PostgreSQL database: users, model connections (credentials
encrypted at rest), projects, documents (stored as `bytea`, so any document can be
re-parsed later), chunks, and their vectors. Each embedding width gets its own
`chunk_embeddings_<dims>` table with an HNSW index, created lazily on the first ingest at
that dimension. Alongside that: request logs, usage counters, and the audit log.

Schema changes are 15 SQL migrations
([`internal/store/migrations/`](https://github.com/Ragmux/ragmux/tree/main/internal/store/migrations)),
applied at startup under an advisory lock so concurrent replicas don't race each other.
They're written to be **additive and
non-narrowing** by design — no migration drops a column or narrows a type — which is what
lets an old replica keep serving traffic against a newer schema during a rolling update
(see ADR-001 below).

## Deployment topologies

Three image variants, one underlying schema:

- **All-in-one** — gateway and PostgreSQL (with `pgvector`) in one container. Simplest to
  run; single-instance by design, since it owns its own database.
- **`-app` (gateway only)** — a distroless image with no database inside, pointed at your
  own `DATABASE_URL`. This is what scales horizontally: several gateway replicas against
  one external PostgreSQL.
- **ParadeDB variant** — the same layouts with `pg_search` (BM25) available alongside
  `pgvector`, for the lexical half of hybrid retrieval.

Concrete commands and compose files for each are on
[Deployment Recipes](Deployment-Recipes).

## Design invariants

Behavioral rules the codebase and its tests hold to, regardless of which part of the
system you're reading:

1. An API key can never exceed its owner's role — the effective grant is scopes
   intersected with the owner's *current* role, so demoting or deactivating a user
   immediately narrows every key they hold.
2. A management key is accepted only from the `Authorization` header, never a cookie.
3. Account-takeover actions — changing a password, resetting someone else's, minting or
   editing a management key — require an interactive session.
4. An unknown key leaks nothing: the `401` body is identical whether the key never
   existed or just isn't usable right now; only a known-but-unusable key gets a `code`.
5. Usage history is never silently lost: a key or user with attributed request logs
   cannot be deleted, only revoked or deactivated.
6. Client-chosen URLs never inherit operator exemptions — `ALLOW_PRIVATE_UPSTREAMS` and
   `PRIVATE_UPSTREAM_ALLOWLIST` apply to a connection's `base_url`, never to an
   `image_url` a client passes in.
7. Cost is always an estimate, never presented as a bill.
8. A retrieval failure never drops the request — an unavailable reranker or search
   backend falls back to the fused order or to `pgvector`, and the fallback is logged.
9. A wrong `SECRET_KEY` is caught at startup, not as a per-request decryption failure;
   a key that can't open the credentials already stored is never persisted.
10. Metric and span labels are bounded by installation size, not by traffic — never
    derived from a header, error message, file name, query string, user agent or IP; spans
    never carry message content, queries, retrieved passages, system prompts or
    credentials.

## Decisions on record

The maintainers number the architecture decisions they take. The foundational ones are
described in the sections above rather than repeated here: one PostgreSQL database with
`pgvector` and no second datastore ([The shape](#the-shape)), the all-in-one image next to
the scalable `-app` image ([Deployment topologies](#deployment-topologies)), provider
adapters that all answer in the OpenAI schema ([Life of a request](#life-of-a-request)),
BM25 through `pg_search` as an optional backend with a `pgvector` fallback, and
credentials encrypted at rest under `SECRET_KEY` ([State](#state)). The decisions below
are the ones whose effect you can observe from the outside.

- **ADR-001 — `/readyz` treats an old replica as ready under a newer schema.** A rolling
  update briefly has old and new code running against the migrated schema together; the
  old two-way version check made every old replica answer `503` and get pulled from the
  load balancer, turning a zero-downtime deploy into an outage. Now only a *stale* schema
  (older than the binary expects) returns `503` — a newer schema returns `200` with a
  `degraded` note, relying on migrations staying additive.
- **ADR-002 — a metric series ceiling that's hit drops new series loudly.** The
  Prometheus registry caps cardinality (`MaxSeries`) without evicting old series, so once
  full, every genuinely new series (a new project, a new model) is silently dropped
  forever. The ceiling behavior stays, but hitting it is now an `Error`-level log line and
  a counter, not silence.
- **ADR-003 — `viewer` can mint its own gateway key.** Roles gate the *admin* surface, not
  `/v1` usage — the documented role matrix was wrong, not the code. Spend by a `viewer` is
  controlled through project and key sub-limits, revocation, or deactivation, not through
  role.
- **ADR-004 — the dropped `custom_openai` catch-all price row is removed by a one-time
  migration**, scoped to `source = 'builtin'` rows only, rather than by a general
  "delete whatever the shipped price table no longer lists" mechanism. That general
  mechanism was reviewed and found safe against *this* kind of data loss (an
  operator-edited row survives as `source = 'user'`), but it was rejected anyway: it would
  let anyone who edits `prices.json` delete a built-in row across every installation on
  any future rename, and an empty file could wipe every built-in row at once.
- **ADR-005 — image-fetch saturation returns `429`, with a soft per-tenant share.** A flood
  of image downloads for one request could exhaust the whole process's fetch capacity;
  the fix caps concurrency and returns `429` (a capacity signal, not a `5xx` failure) with
  `Retry-After`, and a soft fair-share rule stops one busy tenant from starving another
  without ever revoking slots already in flight.

## What is deliberately not there

- OCR for scanned PDFs.
- SSO / OIDC login.
- A monetary budget system — budgets operate on tokens; cost is estimate-only.
- An import tool for pre-0.1 (pre-PostgreSQL) databases.
- A cache breakpoint for the gateway's own system-prompt and RAG-context injection.
- Gemini explicit caching (`cachedContents`) — it needs a stateful resource, which doesn't
  fit the stateless passthrough model the rest of the providers use.
- Horizontal scaling of the all-in-one image — it owns its own PostgreSQL, so it's
  single-instance by construction; scale out with the `-app` image instead.
