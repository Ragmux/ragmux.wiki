# Client Integrations

## The idea in one paragraph

Point any OpenAI SDK at Ragmux: swap `base_url` for `http://localhost:8765/v1` and
`api_key` for a `sk-proj-…` or `sk-user-…` key, and leave everything else as it is.

What the `model` field does depends on the project. On a project with no
[routes](https://ragmux.com/docs/api/#routes), `model` is echoed back in the response so
SDKs that check it stay happy, but it never selects the upstream model — the project's
connection does, and a placeholder like `"model": "default"` works fine. Once a project
has chat routes, `model` is a selector: send a route's name (or the default connection's
model name, or leave it empty); anything else answers `404` with code `model_not_found`.
The examples below use `"default"`; on a project with routes, swap in a route name.

## OpenAI Python SDK

Non-streaming:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8765/v1", api_key="sk-proj-...")
resp = client.chat.completions.create(
    model="default",
    messages=[{"role": "user", "content": "How many vacation days do I get?"}],
)
print(resp.choices[0].message.content)
```

Streaming:

```python
stream = client.chat.completions.create(
    model="default",
    stream=True,
    stream_options={"include_usage": True},
    messages=[{"role": "user", "content": "How many vacation days do I get?"}],
)
for chunk in stream:
    # Guard the array. Some upstreams send frames of their own with an empty
    # choices list (a content-filter result, a proxy keep-alive), and asking
    # for include_usage adds one final chunk that carries only token counts
    # and no choices at all. Indexing choices[0] unconditionally breaks on
    # either one.
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="")
```

## OpenAI Node SDK

Non-streaming:

```javascript
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "http://localhost:8765/v1", apiKey: "sk-proj-..." });
const resp = await client.chat.completions.create({
  model: "default",
  messages: [{ role: "user", content: "How many vacation days do I get?" }],
});
console.log(resp.choices[0].message.content);
```

Streaming:

```javascript
const stream = await client.chat.completions.create({
  model: "default",
  stream: true,
  stream_options: { include_usage: true },
  messages: [{ role: "user", content: "How many vacation days do I get?" }],
});
for await (const chunk of stream) {
  // Same guard as the Python example: an include_usage trailer, and any
  // upstream frame carrying no choices, both leave the array empty.
  if (chunk.choices.length) {
    process.stdout.write(chunk.choices[0].delta.content || "");
  }
}
```

## curl

```bash
curl -N localhost:8765/v1/chat/completions \
  -H "Authorization: Bearer sk-proj-..." -H 'Content-Type: application/json' \
  -d '{"model":"default","stream":true,
       "messages":[{"role":"user","content":"How many vacation days do I get?"}]}'
```

`-N` disables curl's output buffering so SSE lines print as they arrive. The response is
a `data: {...}` line per chunk and a final `data: [DONE]`. A failure that happens after
the stream has already started comes through the same channel, as
`data: {"error": {...}}`, sent **before** `[DONE]` rather than as an HTTP error status —
by the time it happens the status line and headers are already gone.

## LangChain / LlamaIndex

LangChain:

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(base_url="http://localhost:8765/v1", api_key="sk-proj-...", model="default")
```

LlamaIndex:

```python
from llama_index.llms.openai_like import OpenAILike

llm = OpenAILike(
    api_base="http://localhost:8765/v1",
    api_key="sk-proj-...",
    model="default",
    is_chat_model=True,
)
```

Both take Ragmux for an ordinary OpenAI-compatible endpoint and need nothing else — the
same streaming caveat as the raw SDKs above still applies underneath either wrapper.

**Embeddings.** Ragmux serves `POST /v1/embeddings`, so the embeddings wrappers work
against it as well, provided the key has the `embeddings` scope (a project `sk-proj-…`
key needs none). `model` is the name of an `embeddings` route; if the project has a RAG store,
that store's embedding connection answers to its own model name and to an empty `model`.
Two limits matter to client libraries: `input` must be text — the gateway refuses arrays
of token ids with `400` — and `dimensions` is not supported (`400`).

LangChain's `OpenAIEmbeddings` tokenizes input by default, which sends token ids. Turn
that off with `check_embedding_ctx_length=False`, which LangChain's reference documents
for non-OpenAI endpoints:

```python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(
    base_url="http://localhost:8765/v1",
    api_key="sk-proj-...",
    model="<embeddings-route-name>",
    check_embedding_ctx_length=False,
)
```

For LlamaIndex, any client that sends plain-text `input` to `/v1/embeddings` works; this
page does not show a LlamaIndex embeddings class because its model-name handling was not
checked against LlamaIndex's own reference.

**Retrieval without a chat model.** `POST /v1/retrieve` searches the project's RAG store
and returns the passages with their scores, with no completion involved. That is the
endpoint to use when LangChain or LlamaIndex owns the prompt and Ragmux only supplies the
context. It needs the `retrieve` scope. There is no OpenAI SDK method for it, so call it
over HTTP:

```python
import requests

resp = requests.post(
    "http://localhost:8765/v1/retrieve",
    headers={"Authorization": "Bearer sk-proj-..."},
    json={"query": "how many vacation days do I get?", "top_k": 5},
)
for hit in resp.json()["hits"]:
    print(hit["score"], hit["metadata"]["filename"], hit["content"][:80])
```

`hits` is always an array and is empty when nothing matched; a project without a RAG store
answers `400` with code `no_rag_store`. The full request and response shape is in the
[API reference](https://ragmux.com/docs/api/#post-v1retrieve).

## Vercel AI SDK

The AI SDK talks to any OpenAI-compatible server through `@ai-sdk/openai-compatible`. Its
documentation shows the provider created with a `name`, an `apiKey` and a `baseURL`, with
chat models from `provider('model-id')` and embedding models from
`provider.embeddingModel('model-id')`.

```typescript
import { createOpenAICompatible } from '@ai-sdk/openai-compatible';
import { generateText } from 'ai';

const ragmux = createOpenAICompatible({
  name: 'ragmux',
  baseURL: 'http://localhost:8765/v1',
  apiKey: process.env.RAGMUX_API_KEY, // a sk-proj-... or sk-user-... key
});

const { text } = await generateText({
  model: ragmux('<chat-route-name>'), // the model field = a chat route's name
  prompt: 'How many vacation days do I get?',
});
```

For embeddings use `ragmux.embeddingModel('<embeddings-route-name>')`. The same
`model` rule as everywhere else applies: a route name on a project with routes.

## n8n

In the **OpenAI Chat Model** node, create an OpenAI credential with:

- **API Key**: the Ragmux `sk-proj-…` key.
- **Base URL**: `http://localhost:8765/v1` (use the address n8n can reach; from n8n in
  Docker that is not `localhost`).
- **Organization ID**: leave empty.

Then set the node's **Model** to the route name. n8n's documentation says the dropdown is
loaded from OpenAI and shows only the models available to your account; whether it lists
Ragmux's routes was not verified, so if a name does not show up, switch the field to an
expression and type it.

n8n's own credential page lists only the API Key and Organization ID fields. The Base URL
field and the expression fallback come from third-party gateway guides, not from n8n's
documentation, so confirm both in your n8n version.

## Open WebUI

Open WebUI's documentation adds an OpenAI-compatible server under **Settings → Admin →
Connections → Manage OpenAI API Connections → Add Connection**:

- **URL**: `http://localhost:8765/v1`. With Open WebUI in Docker and Ragmux on the host,
  use `host.docker.internal` instead of `localhost`, as Open WebUI's guide says for any
  host-side model server.
- **API Key**: the Ragmux key.
- **Model IDs**: the **Verify Connection** button calls `/models`; Ragmux answers it with
  the chat routes' names plus the default connection's model name (without routes, only
  that model name). If verification fails or a route is missing, type the route name
  into **Model IDs** and click **+**.

Pick the route from the chat model selector. Open WebUI's docs note that saving a
connection does not test it, so press **Verify Connection** first.

## LibreChat

LibreChat reads custom endpoints from `librechat.yaml`. Its documentation says an endpoint
is kept only when `name`, `baseURL`, `apiKey` and `models` are all set, and that `models`
needs `fetch: true` or a non-empty `default` list. An `apiKey` written as
`${VARIABLE_NAME}` is read from LibreChat's `.env`; if the variable is missing, messages
fail with `Missing API Key for <endpoint>`.

```yaml
endpoints:
  custom:
    - name: 'Ragmux'
      apiKey: '${RAGMUX_API_KEY}'
      baseURL: 'http://localhost:8765/v1'
      models:
        default: ['<chat-route-name>'] # the model field = a chat route's name
        fetch: false
      titleConvo: true
      titleModel: '<chat-route-name>'
      modelDisplayLabel: 'Ragmux'
```

This page uses `fetch: false` with an explicit `default` list. LibreChat's documentation
does not say how `fetch: true` gets its models, so whether it reads Ragmux's
`GET /v1/models` was not verified.

## Other OpenAI-compatible providers (`custom_openai`)

Mistral, xAI and Groq all speak the Chat Completions wire format, so each is one
`custom_openai` connection (the same three are offered as presets, see [Provider
Setup](Provider-Setup#presets-mistral-xai-and-groq)). `base_url` is used exactly as given,
so include the version path. The URLs below are taken from each provider's own
documentation as of 2026-10-01; replace `<model-id>` with a model name from the provider's
current list.

```bash
# Mistral
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "mistral", "provider_type": "custom_openai",
  "base_url": "https://api.mistral.ai/v1", "api_key": "...", "model_name": "<model-id>"}'

# xAI
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "xai", "provider_type": "custom_openai",
  "base_url": "https://api.x.ai/v1", "api_key": "...", "model_name": "<model-id>"}'

# Groq (note the /openai segment)
curl -s localhost:8765/admin/api/models -H "$AUTH" -H 'Content-Type: application/json' -d '{
  "name": "groq", "provider_type": "custom_openai",
  "base_url": "https://api.groq.com/openai/v1", "api_key": "...", "model_name": "<model-id>"}'
```

Clients then use the project's token as before; the upstream is chosen by the model
connection assigned to the project. `AUTH` is the admin header from
[Provider Setup](Provider-Setup).

## Ragmux-specific surface

Beyond the OpenAI-compatible core, a few things exist only in Ragmux and are worth
knowing about even where your framework's OpenAI client doesn't expose a slot for them
directly.

**`X-Ragmux-Project`.** A `sk-user-…` key can be granted several projects at once; this
header says which one a given request talks to. Resolution follows a fixed order: the
header wins if you send it, then the key's configured default project, then whichever
single project it grants if it only grants one. A key that grants several, has no
default, and gets no header ends up with no project resolved — on
`/v1/chat/completions` that is `400 project_required`, with `X-Ragmux-Projects` listing
the names you can send. `GET /v1/models` has no such check; with nothing resolved it
just falls back to listing one entry per granted project (see below), so it never
rejects a request the way chat completions does. A `sk-proj-…` key already names one
project and never needs this header.

```bash
curl -s localhost:8765/v1/chat/completions \
  -H "Authorization: Bearer sk-user-..." -H "X-Ragmux-Project: support-bot" \
  -H 'Content-Type: application/json' \
  -d '{"model":"default","messages":[{"role":"user","content":"hi"}]}'
```

**Response headers.** Each shows up only when it applies — the rate-limit and budget
ones when that limit is configured, the RAG ones when the project has a store:

| Header | What it carries |
|---|---|
| `x-ragmux-rag-hits` | passages injected for this call (`0` when the project has a store but nothing matched) |
| `x-ragmux-rag-sources` | JSON array of `{document_id, filename, section, page, score}`, present once `x-ragmux-rag-hits` is above `0`; trimmed to stay under 2 KB |
| `x-ratelimit-limit-requests` / `-remaining-requests` / `-reset-requests` | the requests-per-minute budget, OpenAI-shaped |
| `x-ragmux-budget-daily-remaining` / `-monthly-remaining` | tokens left in the project's or key's token budget |
| `Retry-After` | seconds (or an HTTP date) to wait; set on every gateway `429`, and relayed from the provider on upstream errors |
| `X-Request-Id` | the gateway's own id for the request, to quote when matching a response to the logs |
| `X-Ragmux-Projects` | on a gateway key that grants several projects: the valid values for `X-Ragmux-Project` (see above) |
| `Warning` | `299 ragmux "…"` — a request part the gateway ignored, e.g. `response_format` on an Anthropic connection |

Reading any of these from a browser needs `CORS_ORIGINS` set — that's what puts them in
`Access-Control-Expose-Headers`. Without it the response still carries the headers, but
`fetch()` running in a page on another origin can't see them.

**`{"ragmux":{"include_context":true}}`.** An extra top-level field on the request,
stripped before anything reaches the upstream. On a non-streaming response it adds a
`ragmux: {sources, context}` object next to the normal OpenAI fields — the exact context
block that was injected, for an application that wants to show its sources rather than
just trust the hit count. Streaming responses only ever carry the headers; there is no
streaming equivalent of the field.

```bash
curl -s localhost:8765/v1/chat/completions \
  -H "Authorization: Bearer sk-proj-..." -H 'Content-Type: application/json' \
  -d '{"model":"default","ragmux":{"include_context":true},
       "messages":[{"role":"user","content":"vacation policy?"}]}'
```

**`GET /v1/models`.** Answers in OpenAI's list shape:
`{"id","object":"model","created","owned_by":<provider_type>}`. A `sk-proj-…` key sees
exactly its one project's model. A `sk-user-…` key that grants several projects and names
none in `X-Ragmux-Project` sees one entry per granted project's connection, deduplicated
by model name — useful for a client that wants to let the user pick.

**Tool calls.** Translated both ways on every provider, but not every provider streams
them the way OpenAI's own SDK expects. OpenAI, Anthropic, DeepSeek and `custom_openai`
servers split a call's arguments across several deltas. **Gemini and Ollama send a tool
call's arguments whole, in a single delta** — that's how those upstreams hand it over,
not a Ragmux shortcut. Client
code that accumulates `arguments` by concatenating string fragments across deltas still
works either way (concatenating one complete string is a no-op), but code that assumes
at least two fragments will hang waiting for a second one that never comes.

On a Gemini connection a tool call may also carry `tool_calls[].ragmux_signature`, an
opaque value (streamed and non-streamed alike). When you send the conversation back with
the assistant's tool-call message, **echo `ragmux_signature` back unchanged**: Gemini 3
thinking models can answer `400` to a tool round whose signature went missing. A client
that rebuilds tool calls by hand has to copy the field. Other providers never see it.

**Vision.** OpenAI-shaped image content parts —
`{"type":"image_url","image_url":{"url":"…"}}` — accept either an inline `data:` URL or
a remote one. Which providers fetch a remote URL themselves versus need it downloaded by
the gateway first is covered in
[Provider Setup → Images](Provider-Setup#images).

## Handling 429s and budgets

Every `429` Ragmux returns carries `Retry-After`. The body's `code` field says which
limit tripped: `rate_limit_rpm` or `rate_limit_tpm` for the requests/tokens-per-minute
limiter, `budget_daily` or `budget_monthly` for a spend cap; `scope` says whether it was
the project's or the key's tier that denied the request. Back off and retry after the
header — the standard OpenAI SDKs already do this automatically. What each code means
and how to raise the corresponding limit is on [Troubleshooting](Troubleshooting).

Honour `Retry-After` on provider errors too. A provider's `Retry-After` — seconds or an
HTTP date — is passed through unchanged on any non-2xx upstream answer, a `503`/`504` or a
`4xx` included; a malformed value is dropped. It reaches the client on non-streaming
errors and on errors before a stream starts.

---

Setting up the provider a project talks to: [Provider Setup](Provider-Setup).
