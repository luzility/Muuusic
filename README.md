<p align="center"><img src=".github/assets/banner.png" alt="Muuusic"></p>

<p align="center">An ad-free YouTube Music client for Android and Linux.</p>

> [!NOTE]
> **Muuusic has ended.** 0.2.0 is the last release. The apps keep working for as long as YouTube doesn't break them, but there won't be any more updates or fixes. I might come back to it someday, but don't count on it.
>
> Thanks to everyone who used it, tested it and translated it. The code stays here under GPL-3.0, so feel free to fork it.

## Features

- No ads, no account needed
- Optional YouTube Music sign-in for your home feed, playlists and likes
- Background playback
- Synced lyrics from LRCLIB, with a full-screen view and an optional translation line
- Share lyrics as an image card
- Karaoke mode that turns down the vocals (experimental)
- Likes, history and playlists, stored on the device
- Back up and restore your library and settings
- Import YouTube / YouTube Music playlists from a link
- YouTube Music home feed with moods, and full artist pages
- Voice search and song recognition (experimental)
- Volume normalization, crossfade and an equalizer
- Skips non-music parts of music videos (SponsorBlock)
- Sleep timer
- Home screen widget and Android Auto
- On Linux: media keys and system media controls (MPRIS)
- Picks up where you left off after the app is closed
- Download songs, albums and playlists for offline listening
- Played songs are cached

## Download

Everything is on [Releases](https://github.com/luzility/Muuusic/releases). Betas are marked as pre-releases.

- **Android:** the `.apk`. Needs Android 8.0 or newer.
- **Linux:** the `.AppImage`, or the `.deb` for Debian and Ubuntu. Both update themselves from the app. The `.deb` needs `libmpv2`.

## Translations

Translations were done on Weblate. Thanks to everyone who helped.

## Building

Requires JDK 21 and the Android SDK (API 37). The desktop app also needs `libmpv` installed.

```bash
./gradlew :app:assembleRelease
```

```bash
./gradlew :desktop:run
```

## Disclaimer

Muuusic is not affiliated with YouTube or Google. It talks to YouTube's public endpoints through [NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor).

## License

[GPL-3.0](LICENSE). The bundled Roboto Flex font is under the [SIL Open Font License](licenses/RobotoFlex-OFL.txt).
