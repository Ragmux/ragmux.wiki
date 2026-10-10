# RAG Cookbook

This is not a settings list — it's a method. Retrieval tuning is a measure-change-measure
loop: get a baseline, name what's actually wrong with it, change the one setting that
addresses that, measure again. The full field-by-field reference for every store setting
lives at [ragmux.com/docs/rag/](https://ragmux.com/docs/rag/#store-settings); this page is
about when and why to reach for each one.

## 1. Get a baseline

Before touching anything, create the store, load a handful of representative documents,
and run your real questions against it:

```bash
curl -s localhost:8765/admin/api/rag-stores/1/search -H "$AUTH" -H 'Content-Type: application/json' \
  -d '{"query": "how many vacation days do I get"}'
```

The dashboard's **RAG stores → retrieval tester** runs the same call and additionally
breaks the latency down by stage (embedding the query, the database search, reranking),
which is the fastest way to see where time is going before you start changing anything
else.

Then name the failure precisely — it changes what you tune next:

- **Wrong passage retrieved.** Look at chunking and search mode first.
- **Right passage retrieved, ranked too low.** This is what reranking and the distance
  cut-off are for.
- **Nothing comes back at all.** Check the document actually reached `ready`, and that
  `max_distance` isn't cutting everything.

## 2. Documents in

Supported formats are PDF, DOCX, HTML, TXT and Markdown, parsed to structured blocks: DOCX,
HTML and Markdown keep their heading structure as a section path, PDF keeps the page
number, and plain TXT keeps neither — see
[the format table](https://ragmux.com/docs/rag/#formats-and-parsing) for exactly what
becomes a block in each. Two limits that show up in practice:

- A **scanned PDF with no text layer is rejected — but not at upload time.** The upload
  call only checks the file extension and, for DOCX, the zip signature, and answers `202`
  as soon as the file is stored. Parsing happens afterwards, in the background ingestion
  job; a scanned PDF with no extractable text (Ragmux does not run OCR) fails there, and
  the document ends up `failed` with the reason in its `error` field — not as an error on
  the upload response.
- **PDF parsing runs isolated**, in a disposable `ragmux pdf-extract` child process, so a
  malformed or adversarial PDF can only take down its own parse job. It gets 60 seconds
  and 2000 pages, and the two limits behave differently. Past 60 seconds the document is
  marked `failed` with the reason recorded. Pages beyond the 2000th are **silently
  ignored**: the document still ingests as `ready`, with only its first 2000 pages
  searchable, so split a longer PDF yourself if the tail matters.

Watch `GET /admin/api/rag-stores/{id}/documents` for `status` — `pending` →
`processing` → `ready` or `failed` — before you assume a document is searchable.

## 3. Chunking

`chunk_size` (default `1000`, range 200-20000) and `chunk_overlap` (default `200`, must
stay below `chunk_size`) decide how a document is cut. `contextual_chunks` (on by
default) prefixes the file name and section path to the text that gets *embedded*, so the
vector reflects where the passage sits — the stored content and what's sent to the model
are unaffected.

- **Long technical documents** (manuals, specs) tolerate — and usually benefit from —
  a larger `chunk_size`: more surrounding context per passage, fewer chunks fighting each
  other in the ranking.
- **Short, self-contained material** (an FAQ, a glossary) wants a smaller `chunk_size`:
  a big chunk just dilutes one atomic answer with its neighbours.

**Changing `chunk_size`, `chunk_overlap` or `contextual_chunks` on a store that already
has documents needs a reprocess** — the store response flags this with
`reprocess_recommended: true`. Re-run ingestion with `POST /admin/api/rag-stores/{id}/reprocess`
(the whole store) or `POST /admin/api/documents/{id}/reprocess` (one document). Changing
the *search backend* (next section) never triggers this flag — it reads the same
`chunks.content` either way and touches no embeddings.

## 4. Search mode

`search_mode` is `vector` or `hybrid` (default). Vector search is cosine nearest-neighbour
in embedding space alone. Hybrid fuses the vector ranking with a lexical ranking using
reciprocal rank fusion — `score = 1/(60 + rank)` on each side, summed — over a candidate
pool of `3 × top_k` before fusing (with `rerank` on, the pool is `max(top_k,
rerank_candidates)` instead).

Reach for **hybrid** when exact terms matter: a product code, an error string, a person's
name — things an embedding model may place nowhere near the query semantically, but that
a lexical match finds immediately. Plain **vector** is enough when the question is purely
about meaning and the corpus has little exact-term structure to exploit.

## 5. Search backend

`search_backend` picks who answers hybrid search's lexical half: `pgvector` (default,
PostgreSQL full-text ranking) or `pg_search` (ParadeDB's BM25). Switching between them
**never needs a reprocess** — both read the same `chunks.content`, neither touches
embeddings.

A few things worth knowing before you flip it:

- The BM25 index is **built lazily**, on the first hybrid search after a store is set to
  `pg_search` — not at migration time. While it builds it holds a lock that blocks
  ingestion writes, so switch during a quiet period, not mid-upload.
- `fts_config` (default `simple`) is **silently ignored** once `search_backend` is
  `pg_search` — the BM25 index is global and tokenises once at index time, so there's no
  per-store query-time configuration left to apply. The search response echoes the
  store's `fts_config` so that stays visible.
- On the **`pgvector` backend** it matters the other way round. Chunks are always indexed
  with `simple`, so a stemming config (`english`, say) parses queries into stems the index
  never holds and can miss matches in hybrid search. Since 0.4.2 Ragmux logs a warning when
  such a config is saved or at startup, and the admin API response carries it; behavior is
  unchanged, and `simple` is the setting to keep until per-store indexing languages arrive.
- **Saving `search_backend: "pg_search"` on a server without the extension is refused
  outright**, with `400` naming the extension — check
  `GET /admin/api/search-backends` first if you're not sure it's installed. The automatic
  fallback to `pgvector` only covers a store that reaches that state another way (a dump
  restored onto a plain PostgreSQL, or an extension that was available and later isn't) —
  that case degrades instead of failing searches, but it can't be reached by simply
  flipping the setting on an unsupported server.
- The BM25 tokenizer (including stemming) is set instance-wide with `PG_SEARCH_TOKENIZER`,
  not per store.

## 6. Reranking

`rerank` is off by default. With it on, the top `rerank_candidates` (default `15`, range 1-100) fused hits get
reordered before being cut down to `top_k`. `rerank_backend` picks who does the reordering:
`llm` (default — your own project's chat model runs one full completion over the
candidates; no extra service, but the slowest and most expensive option), `cohere`, or
`voyage` (both a single dedicated scoring call, fast). The API backends need a rerank
connection set on `rerank_connection_id`; `llm` must leave it `null`. `RERANK_TIMEOUT`
overrides the defaults (`llm` 10 s, the API backends 5 s) instance-wide.

**A rerank timeout is not an error.** The request falls back to the pre-rerank fused
order and the fallback is logged — nothing fails, nothing is dropped.

Reach for reranking when the baseline already shows the right passage coming back, just
not near the top — that's exactly the gap reranking closes. If the right passage isn't in
the candidate set at all, reranking has nothing to reorder; fix retrieval first.

## 7. Distance cut-off

`max_distance` (default `0` = off, range 0-2, cosine distance) drops any candidate beyond
the threshold, in both search modes, before reranking. It's the tool for keeping
unrelated passages out of the prompt when a question has no real answer in the store.

Tuning it is empirical, not arithmetic: fire a handful of queries you know the store
should and shouldn't be able to answer through the retrieval tester, read off the
`distance` each hit comes back with, and pick a threshold that sits in the gap between
the two groups. Overshoot and the store starts answering "no context found" to questions
it used to handle — that failure looks exactly like a broken store, so if retrieval
suddenly goes quiet, `max_distance` is the first thing to check.

## 8. `top_k` and the context budget

`top_k` (default `5`, ≤ 50) is how many passages get injected per request. Every injected
passage is prompt tokens — it counts against the same context budget as the rest of the
conversation and against the project's token limits. Raising `top_k` to catch more recall
has a direct cost in tokens, and — when `rerank` is on — in reranker latency too, since
reranking runs over `max(top_k, rerank_candidates)` candidates before the result is cut to
`top_k`; it isn't a free dial.

## 9. Quotas and capacity

`max_documents` and `max_bytes` (both `0` = unlimited) cap what a single store can hold.
An instance-wide ceiling — `MAX_DOCUMENTS_PER_STORE` / `MAX_BYTES_PER_STORE_MB` — sits
above every store; whichever of the store's own limit and the instance ceiling is smaller
(and non-zero) is what actually applies. An upload that would cross either answers `422`
with `code: "store_quota"`. **What "nothing written" covers depends on the request:** a
single-file upload that would exceed the quota is rejected before it's stored — genuinely
nothing written. A multi-file upload processes files one at a time and checks the quota
as it goes, so files accepted earlier in the same request are already stored and enqueued
by the time a later file trips the limit and the request fails with `422`. Don't retry a
failed multi-file upload as-is — it re-ingests (and re-embeds) whatever already went
through before the failure. Reprocessing an existing document never counts against either
quota — only new uploads do.

## 10. Retrieval without a chat model: `/v1/retrieve`

When your application builds its own prompt — or you want to see exactly what a store
returns — `POST /v1/retrieve` runs the project's search and hands back the passages with no
completion step:

```bash
curl -s localhost:8765/v1/retrieve \
  -H "Authorization: Bearer sk-proj-..." -H 'Content-Type: application/json' \
  -d '{"query": "how many vacation days do I get?", "top_k": 5}'
```

`query` is required; `top_k` (1-50) defaults to the store's own. The store's search mode,
backend, rerank and distance settings all apply, and a request cannot override them. The
response carries `hits` (each with `content`, `score`, `distance` and `metadata`), plus
`mode`, `backend`, `reranked` and `rerank_fallback`, so the same fields the retrieval
tester shows are available from code. Two things to know:

- **Access follows the key's scopes, not who created it.** A key a viewer minted for the
  project works if it carries `retrieve`. A project `sk-proj-…` key needs no scope.
- **It can cost chat tokens.** With `rerank_backend: llm`, the rerank step is a call to the
  project's chat connection, so a key holding only `retrieve` can cause it; those tokens
  count against the project's limits. A project without a RAG store answers `400` with
  code `no_rag_store`.

## 11. Reranking your own candidates: `/v1/rerank`

`POST /v1/rerank` reorders documents *you* send against a query, in Cohere's request and
response shape, so a Cohere SDK pointed at Ragmux works. It is independent of the store's
`rerank` setting — use it when candidates come from somewhere else.

```bash
curl -s localhost:8765/v1/rerank \
  -H "Authorization: Bearer sk-proj-..." -H 'Content-Type: application/json' \
  -d '{"query": "vacation days", "top_n": 2,
       "documents": ["Leave policy: 25 days.", "Parking rules.", {"text": "Sick leave: 10 days."}]}'
```

Up to 1000 documents, each a string or an object with a `text` string. `results` comes
back sorted by `relevance_score`, with `index` pointing into your `documents`. The `model`
field is optional: it names a `rerank` route. Leave it empty, or send the model name of
the store's `rerank_connection_id` connection, and that connection is used. Which
connection answers decides how the scores read:

- **`cohere_rerank` / `voyage_rerank`**: scores are the provider's own.
- **A chat connection**: asked to rank at most 100 documents, and `relevance_score` is
  derived from rank (`1.0` down to `1/r`), with unranked documents at `0`. Treat it as an
  order, not a probability.

The endpoint needs the `rerank` scope. A store with no `rerank_connection_id` and no
matching route has nothing to answer with: `404` with code `model_not_found`.

## Checklist

Retrieval looking wrong? Work down this list in order:

1. **Confirm the document is `ready`**, not still `processing` or `failed`.
2. **Run the query through the retrieval tester** and read the per-stage latency and the
   raw hits — don't guess from the final chat response.
3. **Name the failure** — wrong passage, right passage ranked low, or nothing at all —
   each points at a different section above.
4. **Wrong passage entirely:** check `chunk_size` against your document shape, and
   whether `search_mode` should be `hybrid` for exact-term matches.
5. **Right passage, low rank:** turn on `rerank`, or check whether it's silently falling
   back (`rerank_fallback` on the search response).
6. **Nothing returned:** check `max_distance` isn't cutting too aggressively.
7. **Switching `search_backend`** if lexical ranking quality matters and BM25 is
   available — no reprocess needed, so it's cheap to try.
8. **Still stuck:** re-check the embedding connection itself — a mismatched or
   degraded embedding model undermines every setting above it.
9. **Want the passages without the chat model?** Call `/v1/retrieve` (section 10) and
   compare `hits` against what the prompt got.
