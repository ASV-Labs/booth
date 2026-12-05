# Changelog

## 1.0.2

- Playback works on a Mac without Node. Booth now ships QuickJS-NG v0.18.0 to run the script YouTube requires before it serves audio.
- yt-dlp updated to 2026.11.23. Booth uses only its own copy, never one installed elsewhere on the Mac.
- Booth no longer downloads solver code from GitHub when it plays a song.
- The app icon has a transparent background and the standard macOS size, so it no longer shows white corners in the Dock.
- The widget steps both ways between Small, Compact, and Card with its own buttons. Card can shrink to Compact, and Compact can expand to Card.

## 1.0.1

- Booth checks the public GitHub release on launch and every six hours. A newer release posts one notification and adds Download to the menu and to Settings.
- The check sends no account or library data. Booth does not download or install the update by itself.
- The disk image is signed with Developer ID, notarized by Apple, and stapled.

## 1.0.0

- First public disk image for Apple silicon on macOS 15 or later.
- Signed with Developer ID, notarized by Apple, and stapled.
