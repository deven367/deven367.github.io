---
title: "Bayāz"
description: "A local poetry and listening notebook for Urdu and Persian ghazals, qawwali, and Bhakti verse."
author: "Deven Mistry"
date: "2026-12-12"
kind: Web apps
categories: [python, fastapi, sqlite, poetry, urdu, web-app, agents]
---

[GitHub](https://github.com/deven367/bayaz) · [Website](https://stilltrying.io/bayaz/) · [PyPI](https://pypi.org/project/bayaz/)

Bayāz (بیاض) is a notebook for Urdu and Persian ghazals, qawwali, and Bhakti verse. It keeps the full poem, the points where a singer changed or borrowed a line, and your own notes in one place. It runs as a local web app on your computer, backed by SQLite, with no account or API key.

## Highlights

- **Several scripts side by side.** Show Urdu alongside Devanagari, Roman transliteration, and English meanings. Select an underlined word to see its definition.
- **Performance order.** For a *mehfil* (a musical gathering), switch between the order sung on stage and the order of the original poem.
- **Phonetic search.** Searches like `der haram`, `दैर`, or `دیر و حرم` find the same verse, which helps when you remember the sound but not the spelling.
- **YouTube capture.** With `yt-dlp` installed, it imports subtitles from a video, groups repeated lines in first-sung order, and keeps timestamps for saved lines.
- **Poet attribution.** Compares a saved entry with sourced credits in your notebook and a public Ajab Shahar catalogue. An optional archive search sends one selected line to Rekhta and Sufinama, plus Hindwi for Hindi.
- **Local data and exports.** The library lives in `~/.local/share/bayaz/bayaz.db`. Export a readable Markdown notebook or a JSONL archive you can restore. A `bayaz` CLI covers search, sync, stats, capture, and export, and a bundled `SKILL.md` lets coding agents install and start it.

## Quick Start

With [uv](https://docs.astral.sh/uv/getting-started/installation/) installed:

```bash
uvx --python 3.14 bayaz start
```

Or install it with `uv tool install --python 3.14 bayaz` or `pip install bayaz`.

Then open `http://127.0.0.1:8742/` and keep the terminal running. The first launch creates a notebook with 37 sample verses. Use `serve` instead of `start` to begin with an empty notebook.
