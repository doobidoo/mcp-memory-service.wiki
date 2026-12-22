# Development Roadmap

**Reviewed 22 December 2026** · Latest release [v13.6.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.6.0) (19 December) · [Changes since release](https://github.com/doobidoo/mcp-memory-service/compare/v13.6.0...main)

The year-end target is v14 with a smaller default tool list. For Q1 2027, I propose we focus on data integrity, store isolation and client compatibility after the switch.

[Home](Home) · [Setup](01-Installation-Guide) · [Open issues](https://github.com/doobidoo/mcp-memory-service/issues) · [Open pull requests](https://github.com/doobidoo/mcp-memory-service/pulls) · [Releases](https://github.com/doobidoo/mcp-memory-service/releases)

## December 2026 · v14 release decision

The [community announcement](https://discord.com/channels/872122924180590643/872122924180590645/1583826006160965632) set **22 December 2026** as a tentative release target. Before approving the switch, review Discord and GitHub feedback, CI and code reviews for both profiles. Check retrieval by hash, session saving and distillation previews across clients and models.

With v14, the planned default is `core`. Local clients will see 12 tools instead of 29, remote clients 11 instead of 27. To keep the existing list, set `MCP_MEMORY_TOOL_PROFILE=full` before upgrading. Stored memories need no migration. You can try [the profiles on v13.5 and later](https://github.com/doobidoo/mcp-memory-service/blob/v13.5.0/docs/mastery/configuration-guide.md#mcp-tool-profiles).

## Q1 2027 proposal

### First, keep data intact and stores separate

| Work | What would close it |
|---|---|
| Imports ([#2319](https://github.com/doobidoo/mcp-memory-service/issues/2319), open [PR #2320](https://github.com/doobidoo/mcp-memory-service/pull/2320)) | Check CSV and JSON with zero and small overlaps. Keep the last short value exactly once when no other chunk covers it. Run the checks alongside the chunk settings change in [PR #2299](https://github.com/doobidoo/mcp-memory-service/pull/2299). |
| Deletes across nodes ([#2315](https://github.com/doobidoo/mcp-memory-service/issues/2315), [#1506](https://github.com/doobidoo/mcp-memory-service/issues/1506)) | Verify that single-tag and multi-tag deletes reach a second node and stay deleted on replay. Separately, repeat a spoke delete on a live hub running [v13.2.2](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.2) or later. Check that drift reconciliation leaves the row deleted and the tombstone reaches D1. |
| Store isolation ([#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880)) | Add an explicit store selector to `resources/read`. Test that restricted credentials see only granted data. Cover `find_connected`, `shortest_path` and `get_subgraph` with a path through a second store. That path must never affect results or ranking in `memory_explore` or `memory_detail`. Keep guards until each replacement passes. |
| Tag discovery ([#2316](https://github.com/doobidoo/mcp-memory-service/issues/2316)) | Check that `memory://tags` and per-tag resources agree with stored tags on SQLite-vec and hybrid. Include empty stores and check visibility with restricted credentials against [#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880). |

### Follow up on client compatibility and startup

- **After v14 ships.** Track client reports of missing tools or incorrect calls, reproduce them with both profiles and add regression cases. Document when clients need the `full` override.
- **Startup ([#2242](https://github.com/doobidoo/mcp-memory-service/issues/2242)).** Measure cold stdio startup through the first tool listing, then time the first search separately. Verify whether deferring optional model imports moves the wait to first use.
- **SDK 2.x ([discussion #2146](https://github.com/doobidoo/mcp-memory-service/discussions/2146), [#2157](https://github.com/doobidoo/mcp-memory-service/issues/2157)).** Check client compatibility and actual Skills support before scheduling a migration. Evaluate it independently of tool profiles.

### If capacity permits, test retrieval quality

Use the replay fixture in [PR #2303](https://github.com/doobidoo/mcp-memory-service/pull/2303) to check ranking logic for [#2301](https://github.com/doobidoo/mcp-memory-service/issues/2301). Then run real searches with a fixed model, tokenizer, candidate budget and paraphrase set. Report how often the first five hits contain **both** the cause and the test plan, alongside single-question accuracy and latency. Decide whether to expand the experiment after comparing against hybrid search ([discussion #2283](https://github.com/doobidoo/mcp-memory-service/discussions/2283)).

For contradiction handling ([#1460](https://github.com/doobidoo/mcp-memory-service/issues/1460), [#1848](https://github.com/doobidoo/mcp-memory-service/issues/1848)), settle the label split first. Evaluate on held-out pairs and count both recovered updates and memories retired incorrectly. Keep automatic replacement on hold pending that review.

## Current work

**Open for review.** [PR #2320](https://github.com/doobidoo/mcp-memory-service/pull/2320) addresses the import issue above. [PR #2314](https://github.com/doobidoo/mcp-memory-service/pull/2314) addresses the dashboard version badge after a language switch ([#2258](https://github.com/doobidoo/mcp-memory-service/issues/2258)). Check navigation icons separately ([#2219](https://github.com/doobidoo/mcp-memory-service/issues/2219)).

**Merged since v13.6.0.** The dashboard can jump to a node in 2D and 3D ([PR #2307](https://github.com/doobidoo/mcp-memory-service/pull/2307), [#1855](https://github.com/doobidoo/mcp-memory-service/issues/1855)). Callers can record evidence on a `fixes` edge and supply context when exploring remedies ([PR #2309](https://github.com/doobidoo/mcp-memory-service/pull/2309), [#1580](https://github.com/doobidoo/mcp-memory-service/issues/1580)). The adaptive retrieval benchmark gained a fixture and deterministic replay ([PR #2303](https://github.com/doobidoo/mcp-memory-service/pull/2303), [#2301](https://github.com/doobidoo/mcp-memory-service/issues/2301)). Check the next release notes before marking these as shipped.

## What changed since the November review

Of the 26 issues linked on 6 November, 15 are closed and 11 remain open. Some open issues cover only the final checks or a later phase.

| Release or record | Outcome |
|---|---|
| [v12.7.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.7.0) | Untagged deletion uses the SQLite storage path ([#1870](https://github.com/doobidoo/mcp-memory-service/issues/1870)). Credential testing and saving work again ([#1839](https://github.com/doobidoo/mcp-memory-service/issues/1839)). Entity links preserve contradictions ([#1874](https://github.com/doobidoo/mcp-memory-service/issues/1874)). Typed inference thresholds were corrected ([#1457](https://github.com/doobidoo/mcp-memory-service/issues/1457)) and inferred typed labels became opt-in ([#1883](https://github.com/doobidoo/mcp-memory-service/issues/1883)). Search fallbacks stay in the selected store ([#1876](https://github.com/doobidoo/mcp-memory-service/issues/1876)). |
| [v12.8.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.8.0) and [v12.9.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.9.0) | Cloudflare, remote HTTP and Milvus gained scoped hash operations ([#1878](https://github.com/doobidoo/mcp-memory-service/issues/1878), [#1879](https://github.com/doobidoo/mcp-memory-service/issues/1879)). Access tracking preserves concurrent metadata edits ([#1464](https://github.com/doobidoo/mcp-memory-service/issues/1464)), and delta sync restores recreated fields before later edits ([#1565](https://github.com/doobidoo/mcp-memory-service/issues/1565)). Markdown vault export shipped ([#1856](https://github.com/doobidoo/mcp-memory-service/issues/1856)). The ONNX-backed classifier shipped separately from the pending decision in [#1848](https://github.com/doobidoo/mcp-memory-service/issues/1848). |
| Dashboard and CI | The translation tracker closed ([#1806](https://github.com/doobidoo/mcp-memory-service/issues/1806)), with catalog checks in [v12.8.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.8.0). The OpenAI-compatible quality provider reached dashboard settings in [v12.11.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.11.0) ([#1668](https://github.com/doobidoo/mcp-memory-service/issues/1668)). Site-only CI skips were verified on GitHub ([#1514](https://github.com/doobidoo/mcp-memory-service/issues/1514)). |
| [v13.0.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.0.0) through [v13.2.2](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.2) | Five tools moved to the `memory_*` prefix. Scoped entity reads and hash operations landed ([#1683](https://github.com/doobidoo/mcp-memory-service/issues/1683)), with traversal and resources still tracked in [#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880). Hybrid forwarding shipped in [v13.1.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.1.0), followed by echo and delete-race fixes in [v13.2.1](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.1) and [v13.2.2](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.2) ([#1506](https://github.com/doobidoo/mcp-memory-service/issues/1506)). |
| [v13.4.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.4.0) through v13.6.0 | Graph relationship filters shipped ([#1855](https://github.com/doobidoo/mcp-memory-service/issues/1855)). [v13.5.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.5.0) introduced opt-in `core` and `minimal` profiles with `full` still the default. v13.6.0 fixed the dashboard document viewer, added a forgetting preview and restored semantic search on fresh ONNX installations. |

## Other open work

- Continue the logging guard rollout ([#1146](https://github.com/doobidoo/mcp-memory-service/issues/1146)). For external embeddings on Cloudflare and hybrid ([#1113](https://github.com/doobidoo/mcp-memory-service/issues/1113)), agree how existing stores identify their embedding model before switching providers.
- Keep per-agent harvest rules ([#1481](https://github.com/doobidoo/mcp-memory-service/issues/1481), [discussion #1393](https://github.com/doobidoo/mcp-memory-service/discussions/1393)) separate from design extraction ([#1346](https://github.com/doobidoo/mcp-memory-service/issues/1346)).
- Review valid-time queries ([#2293](https://github.com/doobidoo/mcp-memory-service/issues/2293)), job claims ([#2269](https://github.com/doobidoo/mcp-memory-service/issues/2269)) and linked data ([#1094](https://github.com/doobidoo/mcp-memory-service/issues/1094)) as proposals. Earlier discussions on [agent conflicts](https://github.com/doobidoo/mcp-memory-service/discussions/1285), [background enrichment](https://github.com/doobidoo/mcp-memory-service/discussions/1286) and [evaluation](https://github.com/doobidoo/mcp-memory-service/discussions/1287) remain open.

Earlier milestone summaries remain available in this page's [revision history](https://github.com/doobidoo/mcp-memory-service/wiki/13-Development-Roadmap/_history).

## How progress is assessed

- Each implementation increment should have an explicit acceptance condition, a focused regression check where appropriate, and a link to its issue or pull request.
- Store isolation, sync convergence and preservation of existing data take precedence over adding more interfaces or deployment topologies.
- Performance claims need a dated benchmark with the dataset, backend, hardware and measured percentile. Test coverage and code-quality targets need a reproducible command and baseline.
- This roadmap makes no universal uptime SLA for self-hosted deployments. Operational targets depend on the deployment and its measured behavior.

## Contributing and review

Use [CONTRIBUTING.md](https://github.com/doobidoo/mcp-memory-service/blob/main/CONTRIBUTING.md) before taking an issue. Check existing claims and pull requests; follow the issue's claim and assignment process before implementation. Documentation of a work item here does not assign it.

### Review cycle

- **When a target is announced**, link the public source and record the date, whether it is tentative or confirmed, and what remains to be checked. If the date passes, record the decision or mark it pending.
- **After each release**, compare the release notes with the items above. Move delivered work to the release summary and keep any remaining acceptance checks visible. A merge or a closed issue alone does not establish that a feature shipped.
- **On 15 March, June, September and December**, review the quarter so far and propose up to three priorities for the next one. For each, state the outcome, dependencies and acceptance checks. Identify what will wait. Check changes since the review before the quarter starts.

The next review is **15 March 2027** for Q2. The maintainer reviews the proposal before publication. Between reviews, follow the linked issues, pull requests and release notes.

- [Open issues](https://github.com/doobidoo/mcp-memory-service/issues)
- [Pull requests](https://github.com/doobidoo/mcp-memory-service/pulls)
- [Discussions](https://github.com/doobidoo/mcp-memory-service/discussions)
- [Release notes](https://github.com/doobidoo/mcp-memory-service/releases)
- [Changelog](https://github.com/doobidoo/mcp-memory-service/blob/main/CHANGELOG.md)
