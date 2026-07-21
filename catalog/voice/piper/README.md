---
name: piper
domain: voice
upstream: https://github.com/rhasspy/piper
status: active
offline: true
last_verified: 2026-07-19
tested_on:
  - Raspberry Pi 3
tags:
  - tts
  - voice
  - offline
  - onnx
license: MIT
---

# Piper

Fast, fully-offline neural text-to-speech that runs on modest edge hardware. It
ships a self-contained prebuilt binary per architecture — bundling its own ONNX
Runtime and espeak-ng phonemizer — so there's no Python or `onnxruntime`
dependency to satisfy on the target. That's exactly what lets it run on a
**32-bit** Raspberry Pi, where heavier neural TTS engines can't even install.

In use here to drive a speakers-attached Pi that speaks arbitrary text on demand
— `speak "…"`, locally or over SSH. Synthesis is entirely local; nothing leaves
the device at inference time.

## Links

- Upstream: <https://github.com/rhasspy/piper> (maintained successor:
  <https://github.com/OHF-Voice/piper1-gpl>)
- Voices: <https://huggingface.co/rhasspy/piper-voices>

## Status

Active. Deployed to `/opt/piper` with a `speak` wrapper. See `playbook.md` for
install steps, the `armv7l` prebuilt-binary trick, and the pitfalls (including
Piper's ~3× real-time factor on a Pi 3).
