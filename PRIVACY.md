# Privacy

Booth plays your own YouTube and YouTube Music library on your Mac.

## On this Mac

- Sign-in sessions stay in the Keychain. Booth can save an account you sign into inside the app. It can also read a YouTube login already in Chrome, Brave, Edge, or Arc. macOS asks before Booth reads that browser.
- Playback state, queue, and widget position are stored under `~/Library/Application Support/Booth/`.
- Booth does not keep a browser window open while music plays.
- The last version Booth notified you about is stored in preferences on this Mac, so the same release does not notify twice.

## On the network

Playback asks YouTube and YouTube Music (`youtube.com` and `music.youtube.com`) for your library and for an audio stream. yt-dlp, which Booth ships as its audio resolver, talks to the same services. YouTube receives the normal request metadata for those calls, including the session you saved.

## Updates

On launch, and every six hours, Booth 1.0.1 asks `https://api.github.com/repos/ASV-Labs/booth/releases/latest` whether a newer public release exists. The request uses HTTPS. The User-Agent is the app name and the installed version. The request does not include an account, a cookie, a library title, or a playback history.

If the published release is newer, Booth posts one notification. Opening that notification, or choosing Download, opens that release's page on `github.com`. Booth does not download the disk image and does not replace the installed app.

A failed check stays quiet unless you choose **Check for Updates**.

## What this repository does not include

This repository does not contain account files, cookies, or a library export. Do not open an issue that includes them.
