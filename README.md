# NovaX Music

A lightweight installable PWA music hub for Android, with a Miku-cyan / RGB / dark interface.

## Included
- YouTube video and playlist embeds
- Spotify track, album, playlist, artist, show and episode embeds
- Search shortcuts that open official YouTube Music / Spotify search
- Local favourites saved in browser storage
- PWA manifest and service worker for install/offline app shell

## Install on Android
1. Host the contents of this folder on an HTTPS website. PWA installation requires HTTPS (or localhost for development).
2. On the Huawei phone, open the HTTPS address in Chrome.
3. Open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.

You can host the folder using GitHub Pages, Cloudflare Pages, or another static HTTPS host.

## Streaming notes
- YouTube and Spotify provide the actual playback through their embedded players.
- Some Spotify content requires sign-in and/or Premium; availability and playback controls are determined by Spotify.
- YouTube may restrict embedding for some videos. Open the official platform if an embed is blocked.
- This app does not download, proxy, or bypass restrictions on either service.
- This is an independent fan-made interface, not affiliated with YouTube, Spotify, or Crypton Future Media.

## Development
Serve this folder over HTTPS or localhost. No build step or API key is required.
