---
name: youtube-audio-converter
description: "Use when the user wants to download or extract audio from YouTube videos, playlists, or URL files. Wraps the youtube-to-mp3 CLI (yt-dlp + ffmpeg)."
version: 1.0.0
author: kim
license: MIT
metadata:
  hermes:
    tags: [youtube, audio, download, mp3, yt-dlp, ffmpeg, media]
    related_skills: [youtube-content, songsee]
---

# YouTube Audio Converter

## Overview

A CLI tool to extract audio from YouTube videos and convert to MP3, M4A, WAV, FLAC, Opus, AAC, Vorbis, or ALAC. Uses `yt-dlp` (required in practice — `youtube-dl` is unmaintained and often fails on modern YouTube), with `ffmpeg` for conversion. Installed as `youtube-to-mp3` in `~/.local/bin/`.

## When to Use

- User asks to download audio from a YouTube video or playlist
- User wants to convert YouTube videos to MP3 or another audio format
- User has a list of YouTube URLs in a file and wants batch conversion
- User wants to preview what would be downloaded before committing
- User wants to avoid re-downloading already-processed videos

Don't use for:
- Video download (video-only, not audio extraction) — use `yt-dlp` directly
- Non-YouTube sources — this tool only supports YouTube URLs

## Prerequisites

The command must be installed. Check with:

```bash
which youtube-to-mp3
```

If not found, clone and install from GitHub:

```bash
git clone https://github.com/ksdok/youtube-audio-converter.git
cd youtube-audio-converter
./install.sh
```

Dependencies: `yt-dlp` and `ffmpeg` must be on PATH.

## Commands Reference

| Command | Description |
|---------|-------------|
| `youtube-to-mp3 URL` | Download and convert a single video |
| `youtube-to-mp3 URL1 URL2` | Download multiple videos |
| `youtube-to-mp3 urls.txt` | Read URLs from a text file (one per line, `#` comments OK) |
| `youtube-to-mp3 --playlist URL` | Download a full playlist |
| `youtube-to-mp3 --archive archive.txt urls.txt` | Skip already-downloaded videos |
| `youtube-to-mp3 -o ./output -f flac URL` | Custom output dir and format |
| `youtube-to-mp3 --dry-run URL` | Preview without downloading |
| `youtube-to-mp3 --interactive` | Guided interactive mode (4 steps: source → playlist detection → config → confirm) |
| `youtube-to-mp3 --help` | Show help |

### CLI Options

| Option | Description | Default |
|--------|-------------|---------|
| `-h, --help` | Show help | — |
| `-o, --output DIR` | Output directory | `./mp3` |
| `-f, --format FORMAT` | Audio format (mp3, m4a, wav, flac, opus, aac, vorbis, alac) | `mp3` |
| `--playlist` | Process full playlists | Disabled |
| `--archive FILE` | Track downloaded videos to skip duplicates | None |
| `-i, --interactive` | Start interactive assistant | Disabled |
| `--dry-run` | Preview without downloading | Disabled |

## Output Naming

Files are saved as: `Video Title [YouTube_ID].mp3`

The ID suffix prevents overwriting files with the same title.

## Common Pitfalls

1. **Playlist downloaded as single video.** By default, only the first video of a playlist is downloaded. Use `--playlist` to get the full list.

2. **Format rejection.** Format names are case-insensitive but must be in the supported list. `MP3` works, `xyz` does not. Supported: mp3, m4a, wav, flac, opus, aac, vorbis, alac.

3. **Download failures.** YouTube changes its algorithms frequently. If downloads fail, update yt-dlp: `pip install -U yt-dlp` or `brew upgrade yt-dlp`.

4. **Output directory created in CWD.** The default `./mp3` is relative to the current working directory, not the script location. Use `-o` for an absolute path when it matters.

5. **URL file with whitespace.** Lines in URL files are trimmed of leading/trailing whitespace before processing. Comments (`#`) and empty lines are ignored.

6. **Ctrl+C during batch.** A global SIGINT trap exits cleanly with code 130. yt-dlp may leave `.part` temp files on interruption — safe to delete manually.

7. **macOS Bash 3.2 — no `${var,,}` lowercase expansion.** macOS ships Bash 3.2 which does not support `${1,,}` (Bash 4.0+ only). Use `tr '[:upper:]' '[:lower:]'` instead. This bit us in `is_supported_format` and the format normalization in `cli.sh`/`interactive.sh`.

8. **macOS coreutils — no `--` separator for chmod/cp/mkdir.** Unlike GNU coreutils, macOS BSD `chmod`, `cp`, and `mkdir` do not accept `--` as an end-of-options separator. Using `chmod +x -- "$file"` fails with "No such file or directory". Drop `--` from these commands on macOS. `rm` does support `--` on macOS, so keep it there.

## Verification Checklist

- [ ] `youtube-to-mp3` is on PATH (`which youtube-to-mp3`)
- [ ] `yt-dlp` and `ffmpeg` are installed
- [ ] `--dry-run` works for a quick test without downloading
- [ ] Test with a known-good YouTube URL to confirm download works
- [ ] Verify the output file is playable in an audio player
- [ ] Output directory is correct (check `-o` if not using default)

## References

- `references/spotify-batch-extraction.md` — Pattern for extracting large track lists (50+) from Spotify via SpotifyClient directly, bypassing the chat interface for speed.