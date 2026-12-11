# Tesla Audio & Surround Diagnostics

A lightweight single-page web diagnostic tool for checking what audio channels and surround/Dolby codecs a Tesla in-car browser exposes.

## Live Page

Open `https://saadnajmi.github.io/tesla-audio-test/` in your Tesla's browser and tap **Run Diagnostics**.

## What It Checks

- **Web Audio `maxChannelCount`**: Whether the browser exposes more than 2 channels (stereo) to web apps.
- **Codec Support**: Checks `MediaCapabilities`, `MediaSource`, and `<audio>` support for Dolby Atmos (E-AC-3 JOC), Dolby Digital Plus (E-AC-3), AC-3, AC-4, Opus 5.1, AAC 5.1, and FLAC 5.1.
- **Channel Sweep**: Plays a sequential tone to each exposed channel (`0..maxChannelCount-1`).
