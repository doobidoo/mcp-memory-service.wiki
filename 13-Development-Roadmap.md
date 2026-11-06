# Development Roadmap

**Last reviewed:** 2026-11-06 · **Latest release:** [v12.6.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.6.0) (2026-11-05)

This page summarizes current work, the next priorities and proposals still under discussion. It is not a release schedule. Priorities can change as fixes, reviews and design decisions land; a closed issue alone does not establish that a feature has shipped.

[Home](Home) · [Setup](01-Installation-Guide) · [Open issues](https://github.com/doobidoo/mcp-memory-service/issues) · [Open pull requests](https://github.com/doobidoo/mcp-memory-service/pulls) · [Releases](https://github.com/doobidoo/mcp-memory-service/releases)

## In progress

These changes have open, non-draft pull requests as of the review date. They are not part of a release until merged and published.

| Work | Intended result | Status and next step |
|---|---|---|
| Consistent deletion of untagged memories | Dashboard bulk deletion uses the storage layer so graph cleanup, citation retraction and sync events follow the normal delete path. | [Issue #1870](https://github.com/doobidoo/mcp-memory-service/issues/1870), [PR #1871](https://github.com/doobidoo/mcp-memory-service/pull/1871) open; review and validate the cleanup behavior. |
| Dashboard credential connection test | The Credentials tab's Test Connection button sends its request with the expected method and data. | [Issue #1839](https://github.com/doobidoo/mcp-memory-service/issues/1839), [PR #1841](https://github.com/doobidoo/mcp-memory-service/pull/1841) open; review the request and result handling. |

## Next priorities

These are open work areas, not promised release contents. An assignment records responsibility; it does not by itself mean implementation is under way. The linked issues carry the current scope, dependencies and acceptance criteria.

| Priority | Outcome | Tracking and next step |
|---|---|---|
| Store isolation | Store-restricted credentials can use supported hash, search, graph and resource operations without reading another partition. Existing fail-closed guards remain until their replacements enforce the same boundary. | [#1683](https://github.com/doobidoo/mcp-memory-service/issues/1683): finish scoped search fallbacks [#1876](https://github.com/doobidoo/mcp-memory-service/issues/1876) and backend hash lookups [#1878](https://github.com/doobidoo/mcp-memory-service/issues/1878), [#1879](https://github.com/doobidoo/mcp-memory-service/issues/1879); then complete graph/resource partitioning [#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880) after its prerequisites. |
| Relationship correctness | Entity linking preserves contradiction edges, and inferred relationship labels have evidence beyond a pair of memory types. | Fix edge replacement [#1874](https://github.com/doobidoo/mcp-memory-service/issues/1874). Review threshold correctness [#1457](https://github.com/doobidoo/mcp-memory-service/issues/1457) and the proposed typed-edge default [#1883](https://github.com/doobidoo/mcp-memory-service/issues/1883). Judgment and NLI work continue separately in [#1460](https://github.com/doobidoo/mcp-memory-service/issues/1460) and [#1848](https://github.com/doobidoo/mcp-memory-service/issues/1848). |
| Sync and concurrent-write correctness | Metadata survives concurrent access tracking; revived memories and downstream sync copies reflect the intended state. | Address metadata overwrite [#1464](https://github.com/doobidoo/mcp-memory-service/issues/1464), stale metadata after revival [#1565](https://github.com/doobidoo/mcp-memory-service/issues/1565), and forwarding applied delta-sync events to a hybrid hub's secondary [#1506](https://github.com/doobidoo/mcp-memory-service/issues/1506). |
| Dashboard usability | Remaining translations, provider configuration and graph navigation work consistently. | Finish the localization tracker [#1806](https://github.com/doobidoo/mcp-memory-service/issues/1806), OpenAI-compatible quality-provider settings [#1668](https://github.com/doobidoo/mcp-memory-service/issues/1668), and graph focus/filter/navigation improvements [#1855](https://github.com/doobidoo/mcp-memory-service/issues/1855). |
| Maintenance and integration | Reduce unnecessary CI runs, continue logging hardening, and resolve embedding-backend limitations. | Follow the scoped work in [#1514](https://github.com/doobidoo/mcp-memory-service/issues/1514), [#1146](https://github.com/doobidoo/mcp-memory-service/issues/1146) and [#1113](https://github.com/doobidoo/mcp-memory-service/issues/1113). |

## Under discussion

These proposals need design decisions or narrower implementation scopes. Listing them here does not commit the project to a release or deadline.

| Proposal | Decision or next increment | Discussion |
|---|---|---|
| Pluggable harvest ingestion and design extraction | Keep the per-agent ingestion refactor separate from extractor changes; measure coverage and preserve compatibility before expanding extraction. | [Tracking #1481](https://github.com/doobidoo/mcp-memory-service/issues/1481), [design-extraction RFC #1346](https://github.com/doobidoo/mcp-memory-service/issues/1346), [Discussion #1393](https://github.com/doobidoo/mcp-memory-service/discussions/1393). |
| Evidence-backed remedy relationships | Define what context and source evidence support a candidate remedy relationship before treating it as established knowledge. | [RFC #1580](https://github.com/doobidoo/mcp-memory-service/issues/1580). |
| Evaluation and background enrichment | Agree on the evaluator, review gate and operator controls; distinguish enrichment of captured memories from extraction of missing session content. | [Beacon loop #1287](https://github.com/doobidoo/mcp-memory-service/discussions/1287), [enrichment trilogy #1286](https://github.com/doobidoo/mcp-memory-service/discussions/1286). |
| Cross-agent conflict resolution | Build on existing agent identity while defining how conflicting evidence from different agents is reviewed and resolved. | [Discussion #1285](https://github.com/doobidoo/mcp-memory-service/discussions/1285). |
| Entity-map export | Define and review a Markdown-vault export with one page per entity, links between entities and source hashes. | [#1856](https://github.com/doobidoo/mcp-memory-service/issues/1856). |
| Linked-data interoperability | Evaluate the optional YAML-LD/RDF/SHACL layer and its compatibility cost before committing to an implementation. | [#1094](https://github.com/doobidoo/mcp-memory-service/issues/1094). |

## Recently shipped

These milestones are supported by published release notes. This is a short orientation list; the [changelog](https://github.com/doobidoo/mcp-memory-service/blob/main/CHANGELOG.md) contains the full history and contributor credits.

| Release | Milestone |
|---|---|
| [v12.6.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.6.0) | Preview/apply rebuilds of existing entity graphs; OAuth client listing and deletion; system-theme dashboard default and wider translation coverage; HTTP MCP protocol and local transport hardening. |
| [v12.5.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.5.0) | Python 3.11+ minimum, dashboard delta-sync status, entity-tag include/exclude filters, and opt-in belief embedding backfill and deduplication with dry-run as the default. |
| [v12.0.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.0.0) | Self-hosted HTTP sync secondary, separately configured delta event-log sync, concentric-ring graph navigation, and explicit operator permission for search summaries. |
| [v11.15.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v11.15.0) | HTTP store scoping, Milvus storage/graph parity, Cloudflare recall improvements, and retention/decay fixes. Subsequent store-isolation work is tracked above. |

Earlier milestone summaries remain available in this page's [revision history](https://github.com/doobidoo/mcp-memory-service/wiki/13-Development-Roadmap/_history).

## How progress is assessed

- Each implementation increment should have an explicit acceptance condition, a focused regression check where appropriate, and a link to its issue or pull request.
- Store isolation, sync convergence and preservation of existing data take precedence over adding more interfaces or deployment topologies.
- Performance claims need a dated benchmark with the dataset, backend, hardware and measured percentile. Test coverage and code-quality targets need a reproducible command and baseline.
- This roadmap makes no universal uptime SLA for self-hosted deployments. Operational targets depend on the deployment and its measured behavior.

## Contributing and review

Use [CONTRIBUTING.md](https://github.com/doobidoo/mcp-memory-service/blob/main/CONTRIBUTING.md) before taking an issue. Check existing claims and pull requests; follow the issue's claim and assignment process before implementation. Documentation of a work item here does not assign it.

Review this page after releases and when a tracked item's status changes. Move shipped work out of the active lists only after checking the relevant release notes; update the review date when the remaining scope has been checked. The issue and PR links are the source of truth between reviews.

- [Open issues](https://github.com/doobidoo/mcp-memory-service/issues)
- [Pull requests](https://github.com/doobidoo/mcp-memory-service/pulls)
- [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions)
- [Release notes](https://github.com/doobidoo/mcp-memory-service/releases)
- [Changelog](https://github.com/doobidoo/mcp-memory-service/blob/main/CHANGELOG.md)
