# Troubleshooting

Symptom → cause → fix, grouped by where the error shows up. If you're chasing a specific
status code, search this page for it.

## 1. Gateway `/v1` errors

Every `/v1` error uses the OpenAI-style envelope: `{"error":{"message","type","code"[,"scope"]}}`.

- **`401 invalid_api_key`, no code.** Nobody recognises this key. The body is
  deliberately vague — an unknown key shouldn't leak anything about whether a project
  or key with that shape ever existed.
- **`401` with `key_revoked` / `key_expired` / `key_owner_inactive`.** Only for
  `sk-user-…` gateway keys — a `sk-proj-…` project key never carries these codes. Fix:
  mint a new key; if it expired, renew it; if the owner is deactivated, either
  reactivate the user or mint a key from a different account.
- **`403 project_not_granted`.** The `X-Ragmux-Project` header names a project this key
  has no grant for, or the key has no grants at all. "That project doesn't exist" and
  "you have no grant for it" answer identically, so a probing client can't learn which
  project IDs exist.
- **`400 project_required`.** The key is granted to more than one project and none was
  named. The `X-Ragmux-Projects` response header lists the names to choose from.
- **`403 insufficient_scope`.** The key's scope doesn't cover this call. Gateway keys
  carry `chat`, `models`, `embeddings`, `retrieve` and `rerank`; management keys carry `read`, `write`, `admin` and `keys`.
- **`429` with `rate_limit_rpm` / `rate_limit_tpm`** (`type: rate_limit_exceeded`) **or
  `budget_daily` / `budget_monthly`** (`type: insufficient_quota`). The `scope` field
  says which layer rejected it — `project` or `key` — whichever is tighter. A
  `Retry-After` header is always present.
- **`429 image_fetch_saturated`.** The process-wide image download queue is full — a
  resource limit, not an outage (see ADR-005). Wait out `Retry-After`, raise
  `IMAGE_FETCH_MAX_CONCURRENT`, or send fewer images per request. See
  [Provider Setup → Images](Provider-Setup#images) for how the concurrency ceiling and
  per-tenant share work.
- **`500` `model connection unavailable`.** The project has no model connection, or the
  one it has isn't healthy. Test the connection from the Models screen — see
  [Provider Setup](Provider-Setup).
- **`502 upstream_error`, or the provider's own status passed through.** A provider
  error body Ragmux can parse is relayed with that provider's own `type` and `code`. A
  body that can't be parsed (an HTML error page, say) keeps its status too; the message
  becomes the raw text, cut to 512 bytes, with type `upstream_error`.
  A 4xx status stays as it is, so a `400` from the provider stays a `400 upstream_error`.
  Among the 5xx statuses, `503` and `504` are kept too — both mean "retry later" rather
  than "broken" — and so is Anthropic's `529 overloaded`, which becomes `503`. Any other
  5xx becomes `502`. Whatever the status, a `Retry-After` the provider sent (seconds or an
  HTTP date) is passed on to the client; a malformed one is dropped. A transport failure
  (connection reset, oversized stream) has no upstream status to relay and becomes a plain
  `502 upstream_error`. A
  request that times out is different again: **`504` with `type: timeout`**, never
  `502`.

## 2. Admin API errors

- **`403 session_required`.** Changing your own password, resetting someone else's, and
  minting a management key all require an interactive dashboard session — an API key
  can't do these.
- **`409 key_in_use`.** A key with attributed request history can't be deleted; revoke
  it instead.
- **`409 user_has_attributed_usage`.** Same idea for a user: deactivate rather than
  delete.
- **`422 store_quota`.** This file would put the store over quota (the message names
  the document or byte count exceeded). In a multi-file upload this is **not atomic**:
  files earlier in the same request are already written and already enqueued for
  ingestion before the one that trips the quota gets rejected — re-uploading the whole
  batch ingests those again. Only the file that tripped the quota is skipped.
- **`409 builtin_price`.** A built-in price row can't be deleted — edit it or reset it.
- **`409 no_builtin_price`.** `reset` was called on a row that has no shipped
  counterpart to reset to — `reset` only works on a row with a shipped default.
- **`409`, no code — "cannot remove the last active admin".** The last active
  administrator can't be demoted or deactivated.
- **`400`, no code — "you cannot deactivate your own account"** (and its sibling, "you
  cannot delete your own account").
- **`401`, `"authentication required"` (type `unauthorized`)** — not signed in. **`403` `"cross-site request rejected"`** —
  the CSRF check failed. **`403` `"insufficient role"`** — signed in, wrong role for
  this endpoint. A project you're not a member of answers **`404`**, not `403` — so
  membership can't be probed from the error alone.

## 3. Startup failures

The process won't come up:

- **`DATABASE_URL (or DATABASE_URL_FILE) is required (e.g. postgres://user:pass@host:5432/ragmux?sslmode=disable)`.**
- **`SECRET_KEY must be 64 hex characters (32 bytes); generate one with: openssl rand -hex 32`.**
- **`SECRET_KEY does not match the one this database was written with`.** The most
  common serious failure. The first replica to start seals a canary into
  `instance_settings`; every later startup checks against it. Causes: `SECRET_KEY` was
  never set (each replica then generates its own `DATA_DIR/secret.key`), a dump was
  restored onto a machine with a different key, a rotation was applied to only one
  node, or the data volume was deleted. Fix: start with the original key, or, with the
  original key still in the environment, move the database to a new one with
  `ragmux rotate-key` (see [Operations Runbook → Rotate SECRET_KEY](Operations-Runbook#4-rotate-secret_key)).
- **`upgrade stored provider keys (is SECRET_KEY the right one?)`.** Re-sealing
  credentials stored before 0.2.3 failed on startup — almost always the wrong
  `SECRET_KEY`.
- **`METRICS_ENABLED without METRICS_TOKEN would publish per-project usage and spend
  unauthenticated; set METRICS_TOKEN or bind METRICS_LISTEN to a loopback address`.**
  `METRICS_ENABLED=true` refuses to start without one or the other.
- **`ADMIN_PASSWORD: <reason>; set a stronger one or unset it and use the first-run setup at /admin/`.**
  Since 0.4.2, an `ADMIN_PASSWORD` that breaks the password rule (at least 12 characters,
  at most 72 bytes) stops the start when the `users` table is empty, because it would
  become the installation's only credential; `<reason>` is `password must be at least 12
  characters` or `password must be at most 72 bytes`. Once any user exists the variable is
  unused, and a weak value only logs a warning.
- Any other invalid environment value prints `config: <reason>` and exits `2`.

## 4. `/readyz` and `/healthz`

- **`/healthz`** — liveness, a DB ping. `200 {"status":"ok","version":…}` when it can
  reach the database, otherwise a plain-text `503 db unavailable` — not JSON, unlike
  every other error on this page.
- **`/readyz` → `503` `{"status":"db unavailable",…}`.** `/readyz`'s own DB ping
  failed — the same underlying problem as `/healthz` above, reported in `/readyz`'s
  JSON shape instead.
- **`/readyz` → `503` `"migrating"`.** The schema is behind what this binary embeds —
  either a migration is still running, or an old replica came up ahead of the new
  binary.
- **`/readyz` → `200` with a `degraded` entry saying the schema is ahead of the
  binary.** Expected during a rolling upgrade (ADR-001, and
  [Operations Runbook → Upgrade](Operations-Runbook#5-upgrade)). Alert on this
  persisting past the deploy window, not on it appearing at all.
- **`/readyz` → `200` with a `degraded` entry about `pg_search` not being installed.**
  The store fell back to pgvector; search still works, this is informational.

## 5. Ingestion problems

- **Document `failed`.** Either it split into more chunks than
  `MAX_CHUNKS_PER_DOCUMENT` allows (the error names the setting), parsing ran past the
  PDF timeout (`"pdf parse exceeded 1m0s"`), or a scanned PDF has no text layer (no
  OCR). **The 2000-page PDF cap is not one of these causes.** Pages past 2000 are
  silently dropped, not failed — the document reaches `ready` with everything past page
  2000 missing from the index. If an answer you expect from a large PDF never turns up,
  check its page count before suspecting retrieval.
- **Upload returns `503` `"the ingestion backlog is full (MAX_PENDING_DOCUMENTS), retry
  later"`.** The cluster-wide `pending` backlog is at its ceiling; the document is
  marked `failed` at the same time.
- **Document stuck in `pending`.** This has nothing to do with a lease — a `pending`
  document hasn't been claimed yet at all. Either every replica's ingestion workers are
  still busy on documents ahead of it in the queue, or no replica has a working
  ingestion loop running. Check that at least one replica is up and logging ingestion
  activity; a genuinely large backlog just needs time to drain.
- **Document stuck in `processing`.** A replica claimed it (moving it to `processing`)
  and died before finishing — `INGEST_LEASE` expiring makes it claimable again. A
  document claimed `INGEST_MAX_ATTEMPTS` times is marked `failed` by the maintenance
  job; a successful ingest, a fresh upload or a reprocess resets the counter.
- **Log line `"lost ingestion lease; another replica took over"`.** Expected, harmless
  — this is the normal way a stuck `processing` document above gets reclaimed.

## 6. Private upstream refused

`upstream host "…" resolves to a private or local address; set
ALLOW_PRIVATE_UPSTREAMS=true or add it to PRIVATE_UPSTREAM_ALLOWLIST`. Prefer the
hostname allowlist over the blanket flag — see
[Provider Setup → Ollama](Provider-Setup#ollama-ollama). **This exemption does not cover
`image_url`** — the image-download path runs its own, stricter policy, because a key
holder chooses that URL, not an operator.

## 7. Locked out

Thresholds: `LOGIN_USER_LIMIT_PER_MIN` (5, per username), `LOGIN_RATE_LIMIT_PER_MIN`
(10, per IP), `LOGIN_LOCKOUT_FAILURES` (20, per **username+IP pair**) within
`LOGIN_LOCKOUT_MINUTES` (15). Lockout keys on the pair specifically so a stranger can't
lock your username out remotely from their own IP. A successful login doesn't reset the
counter — only the window expiring does. In a `429` body, `locked: true` means the
lockout fired; `false` means the per-minute rate limit did. A `401` body carries
`attempts_remaining`. Admins can watch the live counters at
`GET /admin/api/security/logins`. Full behaviour:
[Users and limits → Login protection](https://ragmux.com/docs/users-and-limits/#login-protection).

If every admin is locked out:

```bash
ragmux reset-password <username> --generate   # or --stdin
```

Needs `DATABASE_URL` **and `SECRET_KEY`** — the same key the database was sealed
with; the gateway doesn't have to be running, but the wrong key here fails with the
same [`SECRET_KEY does not match the one this database was written
with`](#3-startup-failures) seen at startup — that's a wrong-key mistake here too, not
a sign the database is corrupt. Exactly one of `--generate` and `--stdin` is required —
there is no `--password` flag, since a flag value leaks into `ps` output and shell
history. By default it also revokes the user's dashboard sessions (`--no-revoke` keeps
them); add `--revoke-keys` to revoke their API keys too, and `--force` to skip the
confirmation prompt. Flags may be written before or after the username.

## 8. Cost shows `none` / metrics froze

- **Cost `none`.** No price row matches this model. Add one from the Prices screen.
  Cost is an **estimate** everywhere it's shown, never a bill.
- **`ragmux_metrics_series_dropped_total` climbing.** `METRICS_MAX_SERIES` (default
  5000) is full. There's no eviction — once the cap is hit, every new series is lost
  for good (ADR-002). Raise the cap or cut cardinality; treat any increase as an
  incident, not noise.

## Next

- [FAQ](FAQ) — short answers to questions that aren't errors.
- [Security Hardening](Security-Hardening) — checklist for a public installation.
- [Operations Runbook](Operations-Runbook) — backup, restore, rotation, upgrades.
