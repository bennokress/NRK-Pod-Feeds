# AGENTS.md

This file provides guidance to coding agents such as Claude Code when working with code in this repository.

## Project Overview

NRK News Video Podcasts: an automated RSS video feed generator for NRK's news programmes. Publishes Podcasting 2.0 video feeds (HLS) for Dagsrevyen, Dagsrevyen 21, Dagsnytt 18, Kveldsnytt and Nyhetsmorgen. Feeds are generated hourly via GitHub Actions and served from `docs/` via GitHub Pages at <https://bennokress.github.io/NRK-Pod-Feeds/>.

The pipeline is generic and could handle any NRK TV series, but `tv_programs.json` intentionally ships only these five news programmes.

The main `dagsrevyen` feed is geo-aware: when the regular 19:00 instalment is geo-blocked outside Norway (`usageRights.geoBlock.isGeoBlocked == true`), the same-day instalment from `dagsrevyen-for-utlandet` is substituted automatically so the feed stays playable from any region. The mapping lives in `GEO_FALLBACK_SERIES` in `generate_video_feeds.py`.

## Commands

### Setup
```bash
python3 -m venv venv
source venv/bin/activate
python3 -m pip install -r requirements.txt
```

### Run Tests
```bash
pytest -v
```

### Generate Feeds
```bash
python3 generate_video_feeds.py
```

### Environment Variables
- `LOG_LEVEL`: Logging level (DEBUG, INFO, WARNING, ERROR; defaults to INFO)

## Architecture

### Core Modules

- **common/tvapi.py**: NRK TV catalog client (`https://psapi.nrk.no`). Handles series metadata, season/instalment lookup (newest-first via `_embedded.seasons`), HLS stream URL extraction, and chapter (index point) retrieval.
- **common/helpers.py**: Small shared helpers: `init` (logging), `get_version`, `get_last_feed` (parse existing RSS XML), `get_podcasts_config` (read `tv_programs.json`).
- **generate_video_feeds.py**: Main feed generator. Reads `tv_programs.json`, fetches the latest valid episodes per series, builds Podcasting 2.0 RSS XML with `<podcast:alternateEnclosure>` (HLS), inline `<psc:chapters>` and external `<podcast:chapters>` JSON files.

### Output Files

- `docs/rss/video/{series_id}.xml`: Generated RSS feeds (the public subscription URLs)
- `docs/chapters/{series_id}-{YYYY-MM-DD}.json`: Per-episode chapter JSON (referenced via jsDelivr)
- `docs/index.html`: Static feed page (no JS data files needed, the five feeds are hardcoded)
- `docs/assets/images/{series_id}-square.png`: Square channel cover (1440×1440), falls back to NRK's 16:9 image if missing

### TV Programs Configuration (tv_programs.json)

```json
{
  "id": "series-id",
  "title": "De 10 siste fra Series Name",
  "season": null,
  "enabled": true,
  "type": "video"
}
```

## Committen und pushen

Committet wird über den Skill `/commit`. Er gilt ab der ersten Änderung, nicht erst beim
Commit: Steht in `.claude/commit.json` unter `branching` `"work": "feature"`, legt die Session
ihren Branch an, bevor sie die erste Datei ändert. Wie ein Branch heißt, wie er zurückkommt und wie
ein Issue endet, steht dort unter `branching` und im Skill `commit-workflow`.

## Testing Notes

- Tests make real HTTP calls to the NRK API (not mocked). Run with `LOG_LEVEL=DEBUG` for verbose output.

## About this file

`AGENTS.md` and the `.claude/` directory are authoritative working instructions during a session
and must be kept up to date. Personal instructions that only hold on this Mac go into
`CLAUDE.local.md`, which the global gitignore keeps out of every repository.

## Forbidden characters

Never use the en dash (U+2013) or the em dash (U+2014) in any file produced for this project,
including documents written through MCP tools. Use a comma, a colon, brackets, or two sentences.
The same holds for the semicolon in prose: split the sentence or use a comma. Semicolons in code stay.

# Wo Entschiedenes hingehört

Die Trennlinie verläuft zwischen **Vorgang** und **Zustand**, nicht zwischen dauerhaft und flüchtig.
Was einen Abschluss hat, bleibt ein Issue. Was keinen hat, steht im Wiki.

| | Ort |
| --- | --- |
| Architekturentscheidungen (ADRs) und ihr Verzeichnis | Wiki, Klon unter `Wiki/` |
| Tasks, Recherche-Aufträge, Entscheidungs-Tickets, Specs, Wayfinder-Maps | GitHub-Issue |
| Begriffsglossar | `GLOSSARY.md` im Wurzelverzeichnis, versioniert |
| Recherche-Befunde | Auflösungs-Kommentar am jeweiligen Recherche-Ticket |

**Das Wiki beschreibt ausschließlich den heute gültigen Zustand.** Ein Recherche-Befund ist dagegen
eine Momentaufnahme mit Datum: Er sagt, wie die Welt zum Zeitpunkt der Erhebung aussah, und gehört
deshalb an sein Ticket und nicht ins Wiki. Wird ein Befund für eine Entscheidung maßgeblich, zitiert
ihn die ADR über ihr Feld `Herkunft`.

Der Klon liegt unter `Wiki/` im Wurzelverzeichnis, ist über `.gitignore` ausgeschlossen und ist ein
eigenes Repository mit eigenem Remote. Eine ADR liest man dort als `Wiki/ADR-NNNN.md`; die Regeln
für Aufbau, Benennung und Verweise stehen in `Wiki/Home.md`, das Verzeichnis in
`Wiki/ADR-Verzeichnis.md`. Geschrieben wird im Klon, und am selben Tag gepusht, sonst meldet es der
Repo-Abgleich.

**Im Code wird eine ADR nur bei ihrer Kennung genannt, nie verlinkt.** Also „ADR 0014" im Klartext,
ohne Issue-Nummer und ohne URL. Die Nummer ist die dauerhafte Kennung; eine URL auf ein privates
Wiki wäre für jeden ohne Zugang eine Sackgasse.

**Das Glossar ist versioniert.** `GLOSSARY.md` liegt im Repo wie jede andere Datei. Die vereinbarten
Begriffe werden überall benutzt, in Issues, ADRs und Code-Kommentaren.

## Agent skills

- Bevor du ein Issue oder einen Pull Request anlegst, liest oder änderst, lies
  `docs/agents/issue-tracker.md`. Issues, Specs und Wayfinder-Maps liegen als GitHub-Issues in
  `bennokress/NRK-Pod-Feeds`.
- Bevor `/to-spec` oder `/to-tickets` etwas veröffentlicht, prüft ein `Requirements Reviewer` den
  Entwurf, wie in `docs/agents/issue-tracker.md` unter „Review before publishing“ beschrieben.
- Bevor du ein Triage-Label vergibst, lies `docs/agents/triage-labels.md`.
- Bevor du einen Fachbegriff benennst oder eine ADR liest oder schreibst, lies
  `docs/agents/domain.md`. Das Glossar ist `GLOSSARY.md` im Wurzelverzeichnis, die ADRs liegen im
  Wiki-Klon unter `Wiki/`.
