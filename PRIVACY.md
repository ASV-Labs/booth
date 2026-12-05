# Privacy

Booth 1.0.0 plays your own YouTube and YouTube Music library on your Mac.

## On this Mac

- Sign-in sessions stay in the Keychain. Booth can save an account you sign into inside the app. It can also read a YouTube login already in Chrome, Brave, Edge, or Arc. macOS asks before Booth reads that browser key.
- Playback state, queue, and widget position are stored under `~/Library/Application Support/Booth/`.
- Booth does not keep a browser window open while music plays.

## On the network

The Booth 1.0.0 binary contains network addresses only for YouTube and YouTube Music (`youtube.com` and `music.youtube.com`). Playback asks those services for your library and for an audio stream. yt-dlp, which Booth ships as its audio resolver, talks to the same services.

YouTube receives the normal request metadata for those calls, including the session you saved.

## What this repository does not include

This repository does not contain account files, cookies, or a library export. Do not open an issue that includes them.
