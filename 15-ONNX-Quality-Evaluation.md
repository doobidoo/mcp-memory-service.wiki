# ONNX Quality Evaluation

Reviewed 2026-11-06 against v12.6.0 and current GitHub main. Python 3.11+ is required.

This page covers the local quality and query-reranking runtime. For score composition, human feedback and providers, start with [Quality System](14-Memory-Quality-System-Guide).

## Three model roles

| Role | What it measures |
|---|---|
| Embedding model | Vector representation used for semantic retrieval. |
| Quality classifier | A learned judgment about the content's quality according to its training task. |
| Cross-encoder/reranker | Relevance of a query and candidate memory considered together. |

A relevance score is not an absolute quality score or proof of correctness. Do not compare numbers across different models as if their scales were interchangeable. Evaluating text against itself can inflate relevance without demonstrating usefulness.

## Current model choices

| Model | Role in the supported registry |
|---|---|
| `ms-marco-MiniLM-L-6-v2` | Legacy relevance ranker; the default in environment-based quality initialization. |
| `nvidia-quality-classifier-deberta` | Content-quality classifier; can undervalue useful technical fragments and favor prose. |
| `Xenova/bge-reranker-base` | Query reranker; the default for the optional search rerank stage. |
| `Xenova/ms-marco-MiniLM-L-6-v2` | Pre-exported/int8 relevance-ranker option. |

Set model names explicitly for reproducible experiments. The dataclass constructor and `from_env()` do not have identical quality-model defaults; normal server scoring uses the environment-based configuration. Choosing a different model does not automatically rescore historical memories.

## Install inference or export dependencies

For existing exported ONNX artifacts, install runtime/tokenizer support:

```bash
python -m pip install 'mcp-memory-service[sqlite]'
```

If the model needs exporting from a source model, also install the optional ML stack, including the export dependencies:

```bash
python -m pip install 'mcp-memory-service[sqlite,ml]'
```

The loader can use a compatible existing `model.onnx` and tokenizer artifacts without transformers. Without an exported graph, it needs the source model and ML dependencies for export. An installed embedding model is not a substitute for the quality/reranking artifacts.

## Artifact location and offline use

The default quality-model parent directory is `~/.cache/mcp_memory/onnx_models`; each model uses its own subdirectory. To use a provisioned directory:

```bash
export MCP_QUALITY_ONNX_MODEL_DIR=/path/to/provisioned/onnx_models
```

The loader appends the selected model name. For the lightweight tokenizer path, include the matching `tokenizer.json` alongside `model.onnx`. Names containing `/`, such as `Xenova/bge-reranker-base`, also affect the subdirectory layout.

Provision and verify artifacts before disconnecting. Offline operation cannot populate an empty cache. Confirm the same artifacts and tokenizer settings when comparing scores across machines.

## Configure local scoring

```bash
export MCP_QUALITY_AI_PROVIDER=local
export MCP_QUALITY_LOCAL_MODEL=ms-marco-MiniLM-L-6-v2
export MCP_QUALITY_LOCAL_DEVICE=cpu
```

`auto`, `cpu`, `cuda`, `mps` and `directml` are validated device preferences. Actual execution depends on the ONNX Runtime providers installed on the host. Check the logged active provider; selecting a device or owning a GPU does not prove acceleration is available. `rocm` is not accepted as `MCP_QUALITY_LOCAL_DEVICE` in this release.

`MCP_ORT_THREADS` controls the ONNX session's intra-op threads; 0 uses the runtime default. Benchmark the setting alongside the other workloads on the machine.

## Optional query-aware search reranking

Enable the server gate:

```bash
export MCP_RERANK_ENABLED=true
export MCP_RERANK_CANDIDATES=40
export MCP_RERANK_MODEL=Xenova/bge-reranker-base
```

Then pass these arguments to MCP `memory_search`:

```json
{"query": "authentication architecture", "limit": 5, "rerank": true, "include_debug": true}
```

Without the server gate, `rerank` does not load or run the optional stage. Check the result diagnostics and logs for loading/scoring failures or fallback behavior. Reranking candidates for a query is separate from rewriting a memory's persistent quality metadata.

## Inspect or evaluate a stored score

Pass to MCP `memory_quality`:

```json
{"action": "get", "content_hash": "replace-with-existing-hash"}
```

For explicit evaluation and persistence of a memory's quality, use the authenticated REST `/api/quality/memories/{content_hash}/evaluate` endpoint shown in [Quality System](14-Memory-Quality-System-Guide). Inspect `quality_provider`, component scores, `computed_quality` and any `user_rating`. Local failure can fall back to implicit signals; a successful request alone does not establish that ONNX ran.

## Historical scores and reset scripts

Do not mass-reset `quality_score` as a generic repair. Modern records retain a separate machine origin and human rating; rewriting only one field can leave inconsistent meaning. The historical reset helper is not a model migration or a complete reset of all these fields.

Before a bulk change, back up the actual database, inspect representative rows and determine exactly which fields and provider history should change. Prefer a reviewed, scoped rescore procedure that preserves human feedback. This page intentionally does not provide a destructive one-line reset recipe.

## Measure quality and latency

Use representative technical fragments and prose, a fixed query set and human relevance judgments. Record exact model/artifacts, provider, hardware, thread count, corpus and cold/warm conditions. Measure end-to-end p50/p95 and whether reranking improves useful results, not only the raw inference time.

The former v8-era timing and score-distribution examples are in the [page history](https://github.com/doobidoo/mcp-memory-service/wiki/15-ONNX-Quality-Evaluation/_history). They are not capacity guarantees for today's models or hardware.

Implementation references: [model registry/configuration](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/quality/config.py), [ONNX loader](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/quality/onnx_ranker.py), [search rerank stage](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/quality/search_rerank.py).
