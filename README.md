# Clip Studio

One command turns one long video into short vertical clips with burned-in captions. It runs on your own computer. No account, no upload, no API key.

**Get the script: [Clip Studio on Gumroad, $9](https://vedovino.gumroad.com/l/uhvhts?utm_source=github&utm_medium=readme&utm_campaign=clip-studio)** (one Python file, a README and five sample clips).

This repository is the public page for the tool: what it does, a real sample run, and its limits. The script itself is in the Gumroad download.

## What it does

1. Pulls the audio out of your video and transcribes it on your machine (faster-whisper, CPU).
2. Picks the moments: 20 to 40 seconds each, starting on a sentence start or after a pause, ranked by how much speech they hold. No AI model is called for this step.
3. Cuts each moment with ffmpeg to 1080 x 1920 H.264 with the captions burned in (white text on a dark box).
4. Writes `manifest.json` (start, end, length, suggested title, file hash for every clip) and `pack.zip`.

```
uv run clip_studio.py run --src my-video.mp4 --owner "me" --planner local --no-gate
```

## A real sample run

- One of the five clips the script made: [`sample/clip-01.mp4`](sample/clip-01.mp4) (1080 x 1920, 31 s, 15 MB)
- The manifest it wrote for all five: [`sample/manifest.json`](sample/manifest.json)

Source video: "Fixing 1978 Honda CB400A always on neutral light" by Tracey Jaquith, https://archive.org/details/decaf-neutral-light, released by its creator under CC0 1.0 (public domain dedication). It is 6 minutes 13 seconds long. The five clips run 22 to 31 seconds each. They were made with `--planner local --whisper-model small.en --exclude 100-140`. On an 8-core server with no GPU each clip took under a minute to render.

## What you need

- Python 3.11 or newer and [uv](https://docs.astral.sh/uv/).
- ffmpeg and ffprobe on your PATH, built with libass and libx264.
- A video with clear English speech. The default speech model is English only.

## Limits, said plainly

- Captions are machine transcription. They contain mistakes; names and technical words are the usual ones.
- A suggested title is the first words of the moment. It is written to the manifest, not burned into the clip.
- Moments are picked by speech density, not by meaning. Check the clips before you post them.
- A wide video is cropped to its centre. A speaker who stands at the edge of the frame can be cut off.
- Tested on Linux. macOS and Windows should work with the same tools but were not tested.
- The script does not post anywhere.

Use it only on footage you own or have the right to use.
