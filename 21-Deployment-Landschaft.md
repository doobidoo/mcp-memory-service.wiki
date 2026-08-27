# Deployment-Landschaft

Wo dieser Dienst gebaut, gespiegelt und veröffentlicht wird — von der lokalen
Arbeitskopie bis zu PyPI, Docker Hub und mcpmemory.services.

**➜ [Diagramm öffnen](https://mcpmemory.services/deployment/)**

> [!NOTE]
> Das Diagramm ist eine handgeschriebene Momentaufnahme vom 28.08.2026, es wird
> nicht aus dem Repo generiert. Ändert sich die Topologie, wird es neu verfasst,
> nicht aktualisiert. Die Bedienoberfläche des Viewers (Guided Views, Export,
> Theme-Umschaltung) ist englisch, der Inhalt deutsch.

## Die Knoten

| Knoten | Rolle | Belegt durch |
|---|---|---|
| Entwickler-Mac | lokale Arbeit, alle Pushes gehen von hier aus | — |
| Codeberg `doobidoo/mcp-memory-service` | origin, Issues, PRs, Releases, Forgejo Actions | `CLAUDE.md` |
| Forgejo-Runner | self-hosted auf der Hetzner-VM, Label `docker` | Kopf von `.forgejo/workflows/release.yml` |
| Gitea 1.26.4 | Pull-Mirror von Codeberg, Intervall 8h, nur über das Tailnet erreichbar | dieselbe VM |
| GitHub-Mirror | Actions abgeschaltet, nur CodeQL, keine Secrets | `CLAUDE.md`, `.github/workflows/codeql.yml` |
| GitHub Pages | serviert `docs/` — ein Redirect-Stub auf mcpmemory.services | `CLAUDE.md` |
| Cloudflare Pages | mcpmemory.services, kanonische Landingpage | `.forgejo/workflows/deploy-site.yml` |
| PyPI | `mcp-memory-service`, tag-getriggert | Job `publish-pypi` |
| Docker Hub | `doobidoo/mcp-memory-service`, plus slim und multi-arch | Job `publish-docker` |
| here.now | Artefakt-Hosting, kein Deployment-Ziel des Projekts mehr | — |

## Eine Maschine, zwei Rollen

Der interessanteste Teil der Landschaft: auf der Hetzner-VM `tinyclaw`
(ubuntu-4gb-nbg1-1) laufen **beide** Dienste. Der Forgejo-Runner führt die CI
aus und veröffentlicht Pakete; derselbe Host hält den Gitea-Spiegel. Fällt die
VM aus, stehen Release-Pipeline und Spiegel gleichzeitig.

## Drei Einbahnstrassen

1. **GitHub bekommt nur Fast-Forward auf `main`, niemals Tags.** Tag-getriggerte
   Workflows laufen mit den Workflow-Dateien ihres eigenen Commits, und jeder Tag
   von vor Juni 2026 trägt Publish-Workflows, die ein zweites Mal nach PyPI und
   Docker Hub schieben würden.
2. **Gitea zieht, es schiebt nie zurück.** Pull-Mirror alle 8 Stunden.
3. **GitHub Pages liefert keinen Inhalt**, nur einen 19-Zeilen-Stub, der auf
   mcpmemory.services weiterleitet. Deshalb feuert jeder Mirror-Sync einen
   `pages build and deployment`-Lauf — erwartet, kein Ausreisser.

## Genau ein Publisher

Nur `release.yml` auf dem Hetzner-Runner veröffentlicht Pakete. Der GitHub-Mirror
hat keine Repository-Secrets und kann darum nichts publizieren. Diese Invariante
ist der Grund für die Tag-Regel oben.

## Geführte Ansichten

Das Diagramm enthält drei vordefinierte Views:

1. **Release-Pfad** — Tag-Push auf Codeberg, Runner, PyPI und Docker Hub
2. **Mirror-Pfad** — Codeberg nach Gitea und GitHub, beide Richtungen einbahnig
3. **Site-Pfad** — Merge auf `main` mit `site/**`, wrangler, Cloudflare Pages

## Verwandt

- [Archify Diagramm: MCP Memory Service Architektur](15-Archify-Diagramm) — die
  Laufzeitarchitektur des Dienstes selbst

---

## Metadaten

- **Diagramm-Generierung:** Archify v2.16, Typ `architecture`
- **Schlüssel:** `f05dc9f8...` (spec SHA256)
- **Artifact-Hash:** `f2d93bca...` (HTML SHA256)
- **Validierung:** 9/9 showcase, 0 errors, 0 warnings; visual-check pass bei
  1440x900, 1600x1000, 1920x1080 und 2048x1320 in Light und Dark
- **Erstellt:** 2026-08-28
