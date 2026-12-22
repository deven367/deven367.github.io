---
title: "unhoard"
description: "Turn a Notion database of Twitter/X bookmarks into a daily review deck, a weekend digest, and a local MCP server."
author: "Deven Mistry"
date: "2026-12-01"
example: unhoard init
categories: [python, notion, mcp, llms, sqlite]
---

[GitHub](https://github.com/deven367/unhoard) · [Docs](https://stilltrying.io/unhoard/) · [PyPI](https://pypi.org/project/unhoard-cli/)

unhoard turns a Notion database of exported Twitter/X bookmarks into a daily review deck, a weekend email digest, and a local MCP server that coding agents can search.

## Highlights

- Syncs Notion incrementally into local SQLite with FTS5. It only writes back to the `Done Reading?` and `Tags` properties.
- A keyboard-driven dashboard serves 5 cards a day (2 Fresh, 2 Vault Gems, 1 Wildcard), plus a thread and quote-tweet reader, a Deep Read queue, and full-text search.
- Optional AI enrichment through the Codex or Claude CLI adds TL;DRs, signal scores, and tags, and unfurls arXiv, Hugging Face Papers, and GitHub links.
- Videos longer than 30 minutes are transcribed with `faster-whisper` or `yt-dlp` captions into timestamped chapters.
- Friday–Sunday HTML digests are sent over OpenMail.

## Quick Start

The PyPI package is `unhoard-cli`.

```bash
uv tool install unhoard-cli
unhoard init
```
