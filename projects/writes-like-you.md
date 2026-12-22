---
title: "writes-like-you"
description: "Fine-tune a language model on your own Notion writing archive so it writes in your style."
author: "Deven Mistry"
date: "2022-03-07"
kind: Research & experiments
categories: [python, llms, fine-tuning, notion]
---

[GitHub](https://github.com/deven367/writes-like-you)

writes-like-you fine-tunes a language model to match your writing style, using your own Notion writing archive as training data.

## Highlights

- The `wlu` CLI exports a Notion database to a CSV with one row per UTC date.
- The export handles nested and paginated blocks, makes sequential rate-limited requests, and reports Notion API errors explicitly.
- The fine-tuning notebook lives at `nbs/finetune.ipynb`.
- Uses `uv`, `make`, and Python 3.13.

## Quick Start

From a clone of the repo, set `NOTION_TOKEN` and `NOTION_DATABASE_ID` in `.env`, then run:

```bash
make sync && make run
```
