---
title: "article-to-kindle"
description: "Convert web articles and archive.today snapshots into Kindle-ready EPUB 3 files with embedded images."
author: "Deven Mistry"
date: "2026-08-14"
example: article-to-kindle convert <url>
categories: [python, cli, kindle, epub]
---

[GitHub](https://github.com/deven367/article-to-kindle) · [PyPI](https://pypi.org/project/article-to-kindle/)

article-to-kindle is a CLI that converts live web articles and `archive.today` snapshots into Kindle-ready EPUB 3 files with embedded images. It can also email the result straight to your Kindle.

## Highlights

- Handles `archive.today` throttling with persistent cookies, gentle pacing, and challenge detection (exit code 2 when blocked). `--browser` opens a visible Chromium window when needed (requires the `[browser]` extra).
- Builds EPUB 3 packages with an NCX table of contents, a cover, normalized images, and a local stylesheet.
- `--send` emails the EPUB to a Kindle address over standard-library SMTP, configured through `AK_*` environment variables.

## Quick Start

```bash
uv tool install article-to-kindle
article-to-kindle convert <url>
```
