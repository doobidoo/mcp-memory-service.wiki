# Development Roadmap

**Quick Links:** [Home](Home) | [Installation](01-Installation-Guide) | [Integration](03-Integration-Guide) | [Troubleshooting](07-TROUBLESHOOTING) | [Complete Features](10-Complete-Feature-List)

---

## Project Status

**Current Version**: v12.6.0 (released 2026-11-05)
**Architecture**: Dual-Service (MCP + HTTP Dashboard with OAuth 2.1)
**Validation**: See the [current CI runs](https://github.com/doobidoo/mcp-memory-service/actions); historical test totals below describe their release snapshots.
**Platform Reach**: 14+ AI tools (Claude Desktop, Claude Code, Cursor, Gemini, ChatGPT, OpenCode, LangGraph, CrewAI, Aider, Continue, Zed, Cody, Windsurf, Raycast, etc.)
**Community**: See [GitHub](https://github.com/doobidoo/mcp-memory-service) for current activity and project statistics.

> **Note**: For real-time development tracking, see [open issues](https://github.com/doobidoo/mcp-memory-service/issues), [milestones](https://github.com/doobidoo/mcp-memory-service/milestones) and [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions).

---

## Current release milestones

### v12.6.0 (2026-11-05)

- Entity-graph rebuilds with preview by default.
- OAuth client listing and deletion from the CLI.
- System-theme dashboard default, Russian language support and wider translation coverage.
- HTTP MCP annotation, ping and graph-schema fixes; loopback Host/Origin validation.

### v12.5.0 (2026-11-03)

- Python 3.11+ minimum; Python 3.10 retired.
- Delta-sync status in the dashboard and entity-tag include/exclude filters.
- Opt-in belief embedding backfill and deduplication, with dry-run as the default.

For all intervening v11.16-v12.4 changes and full release details, see the [changelog](https://github.com/doobidoo/mcp-memory-service/blob/main/CHANGELOG.md). Future work is tracked in [open issues](https://github.com/doobidoo/mcp-memory-service/issues) and [milestones](https://github.com/doobidoo/mcp-memory-service/milestones).

## Historical completed milestones

### Phase 3: Lean Install, Knowledge Graph & Security Hardening (v11.0-v11.15 - June-October 2026)

#### v11.15 - Store Scoping, Retention Correctness, Harvest Coverage (October 2026)
- [x] **`mcp-memory-server` Refuses Non-Loopback Binds** (#1443, v11.15.0) - The MCP-only entry point no longer serves the unauthenticated tool surface on a network address (GHSA-26rx-6fvr-qjqg). Reporter: NotAFlightRisk
- [x] **HTTP API Scoped by Store** (#1395, #1337, v11.15.0) - Memory, search, CRUD and analytics endpoints can be scoped by store (#1106); `POST /api/search/by-tag` accepts `limit` (#1324). Contributors: @Harbor404, @mrhard9090
- [x] **Milvus Implements the Full Storage and Graph Contract** (#1399, v11.15.0) - No more empty analytics or no-op graph operations on Milvus (#1201). Contributors: @ghulands, @Harbor404
- [x] **Cloudflare Recall Ceiling 50 → 100** (#1356, v11.15.0) - Cloudflare neighbour recall raised from 50 to 100 (#1300). Contributor: @rubenmarcus
- [x] **Retention and Decay Correctness** (#1302, #1349, #1391, #1368, v11.15.0) - Decay uses UTC as its default reference, a human rating no longer overwrites the machine quality score, `MCP_DECAY_ENABLED=false` takes effect, and type-based retention matches the real ontology. Contributors: @linhongyu510, @filhocf, @timkjr, @rubenmarcus
- [x] **Hybrid BM25 Matches Keywords** (#1327, v11.15.0) - The BM25 query is an OR of its words instead of one phrase, so hybrid search actually weighs keywords. Contributor: @timkjr
- [x] **Exact Search and Tag Matching Fixes** (#1316, #1332, v11.15.0) - Exact-mode search treats `%` and `_` literally, and tags containing spaces match exactly on sqlite-vec. Contributor: @breken-ai
- [x] **Versioned Updates Keep Metadata and Write `superseded_by`** (#1348, #1412, v11.15.0) - Old versions leave search via the real column (#1318) and new versions inherit custom metadata (#1408). Contributors: @filhocf, @rubenmarcus
- [x] **Contradictions Supersede, `MCP_CONSOLIDATION_AUTO_SUPERSEDE`** (#1317, #1320, v11.15.0) - Contradiction detection supersedes again, and the new flag keeps `contradicts` edges without hiding memories. Contributor: @timkjr
- [x] **Harvest Coverage and Kiro CLI v3** (#1366, #1378, #1379, #1423, v11.15.0) - Kiro CLI v3 sessions parse from SQLite, payload-wrapped and workspace-layout sessions are discovered, and a coverage report shows in results and logs. Contributor: @filhocf
- [x] **Log-Injection Sweep Continues** (#1306, #1314, #1341, #1360, #1369, #1374, #1394, #1397, #1398, #1406, #1415, #1416, #1426, #1429, #1430, #1431, #1433, #1434, #1436, #1437, #1439, #1440, #1441, #1442, v11.15.0) - 24 more modules and handlers cleared of unsanitised logger calls (#1146). Contributors: @massimiliano1991, @mrhard9090, @zsxh1990, @filhocf

#### v11.11-v11.14 - Back on GitHub, Retrieval Correctness, Agent Identity (September 2026)
- [x] **Three Critical Advisories Closed** (v11.11.0) - Local-only tools are filtered on every transport (GHSA-7crr-2r7w-cpfm), the SSE transport requires auth (GHSA-2hh8-qjxc-43x3), and open Dynamic Client Registration no longer hands out read-write tokens (GHSA-6mvm-q4j3-27qg). Reporter: alivirgo
- [x] **Development Moves Back to GitHub** (v11.11.0) - Origin, CI, issues, PRs and releases live on GitHub again; Codeberg stays readable as a frozen archive. Issue and PR numbers below 341 in older release notes are Codeberg numbers, see [the issue map](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/codeberg-issue-map.md)
- [x] **Filters Before KNN** (#1128, #1197, v11.12.0) - Soft-deleted, out-of-window, tag-excluded and superseded rows are filtered before the nearest-neighbour limit instead of after it, and `match_all=True` is a real AND. Contributor: @be-student
- [x] **LLM Backend for NLI** (#1215, v11.12.0) - `MCP_NLI_BACKEND=cascade` routes entailment and contradiction checks through an LLM chain. Contributor: @filhocf
- [x] **Scheduled Session Harvest** (#1241, v11.12.0) - Autonomous harvest runs on the consolidation scheduler, with backoff and pacing for the LLM classifier (#1234). Contributor: @filhocf
- [x] **ONNX Honors `MCP_EMBEDDING_MODEL`** (#1242, v11.12.0) - The ONNX backend no longer ignores the configured model. Contributor: @filhocf
- [x] **Harvest Provenance and `verify_session_coverage`** (#1243, #1252, v11.13.0) - Stored insights carry how they were produced, and a pre-deletion check confirms a transcript is covered before it is removed. Contributor: @filhocf
- [x] **Milvus, Cloudflare and Hybrid-Sync Retrieval Fixes** (v11.13.0, v11.14.0) - Soft-deleted rows no longer leak through Milvus `get_by_hash` (#1262), Cloudflare tag-filtered retrieval reports when it hits the Vectorize recall ceiling (#1236). Contributor: @massimiliano1991
- [x] **`agent_id` Author Identity** (#1100, v11.14.0) - A memory can record which agent wrote it, `memory_search` and `memory_list` filter on it, and `/mcp` accepts an `X-Agent-ID` header
- [x] **`/mcp/health` Stops Disclosing Storage Stats** (#1305, v11.14.0) - Anonymous callers no longer receive memory counts, database size or backend details (GHSA-7w86-2vmv-fqwm). Reporter: manus-pi
- [x] **Decay Uses Access Timestamps** (v11.14.0) - Consolidation decay reads `last_accessed` instead of the edit timestamp

#### v11.7-v11.10 - Security Releases and Consolidation Correctness (August 2026)
- [x] **TLS Verification Bypasses Gated** (v11.7.0) - claude-hooks, the opencode plugin and the HTTP bridge example no longer skip certificate checks unless `allowSelfSignedCerts` is set; a credential committed in the bundled hooks config is gone, with a CI gate against its return. Contributor: timkjr
- [x] **Knowledge Graph Actually Populated** (v11.8.0) - Entity extraction discarded every tag and two features were gated on a storage attribute nothing set, so `memory_explore` returned nothing; both fixed, and token-efficient retrieval is documented
- [x] **`client_credentials` Bypass Closed** (v11.8.2) - Clients that never registered for the grant are refused (GHSA-5p27-64mv-pr73)
- [x] **Transport and Logging Hardening** (v11.8.3) - MCP SDK moved past its transport advisories, `memory launch` honors the TLS settings, the API key stays out of the HTTP access log
- [x] **Hybrid Sync Stops Scanning D1 Every Cycle** (v11.8.4) - Cuts the D1 read volume that was exceeding the Cloudflare free tier
- [x] **transformers 5.x** (v11.9.0) - Closes two high-severity advisories with no fix in the 4.x line; the `ml` and `nli` extras are now installed and tested in CI
- [x] **Consolidation Horizons Mean What They Say** (v11.10.0) - Every time horizon honors its documented window, and the configured clustering algorithm is the one that runs (DBSCAN without scikit-learn now fails loudly instead of silently falling back)

#### v11.0-v11.6 - Lean Install, Entity Tools, Beliefs (June-August 2026)
- [x] **Lean Default Install** (v11.0.0) - torch and transformers become optional extras (`[ml]`, `[full]`); ONNX Runtime is the default embedding backend
- [x] **Legacy Tool Aliases Removed** (v11.0.0, breaking) - The 34 aliases deprecated in v10.x are gone; the surface is the 28 tools in the registry. See the [Migration Guide](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md)
- [x] **Two-Phase Entity Tools** (v11.1.0) - `memory_explore` builds a knowledge map, `memory_detail` hydrates chunks with graph context; opt-in composite scoring combines semantic relevance, graph proximity and entity centrality (v11.2.0). Contributor: @filhocf
- [x] **OAuth Hardening and sqlite-vec Rowid Fix** (v11.2.0) - `client_secret` hashed at rest, request body-size caps; hard deletes no longer leave orphaned embeddings for a reused rowid. Contributor: @mzu
- [x] **3D Knowledge-Graph Visualization** (v11.3.0) - WebGL galaxy view in the dashboard Analytics tab, with the 2D renderer kept as fallback
- [x] **Memory Merge and Pluggable NER** (v11.4.0) - `merge` action on `memory_consolidate`, domain-specific entity extractors via `MCP_ENTITY_EXTRACTOR_MODULES`, and the [mcpmemory.services](https://mcpmemory.services) landing page. Contributor: @filhocf
- [x] **Temporal Decay and Working Belief Derivation** (v11.5.0) - Opt-in recency weighting via `MEMORY_DECAY_WINDOW_DAYS`; `derive_beliefs` groups semantically and actually promotes beliefs; the bootstrap profile carries them. Contributor: @filhocf
- [x] **Embedding Safety Guards** (v11.5.1-v11.5.2) - Migrations keep the real vector dimension, the hash-embedding fallback is refused on non-empty databases, dimension mismatches fail loudly. Contributors: @nxxxsooo, @jonatanbellido
- [x] **Locale-Aware NER and NLI** (v11.6.0) - Entity extraction and contradiction detection driven by per-locale YAML pattern files
- [x] **Re-Embedding Keeps the Graph** (v11.6.0) - The embedding migration script no longer drops graph edges and derived beliefs. Reporter: @tecnobrat

### Phase 0: Ontology Foundation (v9.0.0 - January 2026)
- ✅ Formal memory type taxonomy (5 base types, 21 subtypes)
- ✅ Typed relationship system for knowledge graphs (6 relationship types)
- ✅ 97.5x performance improvement in ontology validation
- ✅ Asymmetric relationship storage corrections
- ✅ Migration tooling for legacy types

### Phase 2: Storage Backend Expansion & Quality (v10.5-v10.74 - February-June 2026)

#### v10.65-v10.74 - Reasoning Layer, Security Fixes, Move to Codeberg (May-June 2026)
- [x] **Write Scope Enforced on `tools/call`** (#1004, v10.65.3) - Read-only OAuth clients can no longer call mutating MCP tools (GHSA-2r68-g678-7qr3)
- [x] **Reasoning Phases** (v10.66.0) - Transitive closure and abductive inference, entity grouping, insight cards; time filters enforced at the SQL level
- [x] **NLI Contradiction Detection** (#1027, v10.67.0) - Natural-language inference replaces embedding similarity for detecting contradictions. Contributor: @filhocf
- [x] **Full Tool Surface over HTTP** (#1017, v10.67.0) - `/mcp` exposes the same v10 tools as stdio. Contributor: @laanwj
- [x] **Document Routes Require Auth** (v10.67.1) - All `/api/documents/*` endpoints enforce authentication (GHSA-84hp-mqvj-3p8h, CVSS 9.8)
- [x] **Log Injection Guard** (v10.68.0-v10.69.0) - 32 CodeQL log and path injection alerts resolved, `_sanitize_log_value()` everywhere, and a pre-PR check that catches unsanitized f-string logger calls
- [x] **Temporal Edges, Fact Mutability, Multi-Strategy Retrieval** (#1041, #1042, #1043, v10.68.0) - Point-in-time graph queries, stable/volatile/ephemeral facts, concurrent semantic and tag strategies fused with RRF. Contributor: @filhocf
- [x] **Ranked Search Mode** (v10.70.0) - `mode="ranked"` combines semantic similarity, time decay, access frequency and quality with configurable weights
- [x] **Development Moves to Codeberg** (v10.71.0) - First release published from Codeberg, with Forgejo CI and release tooling; harvest-quality pipeline and the observation store land in the same release. Contributor: @filhocf
- [x] **Belief Store and Schema Versioning** (v10.72.0) - Observation-to-belief derivation with confidence scoring, and a checksum-verified migration registry behind `memory schema`
- [x] **Quarantine, Consolidation Engine v2, Bootstrap Profile** (v10.73.0) - Memories that contradict active beliefs are quarantined; `memory_distill`, `get_onboarding_guide`, `commit_session_legacy` and `get_bootstrap_profile` arrive; `config.py` split into domain modules
- [x] **Declarative Tool Registry and Storage Mixins** (v10.74.0) - Tool dispatch moves to `TOOL_REGISTRY` plus `ROUTING_TABLE`, and the 5,800-line `sqlite_vec.py` is split into eight mixins

#### v10.48-v10.64 - Lifecycle CLI, Plugins, Contradiction Chains (May 2026)
- [x] **Superseded Chains** (v10.48.0) - High-confidence contradictions mark the older memory `superseded_by`, and `include_superseded` shows the full chain on every backend
- [x] **CLI Lifecycle Commands** (v10.49.0) - `memory launch|stop|restart|info|health|logs` manage the HTTP server in the background; heavy ML imports load lazily
- [x] **Plugin Hooks** (#856, #864, v10.50.0-v10.51.0) - Hook scaffolding and fire points in the `MemoryService` lifecycle, with an audit-log example plugin. Contributor: @filhocf
- [x] **Versioned Updates and Graph Inference** (#865, v10.51.3) - `memory_update` can keep version history; `memory_graph` suggests transitive relationships. Contributor: @filhocf
- [x] **Cascading Search Fallback** (#883, v10.52.0) - Sparse semantic results fall back to BM25 and tag intersection. Contributor: @filhocf
- [x] **Entity Extraction and Insight Cards** (#868, #869, v10.55.0) - Memories are linked to extracted entities, and patterns, trends and gaps surface as insight cards. Contributor: @filhocf
- [x] **`tag_match` and Session Chunking** (v10.54.0-v10.57.0) - AND/OR tag matching on `memory_search` and `memory_list`; long sessions are chunked automatically. Contributor: @filhocf
- [x] **Locale Pattern Plugins for Harvest** (#935, v10.58.0) - Multilingual extraction driven by per-locale YAML pattern files. Contributor: @filhocf
- [x] **OAuth Client Compatibility** (v10.59.x) - File-based PEM keys, `cursor` and `vscode` redirect schemes, RFC-conformant state handling
- [x] **Temporal Contradiction Detection** (#949, v10.60.0) - Contradictions detected through an embedding-similarity band. Contributor: @filhocf
- [x] **Milvus Feature Parity** (#966, #970, #978, v10.61.0-v10.63.0) - Native update, search, quality-boosted retrieval and recall on Milvus. Contributor: @henry201605
- [x] **Incremental Consolidation Horizon** (#985, v10.64.0) - `time_horizon="incremental"` processes only memories created since the last run. Contributor: @filhocf

#### v10.41-v10.47 - Quality, Sync, and Maintenance (April-May 2026)
- ✅ **memory_quality(action='maintain') Orchestrator** (#802) - Unified maintenance entry point covering rescore, dedup, scrub, optimize. Contributor: @filhocf
- ✅ **Docker DeBERTa Quantization** (#803) - INT8 quantization shrinks Docker image; sub-second cold starts
- ✅ **stale_days Filter for memory_list** (#796) - Cross-backend stale detection (sqlite_vec, hybrid, cloudflare, milvus). Contributor: @filhocf
- ✅ **Reciprocal Rank Fusion (RRF)** (#773) - Hybrid search fusion method for combining vector + keyword scoring. Contributor: @filhocf
- ✅ **Mistake Notes Tools** (#786) - `mistake_note_add` and `mistake_note_search` for capturing learnings. Contributor: @filhocf
- ✅ **Hybrid Sync Reporting Fixes** (#751, #753, #754) - Accurate sync state + force_sync deduplication
- ✅ **OpenAI-Compatible Quality Backend** - Support for any OpenAI-compatible LLM as quality scorer
- ✅ **Soft-Delete UPDATE Guards** (#783, #795) - Prevents resurrection of deleted memories. Contributor: @filhocf

#### v10.20-v10.40 - Milvus Backend & Plugin Distribution (March-April 2026)
- ✅ **Milvus Storage Backend** (#721) - Full vector backend supporting Milvus Lite, self-hosted, and Zilliz Cloud. Contributor: @zc277584121 (Cheney Zhang)
- ✅ **Milvus Graph Storage + BM25** (#762) - Knowledge graph storage on Milvus + native BM25 full-text search. Contributor: @henry201605
- ✅ **Milvus BM25 anns_field Fix** (#775) - Correct field selection for BM25-enabled collections. Contributor: @henry201605
- ✅ **Claude Code Plugin Distribution** (v10.39.x) - Native plugin install path; legacy installer coexists during 4-week beta
- ✅ **OAuth 2.1 Refresh Rotation** - Sliding refresh tokens with rotation enforcement
- ✅ **LoCoMo + DevBench Benchmark Suite** (#646) - DevBench 91% Recall@5, LoCoMo 50% — benchmark methodology validated against published baselines

#### v10.5-v10.19 - Foundation & Stability (February-March 2026)
- ✅ **Triple Safety Test System** (PR #438) - Forced isolation, pre-test verification, triple-check cleanup. Resolves Feb 8 production incident.
- ✅ **Memory Field Access Pattern Codification** - Documented anti-pattern; standard fields are top-level dataclass attrs, never `metadata.get()` (PRs #466, #467, #469)
- ✅ **Test Suite Growth** - From 968 to ~1,780 tests over the quarter

### Major Feature Releases (v10.0-v10.4 - January 2026)

#### v10.4.0 - Memory Quality & Intelligence
- ✅ **Semantic Deduplication** (#390, #391) - Prevents duplicate storage of similar content within 24h window
  - Configurable similarity threshold (default: 0.85)
  - Cross-hook duplicate detection
  - <100ms overhead per operation
- ✅ **Memory Budget Optimization** (#390) - Increased capacity from 8→14 slots
  - Reserved tag slots (minimum 3) for curated memories
  - Smart allocation across retrieval phases
- ✅ **Enhanced Content Truncation** (#392) - 9-10 delimiter types for natural sentence boundaries
- ✅ **Tag Case-Normalization** (#391) - Lowercase storage with case-insensitive deduplication

#### v10.3.0 - Performance Optimization
- ✅ **SQL-Level Filtering** (#374) - 115x speedup for large datasets
  - Tag filtering: 116ms → 1ms (1000 memories)
  - Time range filtering: 36ms → 0.49ms (1000 memories)
  - 98% memory reduction: 147MB → 2.5MB (10,000 memories)
  - Contributor: @isiahw1

#### v10.2.0 - External Embedding Support
- ✅ **External Embedding APIs** (#386) - vLLM, Ollama, TEI, OpenAI compatibility
  - OpenAI-compatible `/v1/embeddings` endpoint support
  - Automatic dimension detection
  - Graceful fallback to local ONNX models
  - SQLite-only support (not hybrid/cloudflare)
  - Contributor: @isiahw1

#### v10.0.0 - API Consolidation
- ✅ **MCP Tool Consolidation** (#372) - Unified from 34→18 tools (initial milestone: 12; expanded to 18 with quality, graph, conflict resolution, mistake notes, and harvest tools)
  - Enhanced capabilities with backward compatibility
  - Deprecation warnings until v11.0
  - Migration guide provided

### Platform Expansion (2025-2026)
- ✅ **ChatGPT MCP Support** - Developer Mode integration documented
- ✅ **Remotion Video Showcase** (#398) - Professional 2-minute technical demo
- ✅ **13+ AI Tool Compatibility** - Universal MCP client support
- ✅ **OAuth 2.1 Team Collaboration** - Multi-worker support with persistent storage

### Core Infrastructure (v8.0-v9.0)
- ✅ Claude Code Compatibility via Code Execution API (v8.19.0+)
- ✅ Dual-service architecture (MCP + HTTP Dashboard)
- ✅ 26 documentation subdirectories
- ✅ Memory import/export (PDF/DOCX/CSV/JSON)
- ✅ Batch operations and advanced search
- ✅ Python CLI tool
- ✅ Connection pooling

---

## 🎯 Current Focus (Q4 2026 - In Progress)

### Recently Closed (Q3 2026)
- [x] **`agent_id` Author Identity** (#1100) - Phases 1 and 2 shipped in v11.14.0; cross-agent conflict resolution continues in [Discussion #1285](https://github.com/doobidoo/mcp-memory-service/discussions/1285)
- [x] **Versioned Updates Link Their History** (#1318) - `memory_update` writes `superseded_by`, `parent_id` and `version`, so the old version leaves default search
- [x] **Consolidation Calls Only Existing Storage Methods** (#1319) - Three broken calls repaired, with an AST guard across all backends
- [x] **Off-Lock Rollbacks** (#1328) - Error handlers roll back through the connection lock instead of wiping a concurrent writer's transaction
- [x] **`limit` on `/api/search/by-tag`** (#1324)
- [x] **Advisory Hardening No Longer Blocked by the Quality Gate** (#1311)
- [x] **Computed Quality Separated from User Rating** (#1349) - Merged on main, ships with the next release. Design discussion: [#1312](https://github.com/doobidoo/mcp-memory-service/discussions/1312)
- [x] **Harvest Coverage Instrument** (#1350) - Counts seen, extracted and dropped blocks per kind; the Phase 0 baseline for [Discussion #1287](https://github.com/doobidoo/mcp-memory-service/discussions/1287)

### Open Bugs
- [ ] **Memories Written Without an Embedding** (#1225, high priority) - They drop out of semantic search while counts still look right
- [ ] **Deleting a Supersession Winner Hides Its Losers** (#1352) - No way to restore them today
- [ ] **Decay Configuration Has No Effect** (#1354, #1355) - `MCP_DECAY_ENABLED` is ignored, and the `retention_periods` keys do not match real `memory_type` values
- [ ] **Yearless Dates and Quarters Select Future Windows** (#1347) - Assigned: @breken-ai
- [ ] **HTTP API and Dashboard Ignore Store Partitions** (#1106)

### Active RFCs and Discussions
- [ ] **Delta Event-Log Sync** (#1345) - Multi-writer memory mesh with per-agent authorship. The multi-writer counterpart to the v12.0 sync hub below. Author: @filhocf
- [ ] **Harvest Design Extraction** (#1346) - Capturing the long-form reasoning and tool results the pipeline drops today. Author: @filhocf
- [ ] **Beacon-Style Memory Loop** ([Discussion #1287](https://github.com/doobidoo/mcp-memory-service/discussions/1287)) - External evaluator hook, review gate, Agent Skill
- [ ] **Background Enrichment Trilogy** ([Discussion #1286](https://github.com/doobidoo/mcp-memory-service/discussions/1286)) - Fact extraction, gap detection, feedback loop
- [ ] **Cross-Agent Conflict Resolution** ([Discussion #1285](https://github.com/doobidoo/mcp-memory-service/discussions/1285)) - Builds on the `agent_id` work from #1100

### Code Quality Goals
- Target: <3% code duplication
- Health Score: >70 maintained
- Complexity: All modules A-B grade (≤8 complexity)

---

## 🚀 Q4 2026 Roadmap

### Milestone: v12.0 - Self-Hosted Sync Hub (#1304)

The `hybrid` backend keeps a 5 ms local SQLite-vec cache and syncs to a secondary in the background, but that secondary can only be Cloudflare. Anyone who wants to drop Cloudflare today chooses between local-only (no sync) and a thin client (no local cache, no offline). v12.0 makes a self-hosted mcp-memory-service instance a valid sync hub for several clients. Owner: @filhocf, who runs this topology in production with a hand-rolled side-car.

1. **Bulk hash-list endpoint on the hub** - `list_content_hashes()` lands first and on its own. Drift detection depends on it, and it is useful to hand-rolled sync setups before anything else exists
2. **`MCP_HYBRID_SECONDARY_BACKEND=cloudflare|http`** - Plus `MCP_HYBRID_SECONDARY_URL` and an API key. The default stays `cloudflare`, so existing setups do not change
3. **`storage/remote_http.py`** - A `MemoryStorage` implementation that talks to another instance's REST API
4. **Backend-neutral sync service** - `BackgroundSyncService` is typed against `MemoryStorage`, and the Cloudflare-only steps (Vectorize capacity, metadata normalization, the 10 KB metadata limit) run behind a capability check instead of unconditionally
5. **Embedding-model check at startup** - A client refuses to start when its embedding model differs from the hub's, and names both values. A mismatch would otherwise degrade recall silently across every node

Out of scope: a hub is terminal. Two-hop sync (hub onward to Cloudflare) waits until someone needs it. Related: #1113 (hybrid refuses external embedding APIs) and #1345 (delta event-log sync; whichever of the two lands second adapts to the other).

### Priority 1: Storage Correctness
1. Close #1225 at the write path and surface the missing-embedding count in the health report
2. Supersession and decay fixes (#1352, #1354, #1355)
3. Cloudflare recall ceiling from 50 to 100 neighbours (#1300, PR #1356 open)

### Priority 2: Security and Logging
1. Replace the SSE `api_key` query parameter with a short-lived ticket or cookie (#1117)
2. Finish the log-injection sweep: the remaining unsanitized f-string logger calls (#1146)
3. PyPI Trusted Publishing to replace the classic upload token

### Priority 3: Backends and Stores
1. Store partitions in the HTTP API and dashboard (#1106)
2. Milvus storage and graph parity, plus a CI job that actually tests Milvus (#1201, #1112)
3. External embedding APIs on `hybrid` and `cloudflare` (#1113)

### Priority 4: Harvest and Memory Intelligence
1. Harvest design extraction (#1346), measured against the coverage instrument from #1350
2. Background enrichment and the beacon loop, once the discussions settle on a shape
3. LLM summarization of memories (#1103), LLM fallback for low-confidence auto-capture (#1098)

### Priority 5: Operations and Developer Experience
1. Optional ML coverage lane in CI (#1093)
2. Prometheus metrics endpoint (#1097), per-agent rate limiting (#1096), layered embedding cache (#1099)
3. Beginner-friendly issues for first-time contributors (#1181)

### Priority 6: Visualization
1. Concentric ring layout with animated re-center for the graph dashboard (#1114, from [Discussion #652](https://github.com/doobidoo/mcp-memory-service/discussions/652))

---

## 🌟 Medium Term Vision (Q3-Q4 2026)

### Enhanced MCP Protocol Support
- [ ] **WebSocket Transport**: Alternative to SSE for better client compatibility
- [ ] **HTTP Long-Polling**: Fallback transport option
- [ ] **Binary Protocol**: Optimize for large memory transfers
- [ ] **Compression**: Reduce bandwidth for remote clients

### Client Libraries & SDKs
- [x] **Python MCP Client**: ✅ **COMPLETED** - Code Execution API
- [ ] **JavaScript/TypeScript SDK**: Browser and Node.js compatible
- [ ] **Go Client**: For systems integration
- [x] **CLI Tool**: ✅ **COMPLETED** - Standalone command-line interface

### Performance & Scalability
- [x] **Connection Pooling**: ✅ **COMPLETED** - HTTP client connection reuse
- [ ] **Caching Layer**: Redis integration for frequently accessed memories
- [ ] **Database Sharding**: Support for large-scale deployments
- [ ] **Load Balancing**: Multiple server instances

### Advanced Capabilities
- [ ] **gRPC Support**: High-performance binary protocol
- [x] **GraphQL API**: ✅ **PARTIALLY COMPLETED** - GraphQL helpers for automation
- [ ] **Message Queue Integration**: Kafka/RabbitMQ for async operations
- [ ] **Event Sourcing**: Complete audit trail of memory operations
- [ ] **Multi-vector Backend Support**: Advanced vector search strategies

---

## 🚀 Long Term Aspirations (2027+)

### Intelligence & Automation
- [x] **Automatic Tagging**: ✅ **COMPLETED** - 85%+ accuracy achieved (v8.9.0)
- [x] **Smart Recommendations**: ✅ **COMPLETED** - Consolidation recommendations API
- [x] **Content Analysis**: ✅ **COMPLETED** - Memory consolidation with clustering
- [ ] **Predictive Caching**: Anticipate memory access patterns

### Distributed Systems
- [ ] **Federated Memory**: Distributed memory across devices
- [ ] **Privacy-Preserving Sync**: End-to-end encrypted memory
- [ ] **Edge Computing**: Local-first memory with sync
- [ ] **Peer-to-Peer Sharing**: Team memory collaboration

### Enterprise Features
- [ ] **Advanced RBAC**: Fine-grained permissions
- [ ] **Compliance & Audit**: Complete audit logging
- [ ] **Multi-Region Deployment**: Geographic distribution
- [ ] **SLA Guarantees**: 99.9%+ uptime commitments

---

## 📊 Success Metrics

### Technical Performance
- ✅ <5ms read latency (achieved)
- ✅ 115x speedup for bulk operations (achieved)
- Target: 1000+ concurrent connections
- Target: 99.9% uptime SLA
- Target: <100ms response time (p95)

### Quality & Reliability
- ✅ 3,543 tests collected (up from 968 in Feb 2026)
- Target: 95%+ test coverage
- Target: <3% code duplication
- ✅ Health score >70 (maintained)

### Adoption & Community
- ✅ 1,967 GitHub stars (September 2026)
- ✅ 330 forks
- ✅ 14+ supported AI platforms (achieved)
- ✅ Listed on modelcontextprotocol.io (achieved)
- ✅ 243 PRs merged in Q1-Q2 2026
- ✅ 120 issues closed in Q1-Q2 2026
- Target: 50+ active contributors
- Target: 10+ enterprise pilot partnerships

---

## 🤝 Community & Contributions

### Current Status
- ✅ Contributor guidelines established
- ✅ Active Anthropic collaboration for MCP protocol compliance
- ✅ Official MCP server listing
- ✅ Enterprise pilot partnerships welcome
- ✅ 120 issues closed and 243 PRs merged Feb-May 2026
- ✅ Top community contributors (since Feb 2026): @filhocf, @lukyrys, @henry201605, @lawrence3699, @irizzant, @chriscoey, @shuaige121, @zc277584121

### Maintainer Operations Infrastructure (since 2026-05-01)
- ✅ **CODEOWNERS Governance** - Auto-tag (FYI only, non-blocking) for proven contributors; current owners are @filhocf (quality, reasoning, graph handlers) and @zc277584121 (Milvus). See [`.github/CODEOWNERS`](https://github.com/doobidoo/mcp-memory-service/blob/main/.github/CODEOWNERS) and [Contributor Promotion](23-Contributor-Promotion).
- [x] **Daily Triage Digest** - A scheduled workflow posts the maintainer digest to the pinned issue [#1359](https://github.com/doobidoo/mcp-memory-service/issues/1359) every day at 04:00 UTC. It replaced the Codeberg digest in #1358 on 2026-09-28.
- ✅ **Quarterly CODEOWNERS Review** - Applies the 90-day activity rule from [Contributor Promotion](23-Contributor-Promotion). The scheduled routine that used to post candidates no longer exists, so the review runs by hand; the last one removed @henry201605 after 115 days without activity (#1329, 2026-09-26).
- ✅ **Public Announcement** - [Discussion #806](https://github.com/doobidoo/mcp-memory-service/discussions/806) documents the trust model.

### Contribution Opportunities
- Bug fixes and stability improvements
- Platform integration testing
- Documentation improvements
- Performance optimization
- Feature development from roadmap
- **Path to ownership**: ≥3 merged PRs in a focused area earns CODEOWNERS auto-tag — see [Contributor Promotion](23-Contributor-Promotion) for criteria.

---

## 📅 Review Schedule

- **Last Updated**: September 28, 2026
- **Next Quarterly Review**: December 1, 2026 (Q4 2026)
- **Version at Review**: v11.14.0
- **Tests at Review**: 3,543 collected

---

## 📖 Related Documentation

- [CHANGELOG.md](https://github.com/doobidoo/mcp-memory-service/blob/main/CHANGELOG.md) - Detailed version history
- [CLAUDE.md](https://github.com/doobidoo/mcp-memory-service/blob/main/CLAUDE.md) - Development guide
- [Migration Guide](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/MIGRATION.md) - v10.0 API changes
- [Wiki Home](https://github.com/doobidoo/mcp-memory-service/wiki) - Comprehensive documentation

---

**Note**: This roadmap is a living document. Priorities may shift based on community feedback, emerging requirements, and technical discoveries. Community input is actively encouraged via GitHub Issues and Discussions.

---

> **Wiki Navigation**: [← Previous: Using Agents in Other Repos](12-Using-Agents-in-Other-Repositories) | [Home](Home) | [Installation Guide →](01-Installation-Guide)
