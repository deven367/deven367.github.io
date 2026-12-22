---
title: "talk-to-a-file"
description: "A minimal CLI for asking Claude questions about a PDF from your terminal."
author: "Deven Mistry"
date: "2024-05-30"
categories: [python, anthropic, llms, cli]
aliases: [talk-to-a-paper.html]
---

[GitHub](https://github.com/deven367/talk-to-a-file) · [Docs](https://stilltrying.io/talk-to-a-file/) · [PyPI](https://pypi.org/project/talk-to-a-file/)

talk-to-a-file is a minimal CLI that loads a PDF and opens an interactive Q&A session with Claude through the Anthropic API. Set `ANTHROPIC_API_KEY`, run `talk-to-a-file <pdf>`, and type `exit` or `quit` when you are done.

## Quick Start

```bash
pip install talk-to-a-file
export ANTHROPIC_API_KEY=...
talk-to-a-file paper.pdf
```
