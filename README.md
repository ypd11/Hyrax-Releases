# Hyrax release metadata

This public repository contains update metadata and published Android APK releases for Hyrax.

## Update manifest

The app reads:

`https://raw.githubusercontent.com/ypd11/Hyrax-Releases/main/update.json`

The manifest currently records the app's baseline version. When the first signed release APK is ready, update its version, version code, date, and changelog to the new release. It uses this format:

```json
{
  "version": "1.0.1",
  "versionCode": 2,
  "date": "2026-12-29",
  "changelog": [
    "Describe the release changes here"
  ],
  "downloadUrl": "https://github.com/ypd11/Hyrax-Releases/releases/latest/download/Hyrax.apk"
}
```

- `versionCode` is the authoritative update comparison value and must increase with every release.
- `version` is the user-facing version name.
- `date` uses ISO 8601 format (`YYYY-MM-DD`).
- `changelog` is an array of release-note strings.
- `downloadUrl` points to the APK asset attached to the corresponding GitHub Release.

## Publishing a release

1. Build and sign the APK with the same release keystore used for every previous Hyrax release.
2. Create a GitHub Release and attach the APK with the exact asset name `Hyrax.apk`.
3. Update `update.json` with the new version, version code, date, changelog, and download URL.

Never publish an APK signed with a different key from the installed app: Android will reject it as an update.

## App policies

- [Privacy Policy](PRIVACY.md)
- [Terms of Use](TERMS.md)

These documents describe Hyrax's local music library, internet radio, podcast discovery and playback, downloads, and optional online metadata services.

## Rate Hyrax and send feedback

Users can [rate Hyrax, share feedback, suggest features, or report bugs](FEEDBACK.md). Feedback is submitted through GitHub Issues and requires a GitHub account.
