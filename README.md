# The Word — Releases & OTA Update Feed

This repository hosts official signed APK releases and `update.json` for **The Word — Daily Scripture Sanctuary** (`studio.ai.the_word_bible.twa`).

The Android app checks this repository directly from **Profile → App Updates**.

## Publishing a New Update
1. Bump `versionCode` and `versionName` in `AndroidManifest.xml` (and build with the same keystore `the-word-release.jks`).
2. Upload the new APK as a GitHub Release tagged `vX.Y.Z`.
3. Update `update.json` on `main` with the new `versionCode`, `versionName`, `apkUrl`, `sha256`, and `releaseNotes`.
