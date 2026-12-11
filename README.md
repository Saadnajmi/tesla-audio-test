# Tesla Model S Dashboard — Apple Music, Lossless & Quality Comparator

A lightweight single-page dashboard for the Tesla Model S touchscreen browser.

## Live Page

Open `https://saadnajmi.github.io/tesla-audio-test/` in your Model S browser.

## Features

- **Apple Music**: Quick embed player for any `music.apple.com` playlist/album/song URL, plus optional **MusicKit JS** full search and transport controls.
- **Lossless & Quality Level Comparator**:
  - Real-time A/B switcher comparing **Lossless 48 kHz**, **Bluetooth AAC (~256 kbps)**, **Tesla In-Car (~128 kbps)**, and **Low Bitrate (~64 kbps)** with a live frequency spectrum analyzer.
  - Built-in **48 kHz reference track** + **Blind A/B Test** (Lossless vs. 128 kbps).
  - **Lossless Stream / FLAC Player** for streaming 48 kHz FLAC/Opus/WAV from a Mac (`BlackHole` + `ffmpeg`) or self-hosted server (Plex, Jellyfin, Navidrome).
- **Audio & Surround Diagnostics**: Checks `AudioContext.destination.maxChannelCount`, sample rate, surround/Dolby codec support, and runs a channel tone sweep.
