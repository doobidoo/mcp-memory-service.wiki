# Token-Efficient Retrieval

Your agent's context is filling up with memory search results it never reads. This page is
the fix, in the order you should try it.

Reference detail for every parameter lives in
[`docs/guides/token-efficient-retrieval.md`](https://codeberg.org/doobidoo/mcp-memory-service/src/branch/main/docs/guides/token-efficient-retrieval.md)
in the repository. This page is the walkthrough.

## Symptom

`memory_search` returns 10,000+ tokens per call. The results are relevant — you can see the
matches are useful — but most of the content is paid for and skimmed.

This gets worse the larger the store. It is not a sign of anything misconfigured; the
default `memory_search` has no response ceiling.

## Step 1: put a ceiling on it

Two parameters, both available today on every backend, no setup:

```json
{"query": "replication message bus consistency", "limit": 5, "max_response_chars": 30000}
```

- `limit` (default 10) caps the number of memories.
- `max_response_chars` (default unlimited) caps total size. It truncates **between**
  memories, never mid-content, and prepends a header saying how many results and characters
  it dropped — so you can tell the difference between "that's all there was" and "there was
  more".

Start at 30000-50000. If you find yourself regularly hitting the ceiling, the query is
probably too broad rather than the ceiling too low.

For most people this is the whole answer. The rest of this page is for when you want an
overview before pulling content at all.

## Step 2: overview first, content second

`memory_explore` returns a map of entities with a few ranked chunks each. `memory_detail`
then returns the full ranked list for one entity. The agent decides where to drill in
before spending context.

```json
{"query": "authentication design", "max_entities": 5, "chunks_per_entity": 2}
```

then, with an `entity_id` from that response:

```json
{"entity_id": "authentication-design", "limit": 20, "include_related": false}
```

### This needs setup, and it fails quietly without it

`memory_explore` returns `{"entities": [], "count": 0}` for **every** query until the entity
graph has something in it. Nothing populates it by default. Check with `memory_graph`:

```json
{"action": "list_entities", "limit": 10}
```

`{"entities": [], "total": 0}` means there is nothing to explore yet. Then pick one:

| Situation | Do this |
|---|---|
| Memories you already have | `memory_quality` with `{"action": "maintain", "dry_run": false}` |
| Memories from now on | set `MCP_ENTITY_LINKING_ENABLED=1` and restart |
| One specific memory | `memory_graph` with `{"action": "extract_entities", "hash": "<hash>"}` |

The `dry_run` default is `true`. A default `maintain` call counts candidate entities and
stores **none** of them, which looks exactly like a run that found nothing.

Graph storage exists on the `sqlite_vec`, `hybrid` and `milvus` backends. Cloudflare has
none — these tools are unavailable there.

### The scan limit, on a large store

`maintain` processes at most `MCP_MAINTAIN_SCAN_LIMIT` memories per run — **default
2000** — and takes the first N in storage order. Running it again re-scans the same N. It
does not walk forward through the store, so on anything larger than the limit the tail is
never reached however many times you run it.

```bash
# unlimited; expect the run to take proportionally longer
MCP_MAINTAIN_SCAN_LIMIT=0 memory restart
```

On any store larger than the limit, everything past the first N stays unreached, permanently,
no matter how often you run it.

## What actually becomes an entity

Extraction is pattern-based and deliberately high-precision. It is **not** semantic NER.
It finds:

- `@mentions` → typed `person`
- `#hashtags` → typed `tag`
- URLs
- file paths
- the memory's **tags**
- terms you list in `MCP_ENTITY_CUSTOM_TERMS` (comma-separated, matched on word boundaries)

"Postgres", "Kafka" and "OAuth" appearing in prose do not become entities. If your memories
are well tagged but their content has none of the patterns above, your tags are doing
essentially all the work — which is why tags being silently dropped left graphs empty
([issue #218](https://codeberg.org/doobidoo/mcp-memory-service/issues/218), fixed on `main`,
not yet in a release at the time of writing).

Domain-specific extraction is pluggable via `MCP_ENTITY_EXTRACTOR_MODULES`
(`module.path:ClassName`, implementing the `DomainExtractor` protocol).

## Two things to know before you trust the output

- **`summary` is not a summary.** It is the first sentence of up to three of the entity's
  top chunks, each cut at 150 characters. Chunk content itself is capped at 500. Useful for
  deciding where to look; not a description of the entity.
- **Entity selection ignores your query.** `memory_explore` takes the first `max_entities`
  entities the graph returns and uses your query only to pick which chunks hang off them. On
  a store with more entities than that, the ones you care about may simply not appear. An
  entity with no chunk matching your query inherits the query's top chunks instead, with
  nothing in the response marking it as a fallback.

  Both are tracked in
  [issue #220](https://codeberg.org/doobidoo/mcp-memory-service/issues/220). Until it is
  resolved, read `memory_explore` as "what do I know about, broadly" rather than "what do I
  know about X".

## Calling from code instead of as an MCP tool

The code-execution interface has compact result types (`CompactMemory`,
`CompactSearchResult`) that cost 85-91% fewer tokens than full `Memory` objects. See
[`docs/api/code-execution-interface.md`](https://codeberg.org/doobidoo/mcp-memory-service/src/branch/main/docs/api/code-execution-interface.md).

## Summary

| Situation | Reach for |
|---|---|
| Responses too large | `limit` + `max_response_chars` |
| Want an overview before pulling content | `memory_explore` → `memory_detail` |
| Restrict to one known entity | `memory_search` with `entity` |
| Calling from Python | code-execution interface, compact types |

Related: [Graph Database Architecture](./19-Graph-Database-Architecture) ·
[Performance Optimization](./05-Performance-Optimization)
