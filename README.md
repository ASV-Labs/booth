# Booth

Booth is a Mac app for playing your YouTube and YouTube Music library. You sign in once. Booth keeps that session in the Keychain, then plays in its window and in a desktop widget.

**Booth 1.0.0 (1)** · Apple silicon · macOS 15 or later

[Download Booth-1.0.0-arm64.dmg](https://github.com/ASV-Labs/booth/releases/download/v1.0.0/Booth-1.0.0-arm64.dmg)

Built by Charles Bonetti. Published by ASV Labs.

## Install

1. Download the disk image from [the v1.0.0 release](https://github.com/ASV-Labs/booth/releases/tag/v1.0.0).
2. Check the file:

   ```sh
   shasum -a 256 -c CHECKSUMS.txt
   ```

3. Open the disk image and drag **Booth** to **Applications**.
4. This build is signed with Developer ID Application: CHARLES B BONETTI (6KZQK3A2B3). It is not notarized, so a normal double-click can be blocked. Control-click **Booth**, choose **Open**, then choose **Open**. Leave Gatekeeper on. If macOS still blocks it, allow Booth in **System Settings → Privacy & Security**.

The app inside the disk image verifies as that Developer ID signature. This Mac did not have the signing key available, so the disk image file itself is not separately signed and the app is not notarized.

## What Booth does

- Sign in with YouTube or YouTube Music, or use a login already in Chrome, Brave, Edge, or Arc. macOS asks before Booth reads that browser.
- Browse songs, playlists, and albums from that account.
- Play in the Booth window and in a desktop widget. The sign-in page closes after the account is saved.
- Keep the queue, volume, shuffle, repeat, and widget position on this Mac.

## Credit

Booth is not open source. The source is not in this repository. Copyright stays with Charles Bonetti and ASV Labs. You may install the official disk image for your own use. You may not redistribute Booth or take the credit for it. Read [LICENSE](LICENSE).

yt-dlp 2026.08.19 is bundled as the audio resolver and keeps the Unlicense. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Privacy

Sessions stay in the Keychain. Library and playback requests go to YouTube and YouTube Music. Details are in [PRIVACY.md](PRIVACY.md).

© 2026 Charles Bonetti, ASV Labs.
