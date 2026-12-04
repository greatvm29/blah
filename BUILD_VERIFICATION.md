# Build verification

## Verified in this package

Run from the repository root:

```bash
bash tests/run_all.sh
```

Latest local result:

- Kotlin static checks: 0 errors, 0 warnings across 30 Kotlin and 8 Java files
- Java core tests: 298 passed, 0 failed
- MP3 integration tests: 43 passed, 0 failed

## Android APK build

The Android Gradle build is configured in `.github/workflows/build-apk.yml`. It runs on pushes to `main`/`master`, pull requests, and manual workflow dispatch. The workflow runs the tests above as blocking checks, then runs `gradle assembleDebug` and uploads the APK.

A full Android APK compilation was not executed in the packaging environment because it has no Android SDK and cannot download Gradle/Android dependencies. Therefore, the checks above are not a claim that an APK has already been built. Treat a green **Build debug APK** GitHub Actions run as the APK-build verification.
