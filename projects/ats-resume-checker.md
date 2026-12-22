---
title: "ATS Resume Checker"
description: "Score PDF and DOCX resumes for ATS compatibility with offline checks, agent-friendly JSON, or an optional LLM review."
author: "Deven Mistry"
date: "2026-02-27"
kind: Web apps
categories: [python, resume, llms, web-app, agents]
---

[GitHub](https://github.com/deven367/ats-resume-checker) · [Web App](https://stilltrying.io/ats-resume-checker/)

ATS Resume Checker scores a PDF or DOCX resume for applicant tracking system (ATS) compatibility. By default it runs offline heuristic checks. It can also emit structured JSON for coding agents, or call an LLM to review and rewrite the resume.

## Highlights

- Seven weighted checks add up to a score out of 100: contact info, standard sections, action verbs, quantified results, length, formatting, and skills.
- The web app runs entirely in the browser. Your resume never leaves your device unless you run the optional AI review with your own API key.
- `--json --include-text` and a bundled `SKILL.md` let coding agents run a fix-and-rescore loop.
- `--llm openai|anthropic|auto` adds an LLM review and rewrite on top of the heuristic score.

## Quick Start

```bash
uvx --from git+https://github.com/deven367/ats-resume-checker ats-check resume.pdf
```

This project is not published on PyPI (the `ats-resume-checker` package there is unrelated); install it from GitHub as shown above, or use the [web app](https://stilltrying.io/ats-resume-checker/).
