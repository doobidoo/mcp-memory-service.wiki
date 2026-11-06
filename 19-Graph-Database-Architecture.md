# Graph Database Architecture

Reviewed 2026-11-06 against v12.6.0 and current GitHub main. Python 3.11+ is required.

The memory graph stores relationships used for traversal, entity-based retrieval and conflict reasoning. It is distinct from the embedding index used to find semantically similar content. An edge records a relationship; an inferred label is not automatically a verified fact.

## Storage and backend support

SQLite-based graph storage uses the `memory_graph` table with source/target identifiers, relationship type and supporting metadata. Hybrid uses its local graph. Milvus implements graph operations through its graph storage. The Cloudflare backend does not provide the entity-graph functionality required by two-phase entity retrieval.

Graph operations use the active backend. Do not run a SQLite migration script against an unrelated path and assume it changed a remote backend or another named store.

## Association storage modes

`MCP_GRAPH_STORAGE_MODE` still defaults to `dual_write`:

| Mode | Purpose |
|---|---|
| `memories_only` | Legacy association representation in memories. |
| `dual_write` | Maintain both legacy association representation and graph storage during migration/compatibility operation. |
| `graph_only` | Store associations in the graph representation; use only after checking migration state and consumers. |

These modes concern association storage. They do not by themselves populate every entity relationship, partition all graph reads, or configure synchronization. Keep the default unless you have checked why a deployment needs another mode. This page does not prescribe a downgrade to an old v8 release.

## Entity linking

Entities can be extracted from tags, mentions, hashtags, URLs, paths and configured terms or domain extractors. Store-time linking is opt-in:

```bash
export MCP_ENTITY_LINKING_ENABLED=1
```

Generic tags can connect many otherwise unrelated memories. `MCP_ENTITY_TAG_INCLUDE` and `MCP_ENTITY_TAG_EXCLUDE` filter which tags become entities; they do not filter entities extracted from content. Include patterns apply first, then exclude patterns.

For example, to exclude common generic tags from future extraction:

```bash
export MCP_ENTITY_TAG_EXCLUDE='bugfix,project:*'
```

Changing extraction settings does not automatically replace existing entity edges. Use the preview/apply rebuild procedure below when that is the intended operation.

## Query the graph through MCP

Arguments for `memory_graph` to find connected memories:

```json
{"action": "connected", "hash": "replace-with-existing-hash", "max_hops": 2}
```

Find a path:

```json
{"action": "path", "hash1": "replace-with-first-hash", "hash2": "replace-with-second-hash", "max_depth": 5}
```

Inspect one entity:

```json
{"action": "entity_profile", "entity_name": "replace-with-existing-entity"}
```

`extract_entities` writes entity relationships. Other graph actions, backend availability and credential scopes must be checked against the advertised tool schema. Do not assume every action is read-only merely because the tool is named `memory_graph`.

For query-based exploration, use `memory_explore` to select entities and `memory_detail` to retrieve their chunks and neighbors. See [Token-Efficient Retrieval](20-Token-Efficient-Retrieval) for prerequisites and response-size controls.

## Rebuild existing entity relationships

Arguments for `memory_quality`:

```json
{"action": "rebuild_entities", "dry_run": true}
```

The preview does not modify edges, but the operation requires write scope. Back up the database, pause other writers and consolidation, restart with the intended extractor settings, then inspect the report before applying with `dry_run: false`.

This action rebuilds `has_entity` and `shares_entity` relationships using current extraction settings; it is not a complete graph-schema migration or a quality rescore. Other relationship types are protected. Supported backends, memory requirements and partial-failure recovery are described in [the full rebuild procedure](20-Token-Efficient-Retrieval#rebuilding-the-entity-graph).

## Limitations to account for

- The SQLite graph representation is not a general multigraph with unlimited independent relationship types per source/target pair. Entity linking and typed relationships require care when they touch the same pair; [#1874](https://github.com/doobidoo/mcp-memory-service/issues/1874) tracks contradiction edges replaced during store-time linking.
- Type-based inferred labels need content evidence and review. Do not treat a graph visualization or a similarity score as confirmation of causality or contradiction.
- Store-scoped graph/resource isolation is still tracked in [#1683](https://github.com/doobidoo/mcp-memory-service/issues/1683) and [#1880](https://github.com/doobidoo/mcp-memory-service/issues/1880). Existing guards may refuse restricted operations; do not work around them by broadening credentials without understanding the boundary.
- Graph views may show only a limited subset. A missing visible node or edge is not sufficient evidence that storage has lost it.

## Historical migration and operational checks

The former December 2025 migration, fixed dataset counts and v8.51 upgrade instructions are historical. Preserve a backup and check the schema/version of the actual deployment before running any migration helper. Use the current [graph migration reference](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/migration/graph-migration-guide.md) as context, and check its commands against the target version rather than copying a historical version pin.

After a graph change, verify representative memories and relationships, conflict visibility, query results, named-store behavior and the relevant backend's logs. A reduced database size or a successful HTTP response does not establish that all relationships were preserved.

References: [SQLite graph implementation](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/storage/graph.py), [graph configuration](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/config/graph.py), [MCP tool schemas](https://github.com/doobidoo/mcp-memory-service/blob/main/src/mcp_memory_service/tools/registry.py), [page history](https://github.com/doobidoo/mcp-memory-service/wiki/19-Graph-Database-Architecture/_history).
