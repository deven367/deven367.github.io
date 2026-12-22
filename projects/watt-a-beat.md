---
title: "watt-a-beat"
description: "Turn live GPU utilization into a procedural drone and beat, with a Winamp-style floating widget."
author: "Deven Mistry"
date: "2026-07-26"
example: watt-a-beat --gui
categories: [python, audio, gpu, cli, tkinter]
---

[GitHub](https://github.com/deven367/watt-a-beat) · [Docs](https://stilltrying.io/watt-a-beat/) · [PyPI](https://pypi.org/project/watt-a-beat/)

watt-a-beat is a CLI and Winamp-style floating desktop widget that turns live GPU utilization into music. Higher GPU load raises the pitch along a minor pentatonic scale and speeds up the drums, so you can hear how hard your GPU is working.

## Highlights

- Reads GPU utilization without `sudo`: `ioreg` on macOS and `nvidia-smi` on NVIDIA GPUs. `powermetrics` is available as an option with `sudo`.
- `--gui` opens a frameless, always-on-top tkinter deck with 20-band FFT bars or an oscilloscope view. It collapses into a WindowShade mini-bar.
- Five timbres (`hum`, `warm`, `buzz`, `pulse`, `glass`) with configurable root note, octave span, glide, and drum level.

## Quick Start

```bash
uv tool install watt-a-beat   # or: pip install watt-a-beat
watt-a-beat --gui
```
