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

<p align="center">
  <img src="docs/images/library.png" width="860" alt="The Booth library window playing a playlist">
</p>

<p align="center">
  <img src="docs/images/widget.png" width="580" alt="The compact desktop widget, with volume, transport, scrub, repeat, library, expand and shrink controls">
</p>

<p align="center">
  <img src="docs/images/widget-card.png" width="640" alt="The card desktop widget, with artwork, large transport buttons, scrub bar, library and shrink controls">
</p>

<p align="center">
  <img src="docs/images/settings.png" width="520" alt="Booth Settings: widget style, update check, and accounts">
</p>

<p align="center"><sub>Screenshots of the real app, Booth 1.0.2.</sub></p>

## What it does

| | |
|---|---|
| **Sign in once** | YouTube or YouTube Music inside Booth, or a login already in Chrome, Brave, Edge, or Arc. macOS asks before Booth reads that browser. |
| **Your library** | Songs, playlists, and albums from that account. |
| **Two places to play** | The Booth window, and a desktop widget in three sizes: Small, Compact, and Card. Switch with the widget's buttons, its right-click menu, or Settings. |
| **The usual controls** | Play, skip, volume, shuffle, and repeat. The Mac media keys and Control Center drive the same player. |
| **Stays on this Mac** | Queue, volume, shuffle, repeat, and the widget position are saved on this computer. |

## Install

Apple silicon. macOS 15 or later.

1. Download the `.dmg` from the [latest release](https://github.com/ASV-Labs/booth/releases/latest).
2. Check the file against [CHECKSUMS.txt](CHECKSUMS.txt). In the folder you downloaded it to:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/ASV-Labs/booth/main/CHECKSUMS.txt | shasum -a 256 -c --ignore-missing
   ```

3. Open the disk image and drag **Booth** to **Applications**.
4. Open **Booth**. Leave Gatekeeper on. Every build is signed with Developer ID Application: CHARLES B BONETTI (6KZQK3A2B3), notarized by Apple, and stapled.

Nothing else needs to be installed. Booth ships its own audio resolver.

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

Booth bundles yt-dlp (The Unlicense) and QuickJS-NG (MIT) as its audio resolver. Those licenses apply to those programs only. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Release notes

[CHANGELOG.md](CHANGELOG.md)

© 2026 Charles Bonetti, ASV Labs.
