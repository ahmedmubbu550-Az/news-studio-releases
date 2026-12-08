# NewsStudio releases

Public home of the NewsStudio Android install page and APK files. The app's source code lives in a private repository.

- Install page: served by GitHub Pages from this repository's `main` branch (`index.html` + `version.json`).
- APK files: attached to GitHub Releases here, tagged `vX.Y.Z`.
- `version.json` tells installed apps which version is latest, which is the minimum allowed, and where to download.

Releasing a new APK: build it with EAS in the private repo, run `node scripts/publish-apk.mjs <apk> <version>` there to compute the checksum and update `version.json`, copy the updated `version.json` here, create the release `vX.Y.Z` with the APK attached, and push.
