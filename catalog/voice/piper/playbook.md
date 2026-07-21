# Piper TTS — deployment playbook

Fully-offline neural text-to-speech. Ships a self-contained prebuilt binary per
architecture (bundles its own ONNX Runtime + espeak-ng phonemizer), so there is
nothing to compile and no Python / `onnxruntime` dependency on the target.

## Target & prerequisites

- **Arch:** works on `x86_64`, `aarch64`, and **`armv7l` / `armhf` (32-bit)** —
  the last is why Piper fits a 32-bit Raspberry Pi where many neural TTS engines
  don't.
- **Hardware floor:** validated on a Raspberry Pi 3 (4× Cortex-A53, 1 GB RAM),
  Raspberry Pi OS Bookworm, 32-bit.
- **Audio:** any ALSA playback device. On a Pi the 3.5mm jack is usually
  `card 1` (`bcm2835 Headphones`); HDMI is `card 0`. Check with `aplay -l`.
- **Network:** needed once, to download the binary + a voice. Inference is 100%
  offline afterward.
- **Disk:** ~120 MB (binary ~25 MB + a medium voice ~63 MB).

## Install (to /opt/piper)

```bash
# 1. Architecture-matched prebuilt binary (armv7l shown; swap for aarch64/x86_64)
URL=$(curl -fsSL https://api.github.com/repos/rhasspy/piper/releases/latest \
      | grep -oE 'https://[^"]*piper_linux_armv7l\.tar\.gz' | head -1)
curl -fL -o /tmp/piper.tar.gz "$URL"
rm -rf /opt/piper && tar xzf /tmp/piper.tar.gz -C /opt      # -> /opt/piper/piper + bundled libs

# 2. A voice — the .onnx and .onnx.json MUST live together
mkdir -p /opt/piper/voices
BASE=https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium
curl -fL -o /opt/piper/voices/en_US-lessac-medium.onnx      "$BASE/en_US-lessac-medium.onnx"
curl -fL -o /opt/piper/voices/en_US-lessac-medium.onnx.json "$BASE/en_US-lessac-medium.onnx.json"
```

## The `speak` wrapper

`/opt/piper/say.sh`, symlinked to `/usr/local/bin/speak`, speaks arbitrary text
through the 3.5mm jack:

```bash
#!/usr/bin/env bash
set -euo pipefail
PIPER=/opt/piper/piper
MODEL="${PIPER_MODEL:-/opt/piper/voices/en_US-lessac-medium.onnx}"
DEV="${PIPER_ALSA_DEV:-plughw:1,0}"        # card 1 = 3.5mm jack
if [ "$#" -gt 0 ]; then TEXT="$*"; else TEXT="$(cat)"; fi
TMP="$(mktemp --suffix=.wav)"; trap 'rm -f "$TMP"' EXIT
printf '%s\n' "$TEXT" | "$PIPER" --model "$MODEL" --output_file "$TMP" 2>/dev/null
aplay -q -D "$DEV" "$TMP"
```

```bash
chmod +x /opt/piper/say.sh
sudo ln -sf /opt/piper/say.sh /usr/local/bin/speak
```

## Verify / milestone

```bash
speak "If you can hear this, Piper works."       # on the box
ssh <user>@<host> speak "Hello from my laptop."  # send arbitrary text remotely
echo "piped in" | speak                           # stdin form
```

**Milestone = a human hears the sentence.** `aplay` exiting 0 only proves the
pipeline is wired, not that sound is audible — confirm by ear.

## Operate

- Change voice: `PIPER_MODEL=/opt/piper/voices/<voice>.onnx speak "…"` (more at
  <https://huggingface.co/rhasspy/piper-voices>).
- Change output device: `PIPER_ALSA_DEV=plughw:0,0 speak "…"` (e.g. HDMI).
- Set jack volume: `amixer -c 1 sset PCM 90% unmute`.

## Pitfalls & lessons

- **Use the prebuilt binary, not `pip install piper-tts`, on 32-bit ARM.** The
  pip route pulls in `onnxruntime`, which has the same armv7l wheel gap. The
  release tarball bundles its own `libonnxruntime.so`.
- **Performance:** real-time factor ≈ **3.0** on a Pi 3 with the *medium* voice
  (~16 s to render ~5 s of audio). Fine for short prompts; drop to a **`low`**
  voice, or stream with `--output-raw | aplay -r <rate> -f S16_LE -t raw -`, if
  you want lower latency-to-first-sound.
- **Audio device:** external speakers on the 3.5mm jack are `card 1`
  (`plughw:1,0`), not `card 0` (HDMI). Wrong card = silence with a clean exit
  code — nothing errors, you just hear nothing.
- **Voices travel in pairs:** the `.onnx` and its matching `.onnx.json` must be
  in the same directory or Piper won't load the model.
- **Wi-Fi flap:** this box is wireless (`eth0` down). A network probe can briefly
  show "no default route" mid-reconnect — re-check before concluding it's
  offline.
