# Building ArtistGrid for Android

Technical notes for anyone working on the code. To just install the app, see the [README](../README.md).

## How it works

It is a [Capacitor](https://capacitorjs.com) app: the interface is plain HTML/CSS/JavaScript in [`www/`](../www), with no framework and no build step. Data comes from:

| Data | Endpoint |
| --- | --- |
| Artist list | `https://artists.artistgrid.cx/artists.csv` |
| Trackers | `https://trackerapi.artistgrid.cx/sh/<id>/` · `/sh/<id>/tab/<tab>` |
| Artist photos | `https://assets.artistgrid.cx/webp/<name>.webp` |
| Audio | pillows.su (also the old pillowcase.su), pixeldrain and Google Drive links, resolved the same way as on the site; SoundCloud through the [Widget API](https://developers.soundcloud.com/docs/api/html5-widget) |
| Fallback covers | `https://itunes.apple.com/search` · `https://api.deezer.com/search/{artist,album}` |
| Scrobbling | `https://ws.audioscrobbler.com/2.0/` (Last.fm API, signed calls) |

Requests go through Capacitor's native HTTP client (`CapacitorHttp`), so the app does not depend on CORS rules. Downloaded trackers are stored in IndexedDB for offline use. Liked songs and playlists live in `localStorage` (`library`), with each track's title, links and era cover, so they work offline.

Covers that fail to load directly are requested through `/_proxy?u=<url>`, which [`ProxyWebViewClient`](../android/app/src/main/java/cx/artistgrid/app/ProxyWebViewClient.java) serves natively (no referrer, Range requests forwarded).

Audio plays directly from its host in two `<audio>` elements, as on the site: while one plays, the other loads the next track. Only while the equalizer changes the sound does audio go through the proxy, because the Web Audio equalizer can only process same-origin audio; a track the host refuses directly is also retried through it. SoundCloud tracks play in a hidden SoundCloud widget iframe (`scAudio` in `app.js` wraps it with the same interface as an `<audio>` element); `ProxyWebViewClient` lets iframe navigations load in place instead of opening the browser.

## Builds and releases

Every push builds the Android APK and iOS app with GitHub Actions (`.github/workflows/build.yml`). Running the workflow manually with a version (e.g. `1.2.0`) also publishes a GitHub release with `ArtistGrid.apk` and `ArtistGrid.ipa` and the notes in `.github/release-notes.md`; the app's update check reads the latest release.

To sign every build with the same key (so new versions install as updates), add these repository secrets:

| Secret | Value |
| --- | --- |
| `SIGNING_KEYSTORE` | the keystore file, base64-encoded (`base64 -w0 my.keystore`) |
| `SIGNING_PASSWORD` | the keystore and key password |
| `SIGNING_ALIAS` | the key alias (defaults to `artistgrid`) |

Last.fm needs an API account ([create one](https://www.last.fm/api/account/create)). Add its key and secret as the repository secrets `LASTFM_API_KEY` and `LASTFM_API_SECRET` and every build has them built in, so users only sign in. Without them the app still works: Settings → Last.fm asks for a key and secret before signing in.

Create a keystore with `keytool -genkeypair -keystore my.keystore -alias artistgrid -keyalg RSA -keysize 2048 -validity 10000`.

## Building from source

### Android
Requirements: Node.js 18+, JDK 21, Android SDK (platform 35, build-tools 35).

```bash
npm install
npx cap sync android
cd android
./gradlew assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

### iOS
Requirements: macOS, Node.js 18+, Xcode, CocoaPods.

```bash
npm install
npx cap sync ios
cd ios/App
pod install
xcodebuild -workspace App.xcworkspace -scheme App -configuration Debug -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO clean build
```

> On Windows, Gradle can fail if the project sits in a very long path. If that happens, move it to a short folder such as `C:\dev\artistgrid-android`.

To try the interface in a browser during development:

```bash
python -m http.server 8765 -d www
```
