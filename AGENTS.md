# AGENTS.md

This file provides guidance to coding agents such as Claude Code when working with code in this repository.

## Project Overview

NRK Dagsrevyen Video Podcasts: an automated RSS video feed generator for NRK's flagship news programme. Publishes Podcasting 2.0 video feeds (HLS) for Dagsrevyen (19:00) and Dagsrevyen 21 (21:00). Feeds are generated hourly via GitHub Actions and served from `docs/` via GitHub Pages at <https://bennokress.github.io/NRK-Pod-Feeds/>.

The pipeline is generic and could handle any NRK TV series, but `tv_programs.json` intentionally ships only the two Dagsrevyen variants.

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
- `docs/index.html`: Static feed page (no JS data files needed; the two feeds are hardcoded)
- `docs/assets/images/{series_id}.jpg`: Square channel cover (1920×1920); falls back to NRK's 16:9 image if missing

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
