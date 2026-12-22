---
title: "borderless"
description: "A local-first CLI that scores profile evidence against US talent visa criteria and 18 pathways in 15 other countries."
author: "Deven Mistry"
date: "2026-12-04"
example: uvx borderless -p profile.yaml
categories: [python, cli, immigration, llms, agents]
---

[GitHub](https://github.com/deven367/borderless) · [Docs & Report Viewer](https://stilltrying.io/borderless/) · [PyPI](https://pypi.org/project/borderless/)

borderless is a local-first CLI that scores the evidence in a profile against US talent visa criteria (EB-1A, EB-1B, EB2-NIW, O-1A). It also covers 18 talent and skilled-migration pathways across 15 other countries, including the UK, Canada, Germany, France, Australia, the UAE, Singapore, and Japan.

**Ratings are directional evidence signals, not legal advice.**

## Highlights

- Built for coding agents: `schema`, `validate --json`, `pathways --json`, a repeatable `--country` flag, and a bundled `SKILL.md`.
- `--review` sends the results to an LLM for strategic feedback (OpenRouter by default, or Anthropic, OpenAI, or DeepSeek).
- `borderless-report` writes Markdown reports.
- The static [report viewer](https://stilltrying.io/borderless/) renders `report.json` in the browser with no backend.

## Quick Start

```bash
uvx borderless -p profile.yaml
```

Or install it with `pip install borderless`.
