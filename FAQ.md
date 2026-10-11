# FAQ

Short answers. For the error you're actually staring at, see
[Troubleshooting](Troubleshooting) instead.

## Why no Redis, no separate vector database?
Rate limits, budgets, sessions, the RAG store and its vectors (pgvector) all live in
the one PostgreSQL the gateway already needs. One dependency to back up, run migrations
against and reason about — see [Architecture Overview](Architecture-Overview).

## Why is my `model` field ignored?
It depends on whether the project has chat routes. On a project **without chat routes** the
project picks the model it's wired to; whatever you send in `model` is only echoed back
in the response, because OpenAI-client libraries expect that field to round-trip. To get a
different model, point the project at a different model connection — [Provider
Setup](Provider-Setup) — or add a route.

Once a project has **chat routes**, `model` is a selector: send a route's name, the
default connection's model name, or leave it empty. Anything else is a `404` with code
`model_not_found`, so a client that kept sending a placeholder like `"default"` starts
failing the moment the first route is added. Details in
[Routes](https://ragmux.com/docs/api/#routes) and
[Routing](https://ragmux.com/docs/providers/#routing).

## Is the cost figure a bill?
No. It's an estimate from the price table, shown everywhere cost appears. See
[Troubleshooting → Cost shows `none`](Troubleshooting#8-cost-shows-none--metrics-froze).

## I set a limit to `0` and nothing is limited.
`0` means **unlimited** everywhere in this codebase — project rate limits and budgets,
key sub-limits, login thresholds. It's the trap people fall into most often; double-check
the value isn't `0` when a limit isn't taking effect.

## I removed a user from a project but their key still works.
Grants freeze onto a key when it's created and live independently of project
membership afterward. To actually stop it: revoke the key, give it a sub-limit, or
deactivate the account.

## A `viewer` created an API key and spent money.
Roles bound the **admin surface**, not `/v1` spend (ADR-003). The `keys` routes are
deliberately roleless — every user manages their own gateway keys regardless of role —
and `/v1` never reads role at all, only whether the account is active. What actually
caps spend is a project's and a key's rate limits and budgets, not role.

## Does switching to ParadeDB/BM25 need reprocessing?
No. Both backends read the same `chunks.content`; neither touches the embeddings.

## Can I run several replicas of the all-in-one image?
No — the all-in-one image bundles its own PostgreSQL, so a second replica would bundle
a second, disconnected database. Several replicas need the `-app` image and an
external PostgreSQL: [Deployment Recipes](Deployment-Recipes).

## Do you support OCR / SSO / cost-denominated budgets?
Not in this release — see the README's
[Roadmap](https://github.com/Ragmux/ragmux/blob/main/README.md#roadmap).

## My prompt token counts jumped after upgrading to 0.4.
Anthropic requests using prompt caching now report the larger number that includes
cache read/write tokens; earlier releases under-counted a cached prompt by the size of
its own cached prefix. Nothing changed upstream — see
[Provider Setup → Anthropic](Provider-Setup#anthropic-anthropic).

## Why is `/metrics` authenticated?
It publishes per-project usage and spend by name — see
[Operations Runbook → Metrics and traces](Operations-Runbook#7-metrics-and-traces).

## Where do I report a security problem?
[SECURITY.md](https://github.com/Ragmux/ragmux/blob/main/SECURITY.md) — not a public
issue.

## Next

- [Troubleshooting](Troubleshooting) — error codes and startup failures.
- [Security Hardening](Security-Hardening) — checklist for a public installation.
