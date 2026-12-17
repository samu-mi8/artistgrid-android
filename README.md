# ArtistGrid for Android

The **official** Android app for [ArtistGrid](https://artistgrid.cx), the collection of unreleased music trackers.
Browse artists, explore trackers era by era and listen to tracks right from your phone, with an interface built for mobile.

> Data comes from ArtistGrid's APIs. The trackers belong to their respective authors, who are credited in the app.

## Features

- **Artist grid**: 580+ artists with photos and instant search.
- **Bottom navigation**: a floating tab bar (Artists, Top, Updated, Favorites) within thumb reach, with a mini-player above it. In Settings you can reorder its sections, hide the ones you don't use and choose the one the app opens on.
- **Two styles**: the **Liquid Glass** look or **Material You** (flat tinted surfaces, Android-style controls), with hand-picked accent gradients or your wallpaper colors on Android 12+.
- **Translated descriptions**: era descriptions and track notes are translated into the app language on the device; one tap shows the original.
- **Language**: the interface follows the phone's language (English, Italiano, Español, Français, Deutsch, Português; English is the fallback), or can be picked in Settings.
- **Settings**: 5-band equalizer with presets, autoplay and playback speed, compact grid, reduced animations, offline cache and update checks.
- **Sticky header**: the title and search stay visible while scrolling artists; on an artist page the photo, name, search, filter menu and tracker sections stay pinned too.
- **Cover lookup**: missing or broken covers and artist photos are looked up on Apple Music (iTunes Search API) and Deezer, accepting only results whose artist name matches.
- **Full trackers**: every tab (Unreleased, Released, Recent, Best Of, Stems…), with eras, cover art, descriptions and stats.
- **Track details**: quality, available length, leak date, credits, notes and links.
- **Track search**: search the whole tracker by title, notes or era, with *Playable*, *Full* and *Snippet* filters.
- **Built-in player**: a mini-player above the tab bar that opens a full-screen player with cover, seek bar, shuffle, repeat, playback speed, queue and audio output picker (Bluetooth, headphones, speaker). Tracks stream straight from their host and the next one loads while the current one plays, so it starts at once.
- **SoundCloud**: SoundCloud tracks play in the app too, through SoundCloud's official embedded player.
- **Background playback**: music keeps playing with the screen off, with the album cover and controls in the notification, on the lock screen and on headsets.
- **Light and dark theme**: switch with the button next to the title, or follow the system in Settings.
- **Favorites**: save the artists you follow.
- **Hidden artists**: long-press an artist (or tap ⋯ on their page) to hide them from the grid and the search; Settings lists them to bring them back.
- **Liked songs**: the ♥ in the player (or a track's menu) saves the track itself to *Liked songs*, separately from your favorite artists.
- **Playlists**: create, rename and delete your own playlists from the Favorites tab, add tracks from the player (+) or by long-pressing a track, then play them in order or shuffled. A track's menu also has *Play next*. Each playlist can have a cover: a picture from your phone, one of its album covers, or the automatic mosaic.
- **Last.fm**: connect your account in Settings to scrobble what you listen to (after half the track or 4 minutes), show what's playing now and love your liked songs. Scrobbles made offline are sent later; the password is never saved. Emoji that trackers put in titles are left out of scrobbles (can be turned off).
- **Emoji in titles**: trackers mark tracks with emoji (⭐, 🏆…); a switch in Settings → Appearance hides them from the track titles.
- **Sharp covers**: the player, lock screen and media controls ask for the high-resolution version of the cover (Apple Music, Deezer, Google, Imgur, Spotify, Last.fm images) and fall back to the original when there isn't one.
- **Offline use**: trackers you have already opened stay available without a connection, and a copy of the artist list ships with the app.
- **External links**: artists with their own tracker site (e.g. Frank Ocean) open in the browser.

## Installation

1. Download `ArtistGrid.apk` from the [Releases](../../releases) page.
2. Open it on your phone and allow installation from unknown sources.

Requires Android 6.0 or later.

New versions are announced in the app (Settings → Updates) and install over the previous one, keeping your favorites.

## For developers

How the app works, how to build it from source and how releases are published: see [docs/BUILDING.md](docs/BUILDING.md).

## Known limitations

- Only pillows.su, pixeldrain, Google Drive and SoundCloud links play in the app; other links open externally.
- The equalizer and playback speed don't apply to SoundCloud tracks, which play in SoundCloud's own player.
- The published APK is a debug build, not signed for the Play Store.

## License

Code released under the [MIT](LICENSE) license. Data and images belong to ArtistGrid and the tracker curators.
