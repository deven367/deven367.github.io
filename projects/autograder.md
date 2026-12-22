---
title: "Autograder"
description: "Self-hosted, Dockerized GitHub Actions runners for grading coursework on GitHub Enterprise Server."
author: "Deven Mistry"
date: "2026-02-10"
kind: Research & experiments
categories: [docker, github-actions, teaching, devops]
---

[GitHub](https://github.com/deven367/autograder) · [Blog Post](../posts/autograder.md)

Autograder runs self-hosted GitHub Actions runners in Docker so coursework can be graded automatically on a GitHub Enterprise Server organization. The [blog post](../posts/autograder.md) covers the setup in more detail.

## Highlights

- Ubuntu 22.04 container with GitHub Actions runner 2.321.0.
- Docker Compose orchestrates multiple concurrent runners.
- `entrypoint.sh` handles runner registration and lifecycle.
- Configured through a `.env` file (`ORG_A`, `ORG_A_PAT`, `AUTH_TOKEN`); runner names and the GHE host are set in `docker-compose.yaml`.

## Quick Start

From a clone of the repo, configure `.env` and `docker-compose.yaml`, then run:

```bash
docker compose build && docker compose up -d
```
