# Frequently Asked Questions

Reviewed 2026-11-06 against v12.6.0 and current GitHub main. Python 3.11+ is required.

## What does the service provide?

Persistent semantic memory through MCP, REST, a CLI and a dashboard. It can store and retrieve memories, track graph relationships and run configurable consolidation. A stored memory or inferred relationship is not automatically a verified fact.

## Which backends are supported?

| Backend | Role |
|---|---|
| SQLite-vec | Default local store; no cloud-storage credentials needed. |
| Hybrid | Local SQLite-vec reads with background sync to Cloudflare or a self-hosted HTTP secondary. |
| Milvus | Vector-database deployment for applications that need that infrastructure. |
| Cloudflare | Remote storage using Cloudflare services. |

Choose from the [Storage Backends guide](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/guides/STORAGE_BACKENDS.md). A backend choice alone does not configure its credentials, server or model compatibility.

## What do I need to install?

Python 3.11+ and the service package. ML dependencies depend on the selected features: local ONNX inference and source-model export have different requirements. A GPU is not required. Size RAM and disk for the corpus, models, indexes and expected concurrency rather than relying on a universal minimum.

See [Installation](01-Installation-Guide), [Quality System](14-Memory-Quality-System-Guide) and [ONNX Evaluation](15-ONNX-Quality-Evaluation).

## How does semantic search differ from quality scoring?

Semantic search compares embeddings for the query and stored memories. Quality weighting uses stored quality values; optional query-aware reranking evaluates candidate query/memory pairs. Human ratings are recorded separately from machine scores. These mechanisms are configurable and do not establish factual correctness.

## Can I use clients other than Claude?

Yes. MCP clients use stdio or a supported authenticated `/mcp` endpoint. REST clients use `/api/...`. OpenCode and Codex hooks have their own installation steps; they do not appear automatically merely because the Python package is installed. See [Integration](03-Integration-Guide).

## How do I start the dashboard?

For local development:

```bash
MCP_ALLOW_ANONYMOUS_ACCESS=true memory server --http
```

Open `http://127.0.0.1:8000`; the REST reference is at `/api/docs`. The anonymous example is for local use. Shared deployments need authentication and trusted HTTPS, configured through the [production](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/deployment/production-guide.md) or [remote setup](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/remote-mcp-setup.md) guide.

## Does my data leave the machine?

It depends on your configuration. Local storage and inference can keep memory content on-host. Cloud storage, remote embedding endpoints, remote quality providers, synchronization and optional LLM features can send data elsewhere. Check each feature's endpoint and fallback settings. Local model provisioning may still download artifacts before offline use.

## How fast is it, and how much memory does it use?

Both depend on the corpus, filters, backend, models, cold/warm state and concurrency. Measure end-to-end latency and useful results on your workload. See [Performance Optimization](05-Performance-Optimization); historical millisecond figures are not universal guarantees.

## How do I export or import memories?

Use current repository scripts, from a checkout with its environment installed:

```bash
python scripts/sync/export_memories.py --help
python scripts/sync/import_memories.py --help
```

Inspect the supported options before choosing paths or writing data. These scripts operate on local SQLite-vec data; do not assume they export every graph, belief, OAuth or deployment setting. Keep a database/deployment backup appropriate to the backend and verify the result. See [Migration](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/guides/migration.md).

## Why is context missing or search empty?

Check service reachability, client installation, credentials, store selection, filters and whether matching memories exist. MCP uses `limit`, whereas REST search uses `n_results`. Inspect logs for embedding/model errors. See [Troubleshooting](07-TROUBLESHOOTING).

## Does a low rating delete a memory?

No. A human rating changes the effective quality score. Consolidation reads the separate machine-origin score for quality-based retention, with a compatibility fallback for older memories. Deletion depends on the actual maintenance/consolidation operation and its configuration, not one down-vote. See [Quality System](14-Memory-Quality-System-Guide).

## How do I install and test hooks?

Choose the [Claude Code plugin](https://github.com/doobidoo/mcp-memory-service/blob/main/claude-hooks/PLUGIN.md) or the [legacy hooks installer](https://github.com/doobidoo/mcp-memory-service/blob/main/claude-hooks/README.md). Follow that installation's checks. The old `claude-hooks/test-hooks.js` path is not a current test command. See [Quality Hooks Integration](17-Quality-Hooks-Integration).

## Where should I report a problem?

Search [GitHub Issues](https://github.com/doobidoo/mcp-memory-service/issues) and include a reproducible example, service/client versions, backend and sanitized logs. Use [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions) for design questions. Earlier FAQ answers are in the [page history](https://github.com/doobidoo/mcp-memory-service/wiki/08-FAQ/_history).
