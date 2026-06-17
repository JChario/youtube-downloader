# CLAUDE.md

## Purpose
A simple command-line tool to download YouTube playlists as high-quality MP3 files with embedded metadata and thumbnail album art. Supports downloading, verifying playlist completion, and updating metadata on existing files.

## Tech Stack
- Python 3
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) for fetching/downloading
- FFmpeg for audio extraction (MP3), metadata, and thumbnail embedding

## Run
- Install deps: `pip install yt-dlp` and `winget install Gyan.FFmpeg`
- Run: `python playlist_downloader.py`, or double-click `download.bat` (Windows)
- A prebuilt standalone Windows executable is also distributed via GitHub Releases.

Interactive menu: `[D]` download, `[V]` verify, `[M]` update metadata, `[Q]` quit. Paste a playlist URL when prompted. Files are saved to a folder named after the playlist.

## Key Files
- `playlist_downloader.py` — entire application (CLI menu, download/verify/metadata logic, progress display)
- `download.bat` — Windows launcher wrapper
- `README.md` — user-facing docs
- `downloaded.txt` — yt-dlp download archive (created at runtime; tracks completed items)
- `cookies.txt` — optional, place at repo root for YouTube authentication when requests are blocked

## Notes
- ANSI escape codes are used for an in-place progress display; enabled on Windows via `os.system('')`.
- Output template: `<playlist_title>/<playlist_index> - <title>.mp3`.
