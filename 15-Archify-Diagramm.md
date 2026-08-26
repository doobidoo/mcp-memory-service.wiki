# Archify Diagramm: MCP Memory Service Architektur

## Interaktives Architektur-Diagramm

Dieses Diagramm wurde mit [Archify](https://github.com/tt-a1i/archify) generiert und visualisiert die komplette Architektur des MCP Memory Service — von Hermes Agent durch das mcplex Gateway bis zum Memory Service mit Storage und Search.

### Live-Version

Ein interaktives, responsives HTML-Diagramm mit:

- **Pan/Zoom** — Frei bewegen und vergrößern
- **Suche** — Schnelles Finden von Nodes
- **Focus** — Einzelne Nodes hervorheben mit Upstream/Downstream Reach
- **Route-Probing** — Geordnete Pfade durchs System prüfen
- **Light/Dark Theme** — Umschaltbar per Klick
- **Export** — PNG, SVG, WebM

🔗 **[Hier öffnen (here.now)](https://arctic-cedar-dv5h.here.now/)**

### Diagramm-Typen im Detail

| Komponente | Rolle | Adresse |
|------------|-------|---------|
| **Hermes Agent** | KI-Agent (Qwen3.6-35B) | Local |
| **MCP Native Client** | Tool Discovery & Registrierung | `mcp_mcplex_gateway_*` |
| **mcplex Gateway** | Meta-Gateway, consolidiert alle Backends | `http://127.0.0.1:3100` |
| **Memory Backend** | Primary Memory Service | `localhost:8000` |
| **REST API Layer** | `/api/memories`, `/api/search`, `/api/manage/` | Port 8000 |
| **Semantic Search** | Vector Similarity, Embeddings | In-Memory |
| **Deduplication** | Content-Hash Semantik-Dedup | Pre-Write |
| **Memory Store** | Persistente Datenbank, strukturiert | Persist |

### Guided Views

Das Diagramm enthält drei vordefinierte Views:

1. **Full System** — Complete topology from Hermes Agent through mcplex gateway to memory storage
2. **Storage Path** — Follow a memory_store call from Hermes through to persistent storage
3. **Search Path** — Trace a memory_search query from Hermes through semantic search

---

## Metadaten

- **Diagramm-Generierung:** Archify v2.16
- **Schlüssel:** `79662cbf...` (spec SHA256)
- **Artifact-Hash:** `2d73c6d2...` (HTML SHA256)
- **Validierung:** 9/9 showcase, 0 errors, 0 warnings
- **Erstellt:** 2026-08-26

---

## HTML-Asset

Die vollständige HTML-Datei (`archify-mcp-memory-service.html`, 706 KB) ist im Wiki-Repository verfügbar als Raw-Download:

📥 [archify-mcp-memory-service.html (Raw)](https://codeberg.org/doobidoo/mcp-memory-service.wiki/raw/branch/main/archify-mcp-memory-service.html)

Nach dem Download kann das Diagramm offline in jedem Browser geöffnet werden — vollständig self-contained, keine externen Abhängigkeiten.
