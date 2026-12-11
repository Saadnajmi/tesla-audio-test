# Tesla Model S Dashboard — Apple Music & Audio Diagnostics

A lightweight single-page dashboard for the Tesla Model S touchscreen browser.

## Live Page

Open `https://saadnajmi.github.io/tesla-audio-test/` in your Model S browser.

## Features

- **Apple Music Quick Embed**: Paste any `music.apple.com` playlist, album, or song link to play immediately (includes preset playlists and remembers your last URL).
- **Apple Music Full Control (MusicKit JS)**: Optional full search, playback, and transport controls using an Apple MusicKit Developer Token (stored only in your browser's `localStorage`).
- **Audio & Surround Diagnostics**: Checks `AudioContext.destination.maxChannelCount`, sample rate, surround/Dolby codec support, and runs a channel tone sweep.
