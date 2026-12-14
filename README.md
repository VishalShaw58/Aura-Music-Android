<div align="center">

<img src="docs/aura/icon.svg" width="104" alt="Aura Music wave logo" />

# Aura Music

A music player for Android with synced lyrics, artwork-inspired backgrounds and a floating mini-player.

[![Android build](https://github.com/VishalShaw58/Aura-Music-Android/actions/workflows/aura-android.yml/badge.svg?branch=aura-android)](https://github.com/VishalShaw58/Aura-Music-Android/actions?query=branch%3Aaura-android)
![Android 8.0 and above](https://img.shields.io/badge/Android-8.0%2B-ff947c)
[![GPL v3](https://img.shields.io/badge/License-GPLv3-474252)](LICENSE)

[**Download Android APK (ZIP)**](https://github.com/VishalShaw58/Aura-Music-Android/actions/runs/49332045967/artifacts/16779497589) · [Build and tests](https://github.com/VishalShaw58/Aura-Music-Android/actions/runs/49332045967) · [Matching source](https://github.com/VishalShaw58/Aura-Music-Android/tree/4e5f512aacec69a8acec8b3fe4812cc52827c74c)

</div>

## Listen with Aura

<img align="right" src="docs/aura/home.png" width="210" alt="Aura Music Home on an Android 15 emulator with Top Picks and floating navigation" />

- **Home** opens without a setup form. Browse music and podcasts or sign in to YouTube Music for personal recommendations.
- **Now Playing** takes its colours from the cover art. The background drifts during playback and the cover shrinks when paused.
- **Lyrics** follow the current line when timed lyrics are available.
- **Library** shows albums and playlists in a two-column grid on phones. Gradient covers fill in for missing artwork.
- **Mini-player** keeps playback controls within reach as you browse. Glass effects are enabled on supported devices.

<br clear="right" />

## Install the test build

1. Sign in to GitHub and download the ZIP above.
2. Extract `Aura-Music-debug.apk` and open it on an Android 8.0 or newer device.
3. Follow Android’s installation prompts. Aura Music installs separately from BitChord.

This is a debug build. The linked build passed unit tests and launch and resume checks on an Android 15 emulator. Physical-device playback has not been verified.

GitHub artifacts expire. If the download has expired, open the [branch builds](https://github.com/VishalShaw58/Aura-Music-Android/actions?query=branch%3Aaura-android) and look for **Aura-Music-debug** under Artifacts in a successful Aura Android run.

## Build from source

Use JDK 17 and Android SDK 37. From a terminal with the Android SDK configured, run

```sh
git clone --branch aura-android https://github.com/VishalShaw58/Aura-Music-Android.git
cd Aura-Music-Android
./gradlew :app:assembleProdDebug :app:testProdDebugUnitTest
```

On Windows, use `gradlew.bat`. The APKs are written to `app/build/outputs/apk/prod/debug/`.

## Developer

**Vishal Shaw** · [Website](https://vishalshaw0.netlify.app/) · [Instagram](https://www.instagram.com/vs_vishal_91/) · [Email](mailto:vishalshaw874@gmail.com)

## Credits and licence

Aura Music is a fork of [BitChord](https://github.com/kushagrasinghx/BitChord) by [kushagrasinghx](https://github.com/kushagrasinghx) and [contributors](https://github.com/kushagrasinghx/BitChord/graphs/contributors). See the [original project documentation](https://github.com/kushagrasinghx/BitChord/blob/84e796cd9145d7e4f3ded092b40fcdda0d31b5b2/README.md) for upstream acknowledgements.

Vishal Shaw’s fork introduced the Aura identity, Android interface changes, update handling and emulator checks on 14 December 2026. The project is distributed under the [GNU General Public License v3.0](LICENSE), without warranty.

Aura Music is an independent client. It does not host music and is not affiliated with YouTube or Google.
