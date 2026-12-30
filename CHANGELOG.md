# Changelog

All notable changes to **vido** are documented in this file.

## 1.0.22-beta (2026-12-30)

### Recordings Player & Smooth Frigate Streaming
- **Direct HLS VOD streaming for Frigate:** Recordings stream directly via Frigate's HLS VOD playlist (`/vod/<camera>/start/<start>/end/<end>/master.m3u8`) with authentication headers and automatic fallback to MP4 Range streaming.
- **YouTube-style playback controls:** Added clickable playback speed cycling (`1x`, `2x`, `3x`, `4x`) with automatic audio muting at `3x` and `4x`, a mute/unmute toggle, a live scrubbing timestamp bubble, and double-tap left/right seeking (`-10s` / `+10s`).
- **Grouped Frigate timeline (`/api/review`):** Frigate recordings load from `/api/review` (with automatic `404` fallback to `/api/events` for older Frigate versions) to prevent fragmented duplicate clips.
- **Fixed unexpected jumps back to Live View:** Background AI motion wake events no longer interrupt active recording playback (genuine incoming doorbell rings still take priority).
- **Preserved scroll position:** Reopening the Frigate recordings list after watching a clip keeps your exact scroll position.

### Unified Recordings Header, Filters, Favorites & Localization
- **Consistent layout across Local, Frigate, and SD card:** All recording sources now share the same clean top bar with a calendar date picker icon, a batch-delete dialog (with **Keep favorites** and 2-step confirmation where supported), and a single horizontal category chip bar.
- **Favorites across all sources:** Star important recordings under **Favorites** on Local, Frigate (backed by Frigate event retain + local bookmarks), and SD card.
- **Frigate Animals & Motion filters:** Added **Animals** and **Motion** filter chips to Frigate, plus exact local-timezone `after`/`before` date queries (`limit=200`).
- **Reliable pull-to-refresh:** Removed the fixed refresh button and enabled swipe-to-refresh across Local, Frigate, and SD card (including empty and error states).
- **Full 12-language localization:** Localized all source tabs, category chips, dialogs, and SD card messages across all 12 supported languages.
