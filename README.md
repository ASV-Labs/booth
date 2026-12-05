<p align="center">
  <img src="docs/images/icon.png" width="96" alt="Booth app icon">
</p>

<p align="center">
  <a href="https://github.com/ASV-Labs/booth/releases/latest"><img src="https://img.shields.io/github/v/release/ASV-Labs/booth?label=download&color=E0A100" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B-black?logo=apple" alt="macOS 15 or later">
  <img src="https://img.shields.io/badge/Apple%20silicon-arm64-black" alt="Apple silicon">
  <img src="https://img.shields.io/badge/notarized-Apple-black" alt="Notarized by Apple">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey" alt="All rights reserved"></a>
</p>

<h3 align="center">Your YouTube Music library, on the desktop.</h3>

<p align="center">
  A native Mac player for the account you already have.<br>
  Sign in once. Booth keeps that session in the Keychain, then plays in its window and in a desktop widget.
</p>

<p align="center">
  <a href="https://github.com/ASV-Labs/booth/releases/latest"><b>Download the latest release</b></a>
  &nbsp;·&nbsp;
  <a href="#install">Install</a>
  &nbsp;·&nbsp;
  <a href="#what-it-does">Features</a>
  &nbsp;·&nbsp;
  <a href="#privacy">Privacy</a>
</p>

Built by Charles Bonetti. Published by ASV Labs. Signed with Developer ID, notarized by Apple, and stapled so Gatekeeper accepts it.

Booth 1.0.1 posts a notification when a newer release is published. It does not install the update by itself.

<p align="center">
  <img src="docs/images/widget.png" alt="Booth desktop widget, with playback controls and a progress bar">
</p>

<p align="center"><sub>The desktop widget, from the real app.</sub></p>

## What it does

| | |
|---|---|
| **Sign in once** | YouTube or YouTube Music inside Booth, or a login already in Chrome, Brave, Edge, or Arc. macOS asks before Booth reads that browser. |
| **Your library** | Songs, playlists, and albums from that account. |
| **Two places to play** | The Booth window, and a desktop widget you can show, hide, and resize. The sign-in page closes after the account is saved. |
| **The usual controls** | Play, skip, volume, shuffle, and repeat. The Mac media keys and Control Center drive the same player. |
| **Stays on this Mac** | Queue, volume, shuffle, repeat, and the widget position are saved on this computer. |

## Install

Apple silicon. macOS 15 or later.

1. Download `Booth-1.0.1-arm64.dmg` from the [latest release](https://github.com/ASV-Labs/booth/releases/latest).
2. Check the file. The same digest is in [CHECKSUMS.txt](CHECKSUMS.txt):

   ```sh
   echo "7d66691991f06aed430fa4005bae767bed0ee9628a6371468dc76980559d3eba  Booth-1.0.1-arm64.dmg" | shasum -a 256 -c -
   ```

3. Open the disk image and drag **Booth** to **Applications**.
4. Open **Booth**. Leave Gatekeeper on. This build is signed with Developer ID Application: CHARLES B BONETTI (6KZQK3A2B3), notarized by Apple, and stapled.

The disk image and the app inside it both verify as Notarized Developer ID. The app is signed with the hardened runtime.

## Updates

On launch, and every six hours, Booth asks GitHub whether a newer public release exists. When one does, Booth posts one notification and adds **Download** to the menu and to Settings. The check sends the installed version and nothing about the account or the library.

Open the release page, download the next disk image, and drag it to Applications. Booth does not replace itself.

**Check for Updates** in the menu runs the same check immediately.

## Privacy

Sessions stay in the Keychain. Library and playback requests go to YouTube and YouTube Music. The update check goes to the public GitHub releases API. Details are in [PRIVACY.md](PRIVACY.md).

Do not open an issue that includes cookies, an account export, or a library file. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Credit

Booth is not open source. This repository publishes the official disk image and these notes. The source is not here.

Copyright stays with Charles Bonetti and ASV Labs. You may install the official disk image on computers you own, for your own use. You may not redistribute Booth, modify it, or take the credit for it. Read [LICENSE](LICENSE).

yt-dlp 2026.08.19 is bundled as the audio resolver and keeps the Unlicense. That license applies to yt-dlp only. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Release notes

[CHANGELOG.md](CHANGELOG.md)

© 2026 Charles Bonetti, ASV Labs.
