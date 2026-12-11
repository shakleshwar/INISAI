# INISAI vX.Y.Z

> Maintainer template: replace every bracketed item and remove this line before publishing.

**Release date:** [Day Month Year]  
**Android version code:** [Number]

## What's new

- [Describe the most useful change in plain language.]
- [Describe another user-visible improvement.]

## Improvements and fixes

- [Describe a specific fix and what it improves.]

## Known issues

- [List known issues, or write "None reported for this release."]

## Downloads

| Platform | File | Notes |
| --- | --- | --- |
| Android | `INISAI-android-[versionCode].apk` | Signed release build; use the same signing key as earlier versions. |

## Install or update

Download the Android APK from **Assets** below and open it on your phone. Existing users can also check **Settings → App updates** in INISAI. Android will confirm the installation. Keep the same package ID and signing key for updates so existing app data remains available.

## Release checklist

- [ ] Increase Android `versionCode` and set `versionName` to `X.Y.Z`.
- [ ] Build and sign the release APK with the established signing key.
- [ ] Name the APK `INISAI-android-[versionCode].apk`.
- [ ] Create tag `vX.Y.Z` on the public releases repository.
- [ ] Attach one installable Android APK to the GitHub Release.
- [ ] Publish as the latest stable release, then check an older installed app detects the update.

Do not attach debug builds, signing keys, source archives from the private project, or files containing credentials.
