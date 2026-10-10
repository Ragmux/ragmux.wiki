# Ragmux wiki

Ragmux is a single-binary, self-hosted AI gateway: one OpenAI-compatible API in front of
every provider, with retrieval (RAG) built in.

[Repository](https://github.com/Ragmux/ragmux) · [Website](https://ragmux.com) ·
[Releases](https://github.com/Ragmux/ragmux/releases)

```
client  ──►  POST /v1/chat/completions (Bearer sk-proj-…)
             │
             ├─ project → model connection (provider credentials stay server-side)
             ├─ project → RAG store (optional): embed query → top-k chunks → inject context
             └─ adapter: OpenAI · Anthropic · Gemini · DeepSeek · Ollama · custom OpenAI (vLLM…)
                          JSON and SSE streaming, normalised to the OpenAI schema
             │
             └─ PostgreSQL + pgvector: users, connections (AES-256-GCM keys), projects,
                documents (bytea), chunks, HNSW vector indexes, request logs
```

## What do you want to do?

| I want to… | Go to |
|---|---|
| run Ragmux for the first time | [Quickstart](Quickstart) |
| choose a deployment shape (single container, split Postgres, ParadeDB, several replicas) | [Deployment Recipes](Deployment-Recipes) |
| connect OpenAI / Anthropic / Gemini / DeepSeek / Ollama / vLLM | [Provider Setup](Provider-Setup) |
| call the gateway from my app | [Client Integrations](Client-Integrations) |
| make retrieval answer better | [RAG Cookbook](RAG-Cookbook) |
| back up, restore, upgrade, monitor | [Operations Runbook](Operations-Runbook) |
| harden a public installation | [Security Hardening](Security-Hardening) |
| understand how a request flows through the gateway | [Architecture Overview](Architecture-Overview) |
| fix an error I am seeing | [Troubleshooting](Troubleshooting) |
| ask a short question | [FAQ](FAQ) |
| build and contribute | [Contributing and Development](Contributing-and-Development) |

## Reference documentation

This wiki is task-focused — recipes, tours, troubleshooting. Field-by-field reference
(every environment variable, every endpoint, the roles matrix, provider capabilities)
lives on the website, generated from the same repository:

| Page | Contents |
|---|---|
| [Getting started](https://ragmux.com/docs/getting-started/) | install paths, the images, first run |
| [Providers](https://ragmux.com/docs/providers/) | provider types, translation details, capabilities |
| [Retrieval (RAG)](https://ragmux.com/docs/rag/) | formats, chunking, hybrid search, reranking |
| [Users and limits](https://ragmux.com/docs/users-and-limits/) | roles matrix, rate limits, budgets, audit log |
| [Configuration](https://ragmux.com/docs/configuration/) | every environment variable and default |
| [API reference](https://ragmux.com/docs/api/) | full REST surface, request/response examples |
| [Backup and restore](https://ragmux.com/docs/backup-restore/) | what to back up, scripts, PITR |
| [Observability](https://ragmux.com/docs/observability/) | metrics, tracing, retention |
| [Scaling](https://ragmux.com/docs/scaling/) | multi-replica, connection pooling |

[SECURITY.md](https://github.com/Ragmux/ragmux/blob/main/SECURITY.md) covers supported
versions and how to report a vulnerability;
[CHANGELOG.md](https://github.com/Ragmux/ragmux/blob/main/CHANGELOG.md) lists every
release.

---

This wiki describes `main`; the current release is v0.4.2. Ragmux is licensed under
AGPL-3.0-or-later. More at [ragmux.com](https://ragmux.com).
