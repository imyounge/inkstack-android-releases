# Android update feed

This directory documents the GitHub Pages layout used by the in-app updater.

The source repository is private; the built artifacts are published to the public read-only
release repository `imyounge/inkstack-android-releases` (`gh-pages` branch, GitHub Pages):
`https://imyounge.github.io/inkstack-android-releases/`.

On a `v*` tag push, `.github/workflows/release.yml` builds and signs the release APK, then
generates these files and publishes the stable part to `gh-pages` (the daily
`.github/workflows/nightly.yml` only updates `/android/nightly/*`, so the two channels do
not overwrite each other's directories):

- `/android/latest.json` — update manifest consumed by the app
- `/android/inkstack.apk` — signed APK (same origin as the manifest)
- `/android/nightly/latest.json`, `/android/nightly/inkstack-nightly.apk` — Nightly channel

The manifest is generated from the tag and release metadata at publish time; no APK or
generated manifest is committed to the repository.

Expected manifest fields:

```json
{
  "app": "KavitaBooks",
  "name": "墨栈 InkStack",
  "package": "io.github.imyounge.kavitabooks",
  "versionCode": 16,
  "versionName": "0.1.0",
  "apkUrl": "https://imyounge.github.io/inkstack-android-releases/android/inkstack.apk",
  "sha256": "<64 hex characters>",
  "size": 12345678,
  "notes": "Release notes",
  "updatedAt": "2026-12-17T00:00:00Z"
}
```
