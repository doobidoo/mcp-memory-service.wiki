# Performance Optimization

Reviewed 2026-11-06 against v12.6.0 and current GitHub main. Python 3.11+ is required.

Measure a representative workload before changing settings. Search time includes embedding generation, candidate retrieval, filters, optional reranking and serialization; a database-only timing is not the full request latency.

## Choose the deployment first

| Backend | Performance considerations |
|---|---|
| SQLite-vec | Local vector search without a remote storage request. Corpus size, filtering, disk and embedding/model initialization still matter. |
| Hybrid | Reads from local SQLite-vec with background synchronization to Cloudflare or an HTTP secondary. Measure local request latency separately from sync lag, queue growth and failures. |
| Milvus | Measure the vector database, network and service together; behavior depends on the Milvus deployment and index. |
| Cloudflare | Remote services and network latency are part of each operation. Account for service limits and the retrieval recall ceiling. |

Hybrid is not restricted to Cloudflare. The [self-hosted sync hub guide](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/guides/self-hosted-sync-hub.md) describes the HTTP-secondary topology, authentication and embedding-model compatibility checks. Hybrid background sync and the separately configured delta event-log sync are different mechanisms.

Use [Storage Backends](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/guides/STORAGE_BACKENDS.md) for setup. No backend has unlimited throughput, zero operational latency or a universal 5 ms response time.

## Establish a baseline

Record the service version, backend, memory count, stores, query/filter mix, embedding model, quality/reranking model, hardware and concurrency. Measure:

1. Cold startup and first query separately from warm queries.
2. End-to-end median and p95 latency, error rate and useful-result rate on a fixed query set.
3. Memory use and CPU under the intended concurrency.
4. For sync deployments, convergence lag and failed cycles as well as foreground requests.

Use the same dataset and filters when comparing settings. A faster query that loses the needed memories is a regression.

## Bound retrieval and response size

Arguments for the MCP tool `memory_search`:

```json
{"query": "authentication architecture", "limit": 5, "max_response_chars": 12000}
```

`limit` bounds returned memories; `max_response_chars` bounds the formatted response at memory boundaries. Neither is a guarantee that the underlying backend scans only that many rows. Use tags, time and store filters when they express the actual information need.

For graph-based exploration, use `memory_explore` followed by `memory_detail` to select entities before pulling more content. Prerequisites and backend limitations are in [Token-Efficient Retrieval](20-Token-Efficient-Retrieval).

## Keep quality weighting and query reranking separate

Quality weighting uses stored quality scores. Example for `memory_search`:

```json
{"query": "authentication architecture", "limit": 5, "quality_boost": 0.3}
```

Query-aware ONNX reranking is a separate stage. It is off by default and needs both the server setting and the request flag:

```bash
export MCP_RERANK_ENABLED=true
export MCP_RERANK_CANDIDATES=40
export MCP_RERANK_MODEL=Xenova/bge-reranker-base
```

`memory_search`:

```json
{"query": "authentication architecture", "limit": 5, "rerank": true, "include_debug": true}
```

The defaults are 40 candidates and `Xenova/bge-reranker-base`; only configured, loadable models can run. Check the debug information and service logs rather than assuming the stage executed. With reranking and debug enabled, current releases expose per-stage rerank timing. Reducing the candidate pool can reduce work but may also reduce recall.

The quality model, the search reranker and the embedding model are separate roles. See [Quality System](14-Memory-Quality-System-Guide) and [ONNX Evaluation](15-ONNX-Quality-Evaluation).

## Model and resource tuning

- Compare cold model initialization with warm inference. Export or provision matching artifacts before an offline deployment.
- Check the actual ONNX Runtime execution provider. A machine with a GPU does not imply that the installed runtime uses it.
- `MCP_ORT_THREADS` caps the quality/reranking ONNX session's intra-op thread pool; 0 uses the runtime default. Benchmark on the target machine rather than maximizing every worker and thread count together.
- The service supports [external embedding endpoints](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/deployment/external-embeddings.md), but backend compatibility and model/dimension requirements must be checked before switching an existing database.
- Do not change an embedding model on an existing store without following the migration/re-embedding procedure. Matching vector dimensions alone does not make two models compatible.

## Diagnose before changing storage

```bash
memory info
memory health
memory logs -n 50
```

These commands concern the local service managed by the CLI. For remote services, inspect that deployment's logs and authenticated `/api/health` endpoint. Compare sync errors, model failures and filtering behavior with the observed slow requests.

Back up before database maintenance. Do not toggle journal modes, remove indexes or apply generic cache/worker settings to a live database as an unexplained performance recipe. Use the [production guide](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/deployment/production-guide.md) for the supported process/deployment model.

Historical timing and optimization case studies are in the [page history](https://github.com/doobidoo/mcp-memory-service/wiki/05-Performance-Optimization/_history); they are not current capacity guarantees.
