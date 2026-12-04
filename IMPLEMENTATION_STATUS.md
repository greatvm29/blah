# Implementation status — MusicConverter Android

This archive is an incremental implementation of the supplied Poweramp-style product specification.
It is **not yet a complete functional replacement**. Features are marked according to the code currently present,
not merely because they appear in the specification.

## Included in this build

### Working foundation
- Jetpack Compose application with a consistent dark Crate design system.
- Converter workflow and output integration.
- Media3 playback service and media-session integration.
- Now Playing screen, mini-player, playback controls and queue presentation.
- Local MediaStore music library.
- Library search and rescan.
- Songs and Crate-output views.
- Album, artist and folder grouping with drill-down and play-all.
- User playlists with create, delete, add/remove tracks and playback.
- Graphic EQ/DSP screen backed by Android audio effects where available.
- Conversion and playback notifications.
- MP3 metadata, artwork and lyrics processing.

### Reliability changes in this update
- Added Android 15 `dataSync` foreground-service timeout handling. The conversion is cancelled and the foreground service is stopped when Android signals that its execution budget has expired.
- Expanded Library navigation to Songs, Albums, Artists, Folders, Crate and Playlists. These destinations use the same colour, typography, spacing and component system as the existing screens.

## Not yet implemented or not yet verified

The supplied specification is substantially broader than the current application. In particular, this archive does not claim completion of:
- Full Poweramp-level visual parity verified against reference screenshots.
- Album/artist detail metadata pages beyond grouped track drill-down.
- SAF folder permission management and full directory navigation.
- Persistent/reorderable queue and full playlist import/export (M3U/M3U8).
- Tag editing and comprehensive metadata management.
- Parametric EQ, measured DSP response, limiter, ReplayGain, crossfade and gapless guarantees.
- Persisted deep settings hierarchy and per-output profiles.
- Accurate hardware output diagnostics, exclusive USB audio, verified Hi-Res, DSD or bit-perfect playback.
- Android Auto, home-screen widgets, Chromecast and advanced visualisers.
- Broad physical-device and hardware acceptance testing.

Unsupported capabilities should remain unadvertised until implemented and tested on real devices.

## Verification performed for this archive
Run from the project root:

```bash
bash tests/run_all.sh
```

Latest results:
- Kotlin structural static checker: 0 errors, 0 warnings across 30 Kotlin + 8 Java source files.
- Java core tests: 298 passed, 0 failed.
- MP3 integration tests: 43 passed, 0 failed.

These checks do **not** replace a Kotlin compiler, Android Gradle build, APK installation or physical-device testing.
The archive does not include an Android SDK or Gradle wrapper, so a successful APK build has not been established here.
Use the included GitHub Actions workflow or Android Studio with Android SDK 35 to run `assembleDebug`.

## Recommended next implementation phases
1. Complete P0 library workflows: SAF folder tree, detail pages, queue persistence/reordering, playlist import/export, ratings/history and tag editing.
2. Complete P0/P1 playback and DSP correctness: verify EQ filters, add parametric controls, limiter/headroom, ReplayGain and transition tests.
3. Complete settings and integrations: DataStore-backed settings, widgets, Android Auto, Bluetooth route testing and audio diagnostics.
4. Pursue specialist USB/Hi-Res/DSD features only with measurable device-specific evidence.
