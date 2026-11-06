# Memory Quality System Guide

**Reviewed:** 2026-11-06 · **Release baseline:** [v12.6.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.6.0) · **Python:** 3.11+

[Home](Home) · [Installation](01-Installation-Guide) · [Dashboard](Web-Dashboard-Guide) · [Token-Efficient Retrieval](20-Token-Efficient-Retrieval)

The quality system records machine scores, usage signals and human feedback. These can influence search ranking and consolidation, but a high score is not proof that a memory is correct. Keep quality, relevance to a query and factual accuracy separate.

## Choose a scoring mode

- **Implicit only:** use access history and retrieval positions without a quality model or external scoring request. A useful starting point for technical notes, paths and short fragments that prose classifiers may underrate.
- **Local model:** run ONNX inference on the server. A relevance ranker evaluates a query/memory pair; a quality classifier evaluates the content. Their scores do not mean the same thing.
- **LLM provider:** score through an explicitly configured endpoint. A local OpenAI-compatible endpoint can keep scoring on your infrastructure; a remote provider receives the scoring input.

For implicit-only scoring, set these variables in the service environment and restart it:

```bash
export MCP_QUALITY_SYSTEM_ENABLED=true
export MCP_QUALITY_AI_PROVIDER=none
export MCP_QUALITY_BOOST_ENABLED=false
export MCP_QUALITY_IMPLICIT_BLEND_ENABLED=false
```

`none` disables AI scoring, not the entire quality system. It still uses implicit signals when evaluated. Changing providers does not automatically rescore every existing memory; see the explicit evaluation endpoint below.

## Defaults and configuration

These defaults describe normal environment-based initialization with no overrides. Set the model explicitly when comparing deployments or using the Python library directly; a directly constructed `QualityConfig` has a different model default from `QualityConfig.from_env()`.

| Variable | Default | Purpose |
|---|---|---|
| `MCP_QUALITY_SYSTEM_ENABLED` | `true` | Enable the quality system. |
| `MCP_QUALITY_AI_PROVIDER` | `local` | Select the scoring provider. |
| `MCP_QUALITY_LOCAL_MODEL` | `ms-marco-MiniLM-L-6-v2` | Local query/document relevance model. This is not an absolute-quality classifier. |
| `MCP_QUALITY_LOCAL_DEVICE` | `auto` | Device preference; validated values are `auto`, `cpu`, `cuda`, `mps`, `directml`. Actual acceleration depends on installed ONNX Runtime providers. |
| `MCP_QUALITY_BOOST_ENABLED` | `false` | Enable quality-boosted retrieval in storage paths that use the global setting. Explicit MCP and REST search options are described below. |
| `MCP_QUALITY_BOOST_WEIGHT` | `0.3` | Search-side quality weight, from 0 to 1. |
| `MCP_QUALITY_IMPLICIT_BLEND_ENABLED` | Unset: inherits `MCP_QUALITY_BOOST_ENABLED` | Blend implicit signals into the stored machine score. Set explicitly to keep this choice independent of search boosting. |
| `MCP_QUALITY_IMPLICIT_WEIGHT` | Unset: inherits `MCP_QUALITY_BOOST_WEIGHT` | Implicit share of that stored-score blend, from 0 to 1. |
| `MCP_QUALITY_FALLBACK_ENABLED` | `false` | Optional multi-model DeBERTa/MS-MARCO scoring mode; not required for ordinary operation. |

Search boosting and stored-score blending are different controls. For example, to enable the global search boost while keeping stored scores unblended:

```bash
export MCP_QUALITY_BOOST_ENABLED=true
export MCP_QUALITY_BOOST_WEIGHT=0.3
export MCP_QUALITY_IMPLICIT_BLEND_ENABLED=false
```

Environment changes take effect when the service restarts. They do not rewrite existing scores merely by being set.

## Providers and privacy

| `MCP_QUALITY_AI_PROVIDER` | Additional configuration | Behavior |
|---|---|---|
| `none` | None | Implicit signals only. |
| `local` | Model artifacts and an appropriate ONNX Runtime installation | Local inference; falls back to implicit signals if local scoring fails. |
| `openai-compatible` | `MCP_QUALITY_AI_BASE_URL`, `MCP_QUALITY_AI_MODEL`; optional `MCP_QUALITY_AI_API_KEY` | Calls the configured endpoint; falls back to implicit signals if scoring fails. |
| `groq` | `GROQ_API_KEY` | Calls Groq; falls back to implicit signals on failure. |
| `gemini` | `GEMINI_API_KEY` | Calls Gemini; falls back to implicit signals on failure. `GOOGLE_API_KEY` is not read by this configuration. |
| `auto` | Optional Groq/Gemini keys | Tries local scoring, then eligible configured Groq and Gemini providers, then implicit signals. An OpenAI-compatible endpoint requires explicit `openai-compatible` selection. |

### OpenAI-compatible endpoint

Example for a local Ollama-compatible endpoint; replace the model with one installed on that server:

```bash
export MCP_QUALITY_AI_PROVIDER=openai-compatible
export MCP_QUALITY_AI_BASE_URL=http://127.0.0.1:11434/v1
export MCP_QUALITY_AI_MODEL=your-installed-model
# If the endpoint requires authentication:
export MCP_QUALITY_AI_API_KEY=your-endpoint-key
```

For Groq or Gemini, select that provider and supply its key:

```bash
# Groq
export MCP_QUALITY_AI_PROVIDER=groq
export GROQ_API_KEY=your-groq-key
```

```bash
# Gemini
export MCP_QUALITY_AI_PROVIDER=gemini
export GEMINI_API_KEY=your-gemini-key
```

External scoring can send memory content and query context to the provider. With `auto`, available keys can enable a remote fallback after local failure. Choose `local` or `none` to prevent that cloud fallback. Local inference may still require initial artifact downloads; it is not the same as an air-gapped installation. Costs and latency depend on the provider, model and workload, not a fixed monthly allowance.

## Local models and installation

The default MS-MARCO model is a relevance ranker. `nvidia-quality-classifier-deberta` is an alternative content-quality classifier; its scores can favor prose over useful technical fragments. Validate either model on representative memories before using score thresholds for decisions about your corpus. The optional DeBERTa/MS-MARCO rescue mode does not turn relevance into factual correctness.

The embedding model used for semantic search and the quality/reranking model are separate. A working embedding model does not establish that a quality model is loaded.

For local quality inference with existing exported artifacts, the `sqlite` extra supplies ONNX Runtime, tokenizers and Hugging Face support:

```bash
python -m pip install 'mcp-memory-service[sqlite]'
```

If a quality model must be exported from its source model, install the optional ML dependencies as well:

```bash
python -m pip install 'mcp-memory-service[sqlite,ml]'
```

The quality cache defaults to `~/.cache/mcp_memory/onnx_models/<model_name>/`. `MCP_QUALITY_ONNX_MODEL_DIR` overrides the parent directory. Pre-exported inference needs the matching `model.onnx` and tokenizer artifacts; `tokenizer.json` allows the lightweight tokenizer path without transformers. Without a compatible exported graph, export needs the ML dependencies and cached or downloadable source artifacts.

For offline use, provision the artifacts before disconnecting and verify that the intended model and tokenizer load. An empty cache cannot be populated by offline mode alone. Hardware support depends on the runtime build and available execution providers; `rocm` is not a valid `MCP_QUALITY_LOCAL_DEVICE` value in this release.

## How scores are composed

### Machine score and implicit signals

Implicit signals combine normalized access frequency (40%), recency (30%) and retrieval position (30%). They describe usage, not an independent judgment of truth.

The stored machine score is the selected evaluator's result unless implicit blending is enabled. When enabled:

```text
computed_quality = (1 - implicit_weight) * evaluator_score
                   + implicit_weight * implicit_score
```

The evaluator may itself have fallen back to implicit signals. Inspect `quality_provider` and `quality_components`; do not assume a numeric score proves a model ran. There is no fixed 50/50 blend.

### Human feedback

| Metadata field | Meaning |
|---|---|
| `computed_quality` | Machine-origin score, retained independently of a human rating. |
| `user_rating` | Human feedback: -1, 0 or +1. |
| `quality_score` | Materialized effective score used by quality-aware search. |

A valid human rating takes precedence for the effective score:

| Human rating | Effective score |
|---|---|
| -1 | 0.25 |
| 0 | 0.5 |
| +1 | 0.9 |

Without a human rating, the effective score uses the machine score, or 0.5 if neither origin is available. A neutral rating is still a rating; it does not remove the override. Rescoring preserves an existing human rating. This is not a 60/40 mix of human and machine values.

### Retention and associations

Consolidation's quality-based forgetting reads `computed_quality`, falling back to the effective score for older memories without the separate machine field. A human down-vote changes search ranking without directly replacing the machine value used for retention.

| Setting | Default |
|---|---|
| `MCP_QUALITY_RETENTION_HIGH` | 365 days for machine quality at least 0.7 |
| `MCP_QUALITY_RETENTION_MEDIUM` | 180 days for machine quality at least 0.5 and below 0.7 |
| `MCP_QUALITY_RETENTION_LOW_MIN` | 30 days, low-quality lower bound |
| `MCP_QUALITY_RETENTION_LOW_MAX` | 90 days, low-quality upper bound |

These thresholds participate in forgetting-candidate selection; they are not exact deletion deadlines or protection guarantees. Other relevance, access, protection and consolidation settings also apply. See [Memory Consolidation](Memory-Consolidation-System-Guide).

Association-based quality adjustments are a separate consolidation feature, not the search-side boost or implicit-score blend. More edges are not proof of better content. See the [feature reference](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/features/association-quality-boost.md) for that mechanism.

## MCP examples

Use these JSON objects as arguments to the named MCP tool. They are not shell commands. Old v9-era aliases were removed in v11; see the [migration mapping](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md).

### Inspect and rate a memory

`memory_quality`:

```json
{"action": "get", "content_hash": "replace-with-existing-hash"}
```

`memory_quality` uses a string enum for `rating` in its advertised MCP schema:

```json
{"action": "rate", "content_hash": "replace-with-existing-hash", "rating": "1", "feedback": "Useful and verified"}
```

`memory_quality` distribution analysis:

```json
{"action": "analyze", "min_quality": 0.0, "max_quality": 1.0}
```

### Search with a quality weight

`memory_search` accepts a numeric `quality_boost` from 0 to 1:

```json
{"query": "authentication architecture", "limit": 5, "quality_boost": 0.3}
```

Do not pass `quality_boost: true` and `quality_weight` to this MCP tool. The separate `rerank` option is query-aware ONNX reranking, gated by `MCP_RERANK_ENABLED`; it is distinct from weighting stored quality scores.

## REST examples

The running server's `/api/docs` is the endpoint reference. Use the deployed server URL, an existing memory hash and an API key with the access required by the operation. OAuth Bearer authentication is an alternative. Rating and evaluation write metadata and require write access.

```bash
MEMORY_BASE_URL=http://127.0.0.1:8000
MEMORY_HASH=replace-with-existing-hash
MEMORY_API_KEY=replace-with-your-api-key

# Inspect quality metadata
curl --fail "$MEMORY_BASE_URL/api/quality/memories/$MEMORY_HASH" \
  -H "X-API-Key: $MEMORY_API_KEY"

# Rate: REST expects a numeric rating, unlike the MCP schema's string enum
curl --fail -X POST "$MEMORY_BASE_URL/api/quality/memories/$MEMORY_HASH/rate" \
  -H "X-API-Key: $MEMORY_API_KEY" -H "Content-Type: application/json" \
  -d '{"rating": 1, "feedback": "Useful and verified"}'

# Evaluate this memory with the selected provider and persist the resulting scores
# An optional query can be supplied for relevance scoring; {} supplies no query
curl --fail -X POST "$MEMORY_BASE_URL/api/quality/memories/$MEMORY_HASH/evaluate" \
  -H "X-API-Key: $MEMORY_API_KEY" -H "Content-Type: application/json" \
  -d '{}'

# REST search uses a Boolean switch and a separate numeric weight
curl --fail -X POST "$MEMORY_BASE_URL/api/search" \
  -H "X-API-Key: $MEMORY_API_KEY" -H "Content-Type: application/json" \
  -d '{"query": "authentication architecture", "n_results": 5, "quality_boost": true, "quality_weight": 0.3}'

# Distribution and recent trends
curl --fail "$MEMORY_BASE_URL/api/quality/distribution" \
  -H "X-API-Key: $MEMORY_API_KEY"
curl --fail "$MEMORY_BASE_URL/api/quality/trends?days=30" \
  -H "X-API-Key: $MEMORY_API_KEY"
```

Quality inspection reports effective scores and supporting metadata. Inspect the underlying memory metadata for the separately stored machine origin when diagnosing a human override. Evaluation does not guarantee the selected model succeeded: check the reported provider for a fallback.

## Maintenance

`memory_quality` supports `maintain` and `maintain_status` in addition to rating and inspection. Start with a preview:

```json
{"action": "maintain", "dry_run": true}
```

The report covers cleanup, conflicts, stale memories, a quality snapshot and related maintenance steps. It is not a request to rescore every memory. Preview can skip mutation-dependent work; read the step reports and errors rather than treating it as a complete simulation.

Use `memory_quality` to inspect the last run:

```json
{"action": "maintain_status"}
```

Setting `dry_run` to `false` applies maintenance changes. Back up the database and review the configuration before doing so. Automatic conflict resolution is separately controlled by `MCP_MAINTAIN_AUTO_RESOLVE` and is off by default.

`rebuild_entities` is also available through `memory_quality`, with preview as the default. It rebuilds entity relationships, not quality scores. Prerequisites, graph-backend support and the preview/apply procedure are in [Token-Efficient Retrieval](20-Token-Efficient-Retrieval#rebuilding-the-entity-graph).

## Troubleshooting and evaluation

- **Provider is implicit when local scoring was requested:** check service logs, model/tokenizer files and dependencies. Local scoring failure can fall back without preventing the request from completing.
- **Gemini is unavailable:** verify `GEMINI_API_KEY` in the service environment and restart; setting a variable only in a client terminal does not reconfigure an already running server.
- **OpenAI-compatible scoring is unused:** select `openai-compatible` explicitly and set both base URL and model. `auto` does not select it.
- **An effective score stays fixed after evaluation:** check for a `user_rating`; inspect `computed_quality` separately.
- **Changing search boosting changes newly stored scores:** explicitly configure `MCP_QUALITY_IMPLICIT_BLEND_ENABLED` and `MCP_QUALITY_IMPLICIT_WEIGHT` instead of relying on inherited defaults.
- **A quality score is missing or 0.5:** distinguish a missing-value default, neutral human rating and actual evaluation; inspect provider and component metadata.
- **Search results are less useful after boosting:** lower the weight, compare with zero boost, and evaluate representative technical notes as well as prose. Query relevance and durable usefulness need different checks.

There is no universal precision improvement, latency or cloud-cost figure. Measure useful-result rate on a fixed query set, inspect false low/high scores, and record model/provider, backend, corpus, hardware, cold versus warm timings and sample size. Earlier v8-era measurements remain in this page's [revision history](https://github.com/doobidoo/mcp-memory-service/wiki/14-Memory-Quality-System-Guide/_history); they are not current performance guarantees.

Implementation references: [quality configuration](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/quality/config.py), [score composition](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/quality/scorer.py), [MCP schemas](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/tools/registry.py), [REST quality routes](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/web/api/quality.py), [REST search schema](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/web/api/search.py).
