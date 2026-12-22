---
title: "GitHub Streak"
description: "Track your current, previous, and longest GitHub contribution streaks from the terminal or Python."
author: "Deven Mistry"
date: "2024-10-25"
example: ghstreak --tui
categories: [python, github, cli, textual]
---

[GitHub](https://github.com/deven367/github-streak) · [Docs](https://stilltrying.io/github-streak/) · [PyPI](https://pypi.org/project/github-streak/)

`ghstreak` tracks your current, previous, and longest GitHub contribution streaks using the GitHub GraphQL API. Use it as a CLI, a full-screen terminal dashboard, or a Python library.

## Highlights

- An inline Rich summary shows the time left until midnight, progress toward your best streak, and a weekday breakdown.
- `--tui` opens Streak Studio, a full-screen Textual dashboard with insights and calendar tabs.
- Supports `--days N`, `--all-time`, `--json`, and `--plain` output.
- Python API: `fetch_contribution_history` and `calculate_insights`.
- Authenticates with `GITHUB_TOKEN`, `GH_TOKEN`, or `gh auth token`.

## Quick Start

The PyPI package is `github-streak`; the command it installs is `ghstreak`.

```bash
pip install github-streak
ghstreak --tui
```
