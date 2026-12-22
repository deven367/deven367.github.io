---
title: "Splitter"
description: "A free-for-life Splitwise alternative: no ads, no signup, no transaction limits, and it runs directly in your browser."
author: "Deven Mistry"
date: "2026-01-11"
kind: Web apps
categories: [javascript, react, web-app, finance]
---

[GitHub](https://github.com/deven367/splitter) · [Live App](https://stilltrying.io/splitter/)

Splitter is a free-for-life Splitwise alternative. It tracks shared expenses for a group and works out the simplest way to settle up. It is a React 18 + Vite app that runs entirely in the browser, with no backend.

## Highlights

- **No ads.** The app loads no ad scripts.
- **No transaction limits.** Add as many expenses and payments a day as you need.
- **No signup required.** Splitter has no accounts. Open the page and start adding expenses. Only the optional sync needs a GitHub account.
- **Unlimited groups and unlimited expenses.** The app puts no cap on either. The only ceiling is storage space.
- **No app install required.** Use it directly in the browser.
- **No tracking.** The app loads no analytics, and a strict Content Security Policy blocks every host except the app's own and `api.github.com`.
- Data stays in `localStorage`, or optionally syncs to your own private GitHub repo through a fine-grained token. Sync conflicts offer Keep Local, Use Remote, or Merge.
- Supports groups, members, and equal, percentage, or custom splits, with deterministic cent rounding.
- Suggests a simplified set of settlement payments, tracks payments as they happen, and exports to Excel (`.xlsx`).

## Why I built this

Splitter was born out of my aversion to Splitwise, and my paranoia about it. Its free tier capped me at 4 expenses a day and started showing ads after I had added 2. Every other Splitwise alternative I tried was missing something.

This is my attempt to solve each of those concerns, and to stay completely free, ad-free, and tracking-free.

## Quick Start

Open [stilltrying.io/splitter](https://stilltrying.io/splitter/) and start adding expenses. There is nothing to set up, and everything is saved in the browser you are using.

To keep your own copy that syncs across devices, you need a free GitHub account and three steps:

1. Fork [the repo](https://github.com/deven367/splitter) and turn on GitHub Pages for your fork.
2. Create a private repository to hold your data.
3. Create a fine-grained token for that repository and paste it into the settings of your copy.

The [README](https://github.com/deven367/splitter#how-to-use-it) walks through each click.

To run it locally from a clone of the repo:

```bash
npm ci && npm run dev
```
