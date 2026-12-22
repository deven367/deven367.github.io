---
title: "Splitter"
description: "A browser-only app for tracking shared group expenses and settling up with a simplified list of payments."
author: "Deven Mistry"
date: "2026-01-11"
kind: Web apps
categories: [javascript, react, web-app, finance]
---

[GitHub](https://github.com/deven367/splitter) · [Live App](https://stilltrying.io/splitter/)

Splitter tracks shared expenses for a group and works out the simplest way to settle up. It is a React 18 + Vite app that runs entirely in the browser, with no backend.

## Highlights

- Data stays in `localStorage`, or optionally syncs to your own private GitHub repo through a fine-grained token.
- A strict Content Security Policy only allows requests to `api.github.com`. Sync conflicts offer Keep Local, Use Remote, or Merge.
- Supports groups, members, and equal, percentage, or custom splits, with deterministic cent rounding.
- Suggests a simplified set of settlement payments, tracks payments as they happen, and exports to Excel (`.xlsx`).

## Quick Start

Use the hosted app at [stilltrying.io/splitter](https://stilltrying.io/splitter/), or run it locally from a clone of the repo:

```bash
npm ci && npm run dev
```
