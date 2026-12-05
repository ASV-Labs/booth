# Privacy

Booth plays your own YouTube and YouTube Music library on your Mac. It has no server of its own. Nothing Booth does goes to ASV Labs.

## Signing in

There are two ways to add an account.

- **Sign in inside Booth.** You sign in on Google's own page in a Booth window. When the sign-in finishes, Booth saves the session and closes the page.
- **Use a browser that is already signed in.** Booth can read the YouTube login from Chrome, Brave, Edge, or Arc. macOS asks you before Booth may unlock that browser's cookie key. Booth copies the browser's cookie file to a temporary folder, reads only the cookies for `youtube.com` and `google.com` (YouTube's sign-in uses Google cookies), and deletes the copy right away. Booth does not read other sites' cookies, passwords, history, or bookmarks.

## What stays on this Mac

- **Keychain:** the session cookies for each account you add. Remove an account in Settings and its Keychain entry is deleted.
- **`~/Library/Application Support/Booth/`:** the account list (name, the YouTube client settings Booth needs to make requests, no cookies), the queue, volume, shuffle, repeat, and the widget position.
- **Preferences:** the last release Booth notified you about, so the same release does not notify twice.

Booth does not keep a browser window open while music plays, and it does not save songs as files.

## On the network

- **YouTube and YouTube Music** (`youtube.com`, `music.youtube.com`, and the Google video servers they send audio from). Booth asks them for your library and for an audio stream, with your saved session. YouTube receives the normal request details for those calls.
- **Audio resolver.** Booth ships yt-dlp and QuickJS inside the app. They run on this Mac and talk only to YouTube. For a song that needs your account, Booth hands yt-dlp your session in a temporary file that only your user can read, and deletes it when the request ends. Booth does not download code at play time.
- **Update check.** On launch, and every six hours, Booth asks `https://api.github.com/repos/ASV-Labs/booth/releases/latest` whether a newer public release exists. The request uses HTTPS and sends the app name and installed version as the User-Agent. It does not include an account, a cookie, a library title, or a playback history.

If a newer release exists, Booth posts one notification. Opening it, or choosing **Download**, opens that release's page on `github.com`. Booth does not download or install the update itself. A failed check stays quiet unless you choose **Check for Updates**.

## What this repository does not include

This repository does not contain account files, cookies, or a library export. Do not open an issue that includes them.
