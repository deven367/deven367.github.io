---
title: "Splitter"
description: "A free-for-life Splitwise alternative in your browser: no ads, no signup, and no transaction limits."
author: "Deven Mistry"
date: "2026-01-11"
kind: Web apps
categories: [javascript, react, web-app, finance]
---

[GitHub](https://github.com/deven367/splitter) · [Live App](https://stilltrying.io/splitter/)

Splitter is a free-for-life Splitwise alternative that tracks shared expenses for a group and works out the simplest way to settle up. Built with React 18 and Vite, it runs entirely in the browser with no backend server.

## Highlights

- **No ads.** The app shows no ads and loads no ad scripts.
- **No transaction limits.** Add as many expenses and payments a day as you need.
- **No signup required.** Splitter has no accounts. Open the page and start adding expenses. Only the optional sync needs a GitHub account.
- **No app-imposed limits.** Unlimited groups, expenses, and daily transactions (bounded only by browser or GitHub storage).
- **No app install required.** Use it directly in the browser.
- **No tracking.** The app loads no analytics or third-party scripts. Apart from its own files, the only server it talks to is `api.github.com`, and only if you turn on sync. A strict Content Security Policy (a browser security rule) blocks every other host.
- **Browser storage or private sync.** Data stays in your browser's built-in storage (`localStorage`), or optionally syncs to your own private GitHub repository through an access token limited to that repository. If two devices edit at once, you choose Keep Local, Use Remote, or Merge.
- **Flexible splits.** Supports groups and members, with equal, percentage, or custom splits, and rounds to the cent the same way every time.
- **Settlements and Excel export.** Suggests a simplified set of settlement payments, tracks payments as they happen, and exports to Excel (`.xlsx`).

## Why I built this

Splitter was born out of my aversion to Splitwise and my paranoia about it. Its free tier capped me at 4 expenses a day and started showing ads after I added 2. Every other Splitwise alternative I tried was missing something.

Splitter is my attempt to solve each of those concerns while staying completely free, ad-free, and tracking-free.

## Quick Start

Open [stilltrying.io/splitter](https://stilltrying.io/splitter/), add your group members, and start logging expenses. Everything saves in your browser automatically—nothing to set up.

To sync across your devices, use a free GitHub account (no forking needed):

1. Create a private repository named `splitter-data` (checked with **Add a README** so it has a default branch).
2. Create a fine-grained access token scoped only to `splitter-data` (**Contents: Read and write**), then open **⚙️** on [stilltrying.io/splitter](https://stilltrying.io/splitter/), paste the token, enter `<your-username>/splitter-data` (and its default branch), and click **Save & Connect**.

The [README](https://github.com/deven367/splitter#how-to-use-it) has direct links and an optional self-hosting path.

For developers, to run the app locally from a clone of the repo:

```bash
npm ci && npm run dev
```
