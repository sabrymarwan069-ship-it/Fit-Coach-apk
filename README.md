# Fit-Coach-apk

Public release files for the Fit Coach Android app. The app and the website read `app-release.json` from this repository and download `FitCoach.apk` from the latest GitHub Release.

## Publish a new version

1. Build the APK in Expo (EAS `preview` profile) and copy the direct `.apk` link from the finished build page.
2. Open **Actions → Publish APK → Run workflow** and enter the APK link, the app version (for example `2.64.4`) and the Android versionCode of that build.
3. The workflow checks the file, creates the Release with `FitCoach.apk`, and then updates `app-release.json` (with an MD5 checksum). Installed apps see the update only after the manifest is updated.

The versionCode must be higher than the previous release, and the app must keep the same application ID and signing key, otherwise Android refuses to install it over the existing app.
