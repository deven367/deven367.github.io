---
title: "YT Video Annotator"
description: "Transcribe YouTube videos or audio locally with Whisper, then search and jump through the timestamped transcript."
author: "Deven Mistry"
date: "2023-01-22"
kind: Web apps
categories: [python, whisper, streamlit, huggingface]
---

[GitHub](https://github.com/deven367/yt-video-annotator) · [Live Demo](https://huggingface.co/spaces/deven367/yt-video-annotator-hf/)

YT Video Annotator is a Streamlit app that transcribes a YouTube video (fetched with `yt-dlp`) or an uploaded audio file locally with Whisper (`pywhispercpp`). You can then search the timestamped transcript and jump straight to the part of the video you care about.

## Highlights

- Clicking a search match or a timestamp seeks the player to that point.
- Download the edited transcript or an SRT subtitle file.
- Audio and transcript caches are bounded, and failed downloads or transcriptions can be retried.
- Requires FFmpeg.

## Quick Start

From a clone of the repo:

```bash
pip install -e .
run_app
```

Or try the [Hugging Face Space](https://huggingface.co/spaces/deven367/yt-video-annotator-hf/).
