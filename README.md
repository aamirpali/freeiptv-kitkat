# Free IPTV — Android TV

A lightweight IPTV player for Android TV boxes and smart TVs. It reads standard
M3U/M3U8 playlists, plays HLS and progressive streams, and is designed to be used
entirely with a TV remote.

![Platform](https://img.shields.io/badge/platform-Android%204.4%2B-3DDC84)
![minSdk](https://img.shields.io/badge/minSdk-19-blue)
![Language](https://img.shields.io/badge/language-Java-orange)
![Player](https://img.shields.io/badge/player-ExoPlayer%202-1E90FF)

---

## Features

- **M3U / M3U8 playlists** — loads a playlist at start-up and caches it for fast, offline-friendly
  launches; refreshes quietly in the background when the cache gets old.
- **HLS + progressive playback** — stream format is detected automatically (`.m3u8`, `.mp4`, `.ts`,
  `.mkv`, `.webm`, …).
- **Remote-first interface** — no mouse or touchscreen needed; large channel list overlay, on-screen
  channel number, group name and clock.
- **Channel switching** — next/previous with the D-pad, direct jump with the number pad.
- **Favourites** — mark channels with the MENU key; they are stored locally and highlighted in the list.
- **Resilient playback** — buffering indicator, one automatic reconnect attempt, then the next channel
  is tried when a stream is unavailable.
- **Automatic updates** — checks GitHub Releases on launch, downloads the new APK and opens the system
  installer.
- **Android TV ready** — leanback launcher entry, TV banner, landscape layout, D-pad focus handling.
- **Works on old hardware** — runs from Android 4.4 (API 19) upwards, with no native ABI dependency
  beyond `armeabi-v7a`.

## Requirements

| Item | Value |
|---|---|
| Minimum Android | 4.4 (API 19) |
| Target Android | 28 |
| Architecture | `armeabi-v7a` |
| Network | Internet connection for streams (playlist cache works offline) |
| Installation | Sideload (no Play Store build is published) |

## Installation

1. Download the latest `FreeIPTV-KitKat-v*.apk` from **Releases**.
2. Copy it to a USB drive formatted as FAT32.
3. On the TV: **Settings → Security → Unknown sources** → enable.
4. Open the file with any file manager and confirm the install.
5. The app appears on the home screen as **Free IPTV**.

After the first install, future versions are delivered by the built-in updater.

## First launch

- The playlist is downloaded and cached; if no connection is available, the last saved snapshot is
  used so the channel list still appears.
- The last watched channel resumes automatically.
- Press **OK** to open the channel list, **Up/Down** to switch channels.

## Remote controls

| Key | Action |
|---|---|
| D-pad Up / Down | Previous / next channel |
| D-pad Left / Right | Volume down / up |
| OK | Open channel list |
| Number keys | Jump to channel (e.g. `12`) |
| MENU (short press) | Add / remove favourite |
| MENU (hold 0.75 s) or INFO | Check for updates |
| Back | Close list, or exit the app |

## Playlists

The app consumes a single M3U/M3U8 playlist. The default source is a public playlist referenced by
`PLAYLIST_URL` in `MainActivity.java`; point it at your own provider's playlist to use a different
line-up. Playlists are cached for 12 hours and refreshed in the background.

The player does not host, index or provide any streams of its own.

## Automatic updates

The app compares its `versionCode` with the newest release of the repository configured in
`gradle.properties` (`updateRepo=owner/repo`):

1. `GET https://api.github.com/repos/<updateRepo>/releases/latest`
2. If the release tag maps to a higher version, the `.apk` asset is downloaded.
3. The system package installer is opened — the user confirms the update with OK.

Version tags follow the version code:

| Tag | versionCode |
|---|---|
| `v1.2` | `10200` |
| `v1.3` | `10300` |
| `v1.4.1` | `10401` |

The repository must be **public** (the app performs unauthenticated API requests), and every release
must contain an `.apk` asset.

### Publishing a release

Bump the version in `app/build.gradle` first:

```gradle
versionCode 10300
versionName "1.3-kitkat"
```

Then publish the release using any of the following:

```powershell
# Helper script (no git or GitHub CLI required; needs a token with "repo" scope)
$env:GITHUB_TOKEN = "ghp_xxxxxxxx"
.\publish-release.ps1 -Apk .\FreeIPTV-KitKat-v1.3.apk -Tag v1.3
```

- **GitHub UI** — Releases → *Draft a new release* → tag `v1.3` → attach the APK.
- **Git tag** — `git tag v1.3 && git push --tags`; the included `Release APK` workflow builds and
  publishes the release automatically.

> Sideloaded applications cannot install silently: Android always shows the system confirmation
> dialog. Downloading and launching the installer are automatic; the final confirmation is a single
> button press.

## Build

Requirements: **JDK 17**, Android SDK Platform 34 and Build Tools 34.

```bash
gradle assembleRelease
```

The APK is written to `app/build/outputs/apk/release/app-release.apk`.

Release and debug builds share the sideload key at `signing/update.keystore`, so APKs built on
different machines or in CI remain update-compatible.

### CI

`.github/workflows/release.yml` builds the release APK and attaches it to the GitHub release whenever
a `v*` tag is pushed.

## Project structure

```
FreeIPTV-KitKat/
├── app/
│   ├── build.gradle                 application config, signing, dependencies
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/freeiptv/kitkat/
│       │   ├── App.java             process-wide network/TLS configuration
│       │   ├── MainActivity.java    UI, playback, remote handling, updater
│       │   ├── PlaylistParser.java  M3U/M3U8 parser
│       │   ├── Channel.java         channel model
│       │   ├── ChannelAdapter.java  channel list adapter
│       │   └── UpdateChecker.java   GitHub release lookup + download
│       └── res/
│           ├── layout/              player and list layouts
│           ├── values/              strings, colours, theme
│           ├── drawable-nodpi/      launcher icon and TV banner
│           ├── raw/                 bundled playlist snapshot and certificates
│           └── xml/                 FileProvider paths
├── signing/update.keystore          shared sideload signing key
├── .github/workflows/               build and release automation
├── publish-release.ps1              release helper (GitHub API)
└── gradle.properties                updateRepo configuration
```

## Troubleshooting

| Symptom | Suggested check |
|---|---|
| `App not installed` | Remove an older build of the app first, or free up storage |
| `Parse error` | The APK copy is incomplete — check the file size against the release |
| No channels shown | Check the network connection; the cached snapshot is used when offline |
| Channel does not play | The stream may be offline or region-restricted — try another channel |
| Update installer does not appear | Allow "Install unknown apps" for Free IPTV in system settings |

## Disclaimer

This project is an IPTV **client**. It does not host, store, index or distribute any television
streams or media. It plays playlists supplied by the user; the default playlist is a publicly
available test playlist. Users are responsible for ensuring they have the right to access any content
they load, and for complying with the laws of their country.

The software is provided "as is", without warranty of any kind. The authors are not affiliated with
any broadcaster, service provider or playlist host.

## License

No license is granted for redistribution unless a `LICENSE` file is added to the repository.
