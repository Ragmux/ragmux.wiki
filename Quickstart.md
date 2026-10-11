# Quickstart

From nothing to your first answer, in one path. Anything beyond this — your own
PostgreSQL, several replicas, ParadeDB — belongs to [Deployment Recipes](Deployment-Recipes);
this page does not branch.

## 1. Run it

One container, gateway and PostgreSQL 17 + pgvector together, nothing to clone:

```bash
docker run -d --name ragmux \
  -p 127.0.0.1:8765:8765 \
  -e SECRET_KEY="$(openssl rand -hex 32)" \
  -v ragmux-data:/data \
  ragmux/ragmux:latest
```

Hold on to `SECRET_KEY` wherever you keep backups — it decrypts the provider credentials
you're about to store, and there's no recovering them without it. And leave the port
bound to loopback until there's something TLS-terminating in front of it; see
[Configuration](https://ragmux.com/docs/configuration/#behind-a-reverse-proxy) for
exposing it safely.

## 2. Create the first administrator

Open <http://localhost:8765/admin/> — an empty database drops you straight into a setup
form asking for a username and a password (12 characters minimum, 72 bytes maximum). Submit it and you're
signed in as that administrator; the form stops accepting submissions once any account
exists.

Scripting the install instead? Add `-e ADMIN_USER=admin -e ADMIN_PASSWORD=...` to the
`docker run` command above and that account exists as soon as the container starts —
see [Configuration](https://ragmux.com/docs/configuration/#environment-variables).

## 3. Log in over the API

The rest of this page uses `curl` and `jq` against the same instance, so log in and keep
the token:

```bash
TOKEN=$(curl -s localhost:8765/admin/api/login -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"YOUR_PASSWORD","bearer":true}' | jq -r .token)
AUTH="Authorization: Bearer $TOKEN"
```

## 4. Add a chat model connection

A project needs a model connection to talk to. Anthropic here; swap `provider_type`,
`api_key` and `model_name` for another provider — see [Provider Setup](Provider-Setup).

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "claude", "provider_type": "anthropic", "api_key": "sk-ant-...", "model_name": "claude-sonnet-4-5"}'
```

## 5. Create a project

A project pairs a model connection with a system prompt and hands out a `sk-proj-…` key.
That key is returned **once**, in the create response — copy it now, it cannot be
retrieved again later (only rotated, which invalidates it).

```bash
curl -s localhost:8765/admin/api/projects -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "support-bot", "model_connection_id": 1,
  "system_prompt": "You are the company support assistant."}'
```

## 6. Make the first call

The project's `sk-proj-…` key authenticates against the OpenAI-compatible surface. While
the project has no chat routes, the `model` field is echoed back and the project decides which
model actually answers, so any placeholder works. Once you add a chat route, `model`
becomes a selector (see [Client Integrations](Client-Integrations)).

```bash
curl -N localhost:8765/v1/chat/completions \
  -H "Authorization: Bearer sk-proj-..." -H 'Content-Type: application/json' \
  -d '{"model":"default","stream":true,"messages":[{"role":"user","content":"How many vacation days do I get?"}]}'
```

Or with the OpenAI Python SDK — just a different `base_url` and `api_key`:

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8765/v1", api_key="sk-proj-...")
resp = client.chat.completions.create(model="default", stream=True,
    messages=[{"role": "user", "content": "How many vacation days do I get?"}])
for chunk in resp:
    # Guard the array: an upstream may send a frame of its own with no
    # choices (a content filter result, a proxy keep-alive), and asking for
    # usage adds a final chunk that carries only the token counts.
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="")
```

More languages and frameworks: [Client Integrations](Client-Integrations).

## 7. Add retrieval (optional)

To make the project answer from your own documents, give it a RAG store. First an
embedding model connection:

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "openai-embed", "provider_type": "openai", "api_key": "sk-...", "model_name": "text-embedding-3-small"}'
```

Then a store, and a document uploaded into it:

```bash
curl -s localhost:8765/admin/api/rag-stores -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "handbook", "embedding_connection_id": 2}'
curl -s localhost:8765/admin/api/rag-stores/1/documents -H "$AUTH" -F file=@handbook.pdf
curl -s -X GET localhost:8765/admin/api/rag-stores/1/documents -H "$AUTH"    # status: pending → processing → ready
```

Once the document reaches `ready`, point the project at the store. `PUT` replaces the
whole project — any field you leave out is written back as its zero value, and for
`rate_limit_rpm`, `rate_limit_tpm`, `budget_daily_tokens` and `budget_monthly_tokens`
that zero means *unlimited*. On a project you've already tuned, fetch the current values
first with `GET /admin/api/projects/1` and send them all back; this fresh project has
none set yet, so the body below is complete as is:

```bash
curl -s -X PUT localhost:8765/admin/api/projects/1 -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "support-bot", "model_connection_id": 1, "rag_store_id": 1,
  "system_prompt": "You are the company support assistant.",
  "rate_limit_rpm": 0, "rate_limit_tpm": 0, "budget_daily_tokens": 0, "budget_monthly_tokens": 0}'
```

Calls against this project now retrieve before answering; the response carries an
`x-ragmux-rag-hits` header with the number of chunks injected. Tuning chunking, hybrid
search and reranking is its own page: [RAG Cookbook](RAG-Cookbook).

## A quick tour of the dashboard

`/admin/` is a single-page dashboard embedded in the binary — no separate build, no
third-party requests, running under a strict Content-Security-Policy. Tabs: **Overview**,
**Models**, **RAG stores**, **Projects**, **API keys**, **Playground**, plus **Prices**
(editor and up) and **Users** / **Audit log** (admin only). What a role sees follows it:
viewers get read-only screens, editors get the forms, admins also get the user and audit
screens.

## Next

- [Deployment Recipes](Deployment-Recipes) — running this for real: your own PostgreSQL,
  several replicas, ParadeDB.
- [Provider Setup](Provider-Setup) — connecting a provider other than Anthropic.
- [Client Integrations](Client-Integrations) — wiring the gateway into your application.
