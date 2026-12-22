---
title: "unblunder"
description: "Analyze your Chess.com or Lichess games locally with Stockfish and find the recurring mistakes that cost you the most."
author: "Deven Mistry"
date: "2026-12-13"
example: uvx unblunder start <username>
categories: [python, chess, stockfish, cli, agents]
---

[GitHub](https://github.com/deven367/unblunder) · [Docs](https://stilltrying.io/unblunder/) · [PyPI](https://pypi.org/project/unblunder/)

unblunder analyzes your recent Chess.com or Lichess games locally with Stockfish and ranks the recurring tactical mistakes that cost you the most points. It then turns those mistakes into puzzles you can practice.

## Highlights

- `start` fetches your games, picks your main time control, and caches Stockfish analysis across up to 500 recent games. Stockfish is downloaded automatically on Linux and macOS.
- An HTML report ranks weaknesses by points lost per 100 games, alongside openings, time management, and conversion.
- Recurring motifs (fork, pin, hung piece, back-rank, and more) are tagged with matching puzzle themes.
- Exports puzzles from your own games as PGN or Anki CSV, and includes a local spaced-repetition trainer (`unblunder web serve`).
- `unblunder refresh` supports weekly scheduled updates through systemd or launchd, and a bundled `SKILL.md` lets coding agents drive it.

## Quick Start

```bash
uvx unblunder start <username>                 # Chess.com
uvx unblunder start <username> --site lichess  # Lichess
```

Or install it with `pip install unblunder`.
