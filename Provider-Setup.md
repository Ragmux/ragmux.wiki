# Provider Setup

Connections are how Ragmux reaches a provider. Create one with `POST /admin/api/models`;
the API key is AES-256-GCM encrypted at rest and is never returned or logged again — only
a masked form (`sk-...abcd`). Test a connection before saving it with
`POST /admin/api/models/test` (nothing is recorded — it runs the create body directly),
and re-test a saved one anytime with `POST /admin/api/models/{id}/test` (body
`{"mode":"chat"}` or `{"mode":"embedding"}`); that outcome — reply or embedding
dimensions, latency, error — is recorded on the connection as `last_test_*`.

Nine provider types, plus ready-made presets for three hosted providers. Each section
below: when to reach for it, the call that creates it, how to check it worked, and the
trap specific to that type. The `curl` examples assume
`AUTH="Authorization: Bearer $TOKEN"` is already set, the same way as in
[Quickstart → Log in over the API](Quickstart#3-log-in-over-the-api).

## OpenAI (`openai`)

When: the default — GPT models, chat and embeddings both.

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "openai-chat", "provider_type": "openai",
  "api_key": "sk-...", "model_name": "gpt-4o"}'
```

Default `base_url` is `https://api.openai.com/v1` — leave `base_url` empty unless you're
pointing at a proxy in front of OpenAI.

Verify:

```bash
curl -s -X POST localhost:8765/admin/api/models/1/test -H "$AUTH" \
  -H 'Content-Type: application/json' -d '{"mode":"chat"}'
```

No trap specific to this type — every other adapter is normalised to look like it.

## Anthropic (`anthropic`)

When: Claude models for chat. No embeddings API — a RAG store needs a separate
connection for its `embedding_connection_id`.

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "claude", "provider_type": "anthropic",
  "api_key": "sk-ant-...", "model_name": "claude-sonnet-4-5"}'
```

Default `base_url` is `https://api.anthropic.com`; auth is `x-api-key` plus
`anthropic-version: 2023-06-01`, both set for you.

Verify with `{"mode":"chat"}` — `{"mode":"embedding"}` fails here by design.

Watch out:

- **No embeddings.** Point a RAG store's `embedding_connection_id` at a different
  connection (`openai`, `azure_openai`, `gemini`, `ollama` or `custom_openai`).
- **Prompt caching.** Send `cache_control` on a content part, a tool, or a system
  message and Ragmux relays it verbatim — where it's allowed to appear is in
  [Providers → Prompt caching](https://ragmux.com/docs/providers/#prompt-caching).
  **Since 0.4, `prompt_tokens` on a cached request is larger than it used to be**: it now
  includes the cache read/write tokens Anthropic reports separately, where earlier
  releases under-counted a cached prompt by the size of its own cached prefix. Upgrading
  from 0.3.x, expect budget and metric numbers for cached Anthropic requests to jump —
  nothing changed upstream, only the accounting.
- **`response_format` is not supported.** `json_schema` and `json_object` are ignored, and
  the response (streams included) carries
  `Warning: 299 ragmux "response_format is not supported for anthropic connections; ignored"`.
  A browser client can read the header when `CORS_ORIGINS` is set.
- **`stop_reason` is mapped to OpenAI's `finish_reason` set.** `refusal` becomes
  `content_filter`, `model_context_window_exceeded` becomes `length`, and any other
  unknown value becomes `stop` (and is logged).
- **Anthropic's `529 overloaded` reaches the client as `503`**, with the upstream's
  `Retry-After`. See [Troubleshooting](Troubleshooting#1-gateway-v1-errors).

## Gemini (`gemini`)

When: Gemini models, chat and embeddings.

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "gemini-chat", "provider_type": "gemini",
  "api_key": "AIza...", "model_name": "gemini-2.5-flash"}'
```

Default `base_url` is `https://generativelanguage.googleapis.com/v1beta`; auth is
`x-goog-api-key`.

Watch out: tool schemas don't travel unchanged — Gemini accepts a narrower JSON Schema
dialect than OpenAI's strict mode and rejects what it doesn't recognise, so Ragmux
rewrites or drops the unsupported parts before sending, lossily by design. Full rewrite
table: [Providers → Tool schema sanitising](https://ragmux.com/docs/providers/#tool-schema-sanitising).

Two more things to know. `response_format: json_schema` is forwarded as
`generationConfig.responseSchema`, after the schema is reduced to the subset Gemini
accepts; a schema left with no properties falls back to JSON mode alone. And Gemini 3
thinking models attach a signature to a tool call: Ragmux hands it to the client as
`tool_calls[].ragmux_signature`, and the client has to send it back unchanged on the next
turn (see [Client Integrations](Client-Integrations)).

## DeepSeek (`deepseek`)

When: DeepSeek chat models over an OpenAI-compatible wire format.

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "deepseek-chat", "provider_type": "deepseek",
  "api_key": "sk-...", "model_name": "deepseek-chat"}'
```

Default `base_url` is `https://api.deepseek.com/v1`.

Watch out: no embeddings, same as Anthropic — give a RAG store a different connection
for `embedding_connection_id`.

## Ollama (`ollama`)

When: a local or self-hosted model server, over Ollama's native `/api/chat` (not the
OpenAI shim — that's `custom_openai`).

Default `base_url` is `http://localhost:11434` — which, inside a container, is the
gateway's own loopback, not the host's Ollama. That default is itself a private address,
so leaving `base_url` empty does not save you from the next paragraph: the gateway
refuses private and loopback hosts by default as an SSRF guard, and Ollama almost always
runs on one. **Set the allowlist before creating the connection**, in `.env`:

```bash
PRIVATE_UPSTREAM_ALLOWLIST=host.docker.internal,ollama   # Docker host, or a Compose service named "ollama"
```

Restart the gateway, then create the connection:

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "ollama-local", "provider_type": "ollama",
  "base_url": "http://host.docker.internal:11434", "model_name": "llama3.1"}'
```

Creating the connection before the allowlist is set fails with a `400` naming the
setting it wants: `upstream host "…" resolves to a private or local address; set
ALLOW_PRIVATE_UPSTREAMS=true or add it to PRIVATE_UPSTREAM_ALLOWLIST`. On a trusted
network you can skip the per-host allowlist with `ALLOW_PRIVATE_UPSTREAMS=true` instead —
it opens every private host **and** re-enables `HTTP_PROXY`/`HTTPS_PROXY` for provider
calls, so prefer the hostname allowlist unless you need that.

No `api_key` is required — Ollama itself has no auth. Set one anyway if there's an
authenticating reverse proxy in front of it; it's sent as `Authorization: Bearer …`.

## Custom OpenAI-compatible (`custom_openai`)

When: vLLM, LM Studio, LiteLLM, text-generation-inference's OpenAI route, or anything
else speaking the Chat Completions wire format.

`base_url` is **required** and used exactly as given — nothing is appended, so write the
`/v1` yourself:

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "vllm-local", "provider_type": "custom_openai",
  "base_url": "http://vllm:8000/v1", "api_key": "", "model_name": "llama-3-70b"}'
```

`api_key` is optional; leave it empty for a server with no auth.

Watch out: forget the `/v1` and every call 404s against the plain host — unlike `openai`
and `deepseek`, this type does not add it for you. A `base_url` on a private address (a
Compose service, the Docker host) needs the same SSRF allowlist as Ollama.

## Presets: Mistral, xAI and Groq

When: a hosted provider that speaks the Chat Completions format. These need no adapter of
their own — a preset is a `custom_openai` connection with a known `base_url`.
`GET /admin/api/provider-presets` lists them, and the dashboard's new-connection form has a
**Start from a preset** select that fills in the type, URL and a model name (nothing is
saved until you press **Save connection**).

To create one over the API, take the preset's `base_url` from that endpoint (or from
[Providers → Presets](https://ragmux.com/docs/providers/#presets)) and save it as a
`custom_openai` connection:

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "mistral", "provider_type": "custom_openai",
  "base_url": "https://api.mistral.ai/v1", "api_key": "...", "model_name": "<model-id>"}'
```

Watch out:

- **Presets only fill in the form.** What you save is an ordinary `custom_openai`
  connection, so nothing preset-specific exists on the gateway side.
- **Model names are suggestions.** Any name the provider serves works; take it from the
  provider's current list.
- **Every preset needs an API key.**
- **Presets carry no price.** Until you add the models to the price table under provider
  type `custom_openai`, usage is counted but cost is zero (`cost_source: "none"`).

The suggested model lists are in
[Providers → Presets](https://ragmux.com/docs/providers/#presets).

## Azure OpenAI (`azure_openai`)

When: your models are deployed in an Azure OpenAI resource. Put the resource endpoint in
`base_url` and the *deployment* name you chose in Azure (not the model family) in
`model_name`; the key goes in `api_key`. How the request is addressed and signed, and how
to pin an `api-version`, is in
[Providers → Azure OpenAI](https://ragmux.com/docs/providers/#azure-openai).

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "azure-gpt4o", "provider_type": "azure_openai",
  "base_url": "https://my-resource.openai.azure.com",
  "model_name": "my-gpt4o", "api_key": "<azure key>"}'
```

Without an `api-version` the gateway uses `2024-10-21`; pass another when a newer model or
preview capability needs it. Verify with `{"mode":"chat"}`, or `{"mode":"embedding"}` when
the deployment is an embedding model.

Watch out:

- **`model_name` is the deployment name**, not `gpt-4o`. Chat and embedding deployments are
  separate connections.
- **`base_url` takes no credentials or fragment** and only one query parameter,
  `api-version`. A pasted trailing `/` or `/openai` is removed for you.
- **Private endpoints** (Azure Private Link) need `PRIVATE_UPSTREAM_ALLOWLIST`, like any
  other private `base_url`.
- **No built-in prices.** Add the models you use to the price table under provider type
  `azure_openai`, or cost shows as zero.

Reference: [Providers → Azure OpenAI](https://ragmux.com/docs/providers/#azure-openai).

## Cohere Rerank (`cohere_rerank`) and Voyage Rerank (`voyage_rerank`)

When: reordering retrieved passages by relevance — nothing else. These two types cannot
back a project's chat model or a RAG store's embeddings; the registry rejects both with a
`400` naming the reason, and the dashboard's model pickers filter them out before you can
pick wrong.

Default `base_url` is `https://api.cohere.com` for `cohere_rerank`,
`https://api.voyageai.com` for `voyage_rerank` — leave `base_url` empty unless you're
pointing at a proxy in front of one of them.

```bash
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "cohere-rerank", "provider_type": "cohere_rerank",
  "api_key": "...", "model_name": "rerank-v3.5"}'
```

The only place a connection of these types belongs is a RAG store's
`rerank_connection_id`. `POST /admin/api/models/{id}/test` doesn't apply to them — they
answer neither a chat nor an embedding ping — test from the RAG store's search panel
instead, which shows whether reranking ran or was skipped. See
[RAG Cookbook](RAG-Cookbook) for wiring one into a store.

## Embedding support at a glance

`anthropic` and `deepseek` don't offer embeddings; every other chat-capable type does
(`openai`, `azure_openai`, `gemini`, `ollama`, `custom_openai`). The rerank types offer
neither chat nor embeddings — see above. A RAG store needs its own embedding connection:
reuse one of a chat connection's provider types, or add a dedicated one.

**Embedding width.** A model that returns more than 2000 dimensions is refused — 2000 is
the widest vector pgvector can put an HNSW index on. Saving a store answers `400` when the
width can be probed; if the embedding upstream can't be reached at that moment the store
is saved, and the first ingest fails instead, with the document marked `failed` and the
reason recorded. Pick a model, or a `dimensions`
setting, of 2000 or fewer. A store that is already wider keeps working, without an index;
`ragmux_rag_index_missing` counts those stores.

## Capabilities

Which adapter supports streaming, tool streaming, vision, remote images, prompt caching
and cached-token reporting is a matrix, not a paragraph — copying it here would just go
stale the next time a provider changes:
[Providers → Capabilities](https://ragmux.com/docs/providers/#capabilities). The live
version for your build is `GET /admin/api/provider-types`.

## Images

Remote image URLs aren't handled the same way everywhere. `openai`, `anthropic` and
`custom_openai` hand the URL to the upstream and let it fetch; `gemini` and `ollama`
can't do that, so the gateway downloads the image itself and sends the bytes inline. With
`IMAGE_FETCH=false` that download is refused with a plain `400` instead.

The gateway's own fetch has a concurrency ceiling (`IMAGE_FETCH_MAX_CONCURRENT`, default
16) shared by the whole process — and while another project is queueing, no single
project takes more than half of those slots, so a shared instance can start returning
`429`s well before all 16 are busy; with nobody else waiting one project can use all of
them. A fetch that can't get a slot in time comes back as `429` with
`code: "image_fetch_saturated"` and a `Retry-After` header — a resource limit, not a
broken gateway: legitimate downloads filled every slot, so this one waits its turn
instead of getting a fault status that would page someone for nothing. Accepted media
types differ per provider (Gemini takes HEIC and HEIF, Anthropic and Ollama don't, for
instance) — full list:
[Providers → Images](https://ragmux.com/docs/providers/#images).

---

Next: wire an application up against whichever connection you just made —
[Client Integrations](Client-Integrations).
