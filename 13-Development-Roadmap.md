# Development Roadmap

**Updated 25 December 2026** · Latest release [v14.1.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v14.1.0) (25 December) · [Changes since release](https://github.com/doobidoo/mcp-memory-service/compare/v14.1.0...main)

v14 is out with a smaller default tool list, and v14.1.0 ships the remaining data and store fixes planned first for Q1 2027. The rest of the quarter goes to client compatibility and retrieval quality.

[Home](Home) · [Setup](01-Installation-Guide) · [Open issues](https://github.com/doobidoo/mcp-memory-service/issues) · [Open pull requests](https://github.com/doobidoo/mcp-memory-service/pulls) · [Releases](https://github.com/doobidoo/mcp-memory-service/releases)

## v14 · smaller default tool list

[v14.0.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v14.0.0) shipped on 22 December 2026 with `core` as the default profile. Local clients see 12 tools instead of 29, remote clients 11 instead of 27. Existing tool names remain callable and stored memories need no migration. To keep the previous list, set `MCP_MEMORY_TOOL_PROFILE=full`, restart the server and reconnect clients that cache tool lists. Details are in the [v14 migration guide](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/migration/v14-tool-profiles.md).

## Q1 2027 proposal

### First, keep data intact and stores separate

The four items planned here are closed. The import fix shipped in v14.0.0, the code for the others in [v14.1.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v14.1.0).

| Work | Result |
|---|---|
| Imports ([#2319](https://github.com/doobidoo/mcp-memory-service/issues/2319)) | CSV and JSON ingestion keeps a short last value when no other chunk holds it ([PR #2320](https://github.com/doobidoo/mcp-memory-service/pull/2320)). Shipped in v14.0.0, together with the chunk settings change in [PR #2299](https://github.com/doobidoo/mcp-memory-service/pull/2299). |
| Deletes across nodes ([#2315](https://github.com/doobidoo/mcp-memory-service/issues/2315), [#1506](https://github.com/doobidoo/mcp-memory-service/issues/1506)) | Deletes by tag now write delete events, so peers see them ([PR #2329](https://github.com/doobidoo/mcp-memory-service/pull/2329), shipped in v14.1.0). A spoke delete repeated on a live hub running v14.0.0 stayed deleted through drift reconciliation, and the tombstone reached D1. |
| Store isolation ([#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880)) | Resources accept a store selector ([PR #2355](https://github.com/doobidoo/mcp-memory-service/pull/2355)) and graph traversal stays inside the claimed store ([PR #2354](https://github.com/doobidoo/mcp-memory-service/pull/2354)). Shipped in v14.1.0. |
| Tag discovery ([#2316](https://github.com/doobidoo/mcp-memory-service/issues/2316)) | `memory://tags` lists the stored tags on SQLite-vec and hybrid ([PR #2330](https://github.com/doobidoo/mcp-memory-service/pull/2330)). Shipped in v14.1.0. |

### Follow up on client compatibility and startup

- **Client reports after v14.** Track missing tools or incorrect calls, reproduce them with both profiles and add regression cases. Document when clients need the `full` override.
- **Startup ([#2242](https://github.com/doobidoo/mcp-memory-service/issues/2242)).** The server no longer imports torch at startup ([PR #2365](https://github.com/doobidoo/mcp-memory-service/pull/2365), shipped in v14.1.0). With ONNX on a Mac, `initialize` answers in about 1.4 s instead of 3.5 s. Setups that embed with SentenceTransformer start as before. A comparison on Windows is still missing.
- **SDK 2.x ([discussion #2146](https://github.com/doobidoo/mcp-memory-service/discussions/2146), [#2157](https://github.com/doobidoo/mcp-memory-service/issues/2157)).** Check client compatibility and actual Skills support before scheduling a migration. Evaluate it independently of tool profiles.

### If capacity permits, test retrieval quality

The replay fixture shipped in v14.0.0. Use the one from [PR #2303](https://github.com/doobidoo/mcp-memory-service/pull/2303) to check ranking logic for [#2301](https://github.com/doobidoo/mcp-memory-service/issues/2301). Then run real searches with a fixed model, tokenizer, candidate budget and paraphrase set. Report how often the first five hits contain **both** the cause and the test plan, alongside single-question accuracy and latency. Decide whether to expand the experiment after comparing against hybrid search ([discussion #2283](https://github.com/doobidoo/mcp-memory-service/discussions/2283)).

For contradiction handling ([#1460](https://github.com/doobidoo/mcp-memory-service/issues/1460), [#1848](https://github.com/doobidoo/mcp-memory-service/issues/1848)), settle the label split first. Evaluate on held-out pairs and count both recovered updates and memories retired incorrectly. Keep automatic replacement on hold pending that review.

## Current work

Everything on `main` at the time of this update is in v14.1.0. Two follow-ups from the work on it are open:

- The dry run of `memory_delete` misses memories whose tags contain capital letters, while the real delete by tag removes them. Deletes will ignore letter case everywhere, and the dry run will list exactly what gets deleted ([#2399](https://github.com/doobidoo/mcp-memory-service/issues/2399)).
- `memory_explore` reads at most 50 `fixes` edges per error. Remedies with recorded evidence can fall behind that limit ([#2405](https://github.com/doobidoo/mcp-memory-service/issues/2405), part of [#1580](https://github.com/doobidoo/mcp-memory-service/issues/1580)).

## What changed since the November review

Of the 26 issues linked on 6 November, 15 were closed and 11 open at the review on 22 December. Some open issues cover only the final checks or a later phase.

| Release or record | Outcome |
|---|---|
| [v12.7.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.7.0) | Untagged deletion uses the SQLite storage path ([#1870](https://github.com/doobidoo/mcp-memory-service/issues/1870)). Credential testing and saving work again ([#1839](https://github.com/doobidoo/mcp-memory-service/issues/1839)). Entity links preserve contradictions ([#1874](https://github.com/doobidoo/mcp-memory-service/issues/1874)). Typed inference thresholds were corrected ([#1457](https://github.com/doobidoo/mcp-memory-service/issues/1457)) and inferred typed labels became opt-in ([#1883](https://github.com/doobidoo/mcp-memory-service/issues/1883)). Search fallbacks stay in the selected store ([#1876](https://github.com/doobidoo/mcp-memory-service/issues/1876)). |
| [v12.8.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.8.0) and [v12.9.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.9.0) | Cloudflare, remote HTTP and Milvus gained scoped hash operations ([#1878](https://github.com/doobidoo/mcp-memory-service/issues/1878), [#1879](https://github.com/doobidoo/mcp-memory-service/issues/1879)). Access tracking preserves concurrent metadata edits ([#1464](https://github.com/doobidoo/mcp-memory-service/issues/1464)), and delta sync restores recreated fields before later edits ([#1565](https://github.com/doobidoo/mcp-memory-service/issues/1565)). Markdown vault export shipped ([#1856](https://github.com/doobidoo/mcp-memory-service/issues/1856)). The ONNX-backed classifier shipped separately from the pending decision in [#1848](https://github.com/doobidoo/mcp-memory-service/issues/1848). |
| Dashboard and CI | The translation tracker closed ([#1806](https://github.com/doobidoo/mcp-memory-service/issues/1806)), with catalog checks in [v12.8.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.8.0). The OpenAI-compatible quality provider reached dashboard settings in [v12.11.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v12.11.0) ([#1668](https://github.com/doobidoo/mcp-memory-service/issues/1668)). Site-only CI skips were verified on GitHub ([#1514](https://github.com/doobidoo/mcp-memory-service/issues/1514)). |
| [v13.0.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.0.0) through [v13.2.2](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.2) | Five tools moved to the `memory_*` prefix. Scoped entity reads and hash operations landed ([#1683](https://github.com/doobidoo/mcp-memory-service/issues/1683)), and traversal and resources followed in v14.1.0 ([#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880)). Hybrid forwarding shipped in [v13.1.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.1.0), followed by echo and delete-race fixes in [v13.2.1](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.1) and [v13.2.2](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.2.2) ([#1506](https://github.com/doobidoo/mcp-memory-service/issues/1506)). |
| [v13.4.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.4.0) through v13.6.0 | Graph relationship filters shipped ([#1855](https://github.com/doobidoo/mcp-memory-service/issues/1855)). [v13.5.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v13.5.0) introduced opt-in `core` and `minimal` profiles with `full` still the default. v13.6.0 fixed the dashboard document viewer, added a forgetting preview and restored semantic search on fresh ONNX installations. |
| [v14.0.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v14.0.0) | `core` became the default tool profile. The knowledge graph gained hub labels and a search for single memories ([PR #2307](https://github.com/doobidoo/mcp-memory-service/pull/2307)). `fixes` edges can carry evidence of when a remedy worked ([PR #2309](https://github.com/doobidoo/mcp-memory-service/pull/2309), [#1580](https://github.com/doobidoo/mcp-memory-service/issues/1580)). The version badge survives a language switch ([PR #2314](https://github.com/doobidoo/mcp-memory-service/pull/2314)). |
| [v14.1.0](https://github.com/doobidoo/mcp-memory-service/releases/tag/v14.1.0) | Search shows where each memory came from ([PR #2372](https://github.com/doobidoo/mcp-memory-service/pull/2372)). Graph filters keep the layout in place ([PR #2359](https://github.com/doobidoo/mcp-memory-service/pull/2359), [#1855](https://github.com/doobidoo/mcp-memory-service/issues/1855)). `memory_explore` lists remedies that retrieval left out ([PR #2389](https://github.com/doobidoo/mcp-memory-service/pull/2389), [#1580](https://github.com/doobidoo/mcp-memory-service/issues/1580)). `uvx mcp-memory-service server` starts the server ([PR #2345](https://github.com/doobidoo/mcp-memory-service/pull/2345)). Dashboard icons no longer disappear when translations are applied ([PR #2353](https://github.com/doobidoo/mcp-memory-service/pull/2353), [#2219](https://github.com/doobidoo/mcp-memory-service/issues/2219)), and the logging guard covers the last remaining modules ([PR #2352](https://github.com/doobidoo/mcp-memory-service/pull/2352), [#1146](https://github.com/doobidoo/mcp-memory-service/issues/1146)). |

## Other open work

- For external embeddings on Cloudflare and hybrid ([#1113](https://github.com/doobidoo/mcp-memory-service/issues/1113)), stores will record which embedding model they use before anyone can switch providers. An implementation is in progress.
- Keep per-agent harvest rules ([#1481](https://github.com/doobidoo/mcp-memory-service/issues/1481), [discussion #1393](https://github.com/doobidoo/mcp-memory-service/discussions/1393)) separate from design extraction ([#1346](https://github.com/doobidoo/mcp-memory-service/issues/1346)).
- Review valid-time queries ([#2293](https://github.com/doobidoo/mcp-memory-service/issues/2293)) and job claims ([#2269](https://github.com/doobidoo/mcp-memory-service/issues/2269)) as proposals. Earlier discussions on [agent conflicts](https://github.com/doobidoo/mcp-memory-service/discussions/1285), [background enrichment](https://github.com/doobidoo/mcp-memory-service/discussions/1286) and [evaluation](https://github.com/doobidoo/mcp-memory-service/discussions/1287) remain open.
- Explore a question box in the dashboard that answers from stored memories and cites them ([#2378](https://github.com/doobidoo/mcp-memory-service/issues/2378)). It would be opt-in, read-only and able to run on a local model. This is an idea without a release date; data integrity and store isolation come first.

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