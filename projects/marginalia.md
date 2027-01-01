---
title: "Marginalia"
description: "Turn Zotero paper highlights and margin questions into reading-gap diagnoses and local FSRS active-defense drills."
author: "Deven Mistry"
date: "2027-01-01"
kind: Web apps
categories: [python, zotero, fsrs, sqlite, reading, web-app, agents]
---

[GitHub](https://github.com/deven367/marginalia) · [Website](https://stilltrying.io/marginalia/) · [PyPI](https://pypi.org/project/zotero-marginalia/)

Marginalia reads your Zotero library strictly read-only, turns margin questions and color-coded highlights into a structured reading-gaps diagnosis, and quizzes you with a local FSRS spaced-repetition trainer.

## Highlights

- **Color-coded Zotero triage.** Yellow highlights feed the defense sampler, red and orange highlights (plus any comment with `?` or lookup cues) become open loops, and green highlights become an experiment queue.
- **Paper-grounded open loops.** In LLM mode (OpenRouter or local `llama.cpp`), Marginalia extracts surrounding PDF pages and drafts a reference answer only when it can verify a supporting quote; `--no-llm` runs deterministic heuristics with no LLM API calls.
- **Local FSRS active-defense trainer.** `marginalia serve` opens a Manuscript Folio web app on `127.0.0.1:8781` with Daily Drill, Gaps & Loops, Experiment Queue, and Triage & Hygiene views, plus a live `/api/insights` JSON endpoint for Glance widgets.
- **Agent-ready setup.** A bundled `SKILL.md` lets Claude Code, Codex, or other coding agents install, sync, generate reports, and launch the trainer in one line.

## Quick Start

Install from PyPI with [uv](https://docs.astral.sh/uv/getting-started/installation/) (or `pip install zotero-marginalia`):

```bash
uv tool install zotero-marginalia
mkdir -p ~/marginalia-data && cd ~/marginalia-data

export ZOTERO_API_KEY="..."   # read-only key
marginalia sync
marginalia report --no-llm
marginalia serve              # http://127.0.0.1:8781/
```

Or run one-off commands without installing via `uvx zotero-marginalia <command>`.
