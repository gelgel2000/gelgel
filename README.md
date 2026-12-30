# Gelgel — update channel

This repository is the update channel for the Gelgel Android app (package
`com.instinct.flextracker`). The app itself is not built here; this repo only
publishes what the app reads on launch.

## How the app updates itself

On launch (and on returning to the app after 15 minutes) the app fetches:

    https://github.com/gelgel2000/gelgel/releases/latest/download/update.json

`update.json` looks like this:

```json
{
  "versionCode": 11,
  "versionName": "2.0",
  "apk": "gelgel-2.0.apk",
  "page": "page-29.zip",
  "pageVersion": 29,
  "notes": "..."
}
```

* **page / pageVersion** — the page bundle (index.html, main.js, main.css,
  assets/). If `pageVersion` is higher than the one already installed, the app
  downloads the zip, unpacks it into its own storage and serves it instead of the
  copy inside the APK. No install, no prompt. This is how page changes reach the
  phone.
* **apk / versionCode** — if `versionCode` is higher than the installed app, the
  app downloads the APK, checks that it is signed by the same key as the app
  already on the phone, and only then shows the تثبيت / بعدين bar. Tapping تثبيت
  opens the system installer.

A release is only ever read when it is the repository's **latest** release and is
not a draft or a pre-release.

## Rules that must not be broken

* The APK must be signed with the app's original keystore. A different key cannot
  install over the app on the phone, and an uninstall erases the recorded
  activations. The app also refuses to offer an APK signed by another key.
* `versionCode` must always go up. Android will not install an equal or lower one.
* Never rename or remove the assets; `update.json` names them.
* Keep this repository public. Private release assets need a token the app does not have.

## Publishing a release

1. Build the APK (versionCode above the last one) with the app's keystore.
2. Zip the served page folder to `page-<generation>.zip`.
3. Write `update.json` with the new versionCode, versionName, asset names and pageVersion.
4. Create a release tagged `v<versionName>`, attach the APK, the page zip and update.json.
5. Leave it as the latest release (not draft, not pre-release).
