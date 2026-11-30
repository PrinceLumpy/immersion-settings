# Scripts

Top‑level script collection for the **Immersion Settings** project.

## `scripts/anki/`

- **auto-miner/** – Convert MP3 → VO (VOB), generate Chinese mined notes, and produce `auto-mine-zh.config.json`.
- **create-dict/** – ZIP datasets and Python helpers for Xiehanzi sentence fields.
- **mp3-ogg.sh** – Bash wrapper turning every `.mp3` in the dir into `.ogg` via ffmpeg libvorbis.

## `scripts/daily-impd/`

Daily Immersion workflow.
- `immersion-daily.sh` – Picks the day's playlist, uses `yt-dlp` to download its first unprocessed video, runs `impd add --recent` and `impd archive`.
- `daily-impd/config.*` – Key/value settings; required keys: `destination`, `japanese_playlist_id`, `chinese_playlist_id`.
- Services: `config.py` (validates config), `playlist_history.py` (tracks downloaded IDs).
- Needs: Python 3, `yt-dlp`, `impd` command.

Run: `bash "scripts/daily-impd/immersion-daily.sh"`

## `scripts/generate-subs/`

Subtitle pipeline (independent of the daily workflow).
- Transcribes a local video, pads SRT timings, translates into English via OpenRouter (`elevate`).
- Reads `subtitle.config.example`, set `YOUR_OPENROUTER_API_KEY`.
- Individual helpers: `subtitle_padding.py`, `subtitle_translate.py`.

Requirements: Python 3, `elevate` CLI, OpenRouter API key.

Each subdirectory has its own README with full configuration and usage details.
