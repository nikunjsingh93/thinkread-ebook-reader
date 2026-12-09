# ThinkRead project notes for coding agents

## Project layout

- `web/` is the React PWA. Its service worker (`web/public/sw.js`) caches the app shell and complete book files for offline reading.
- `server/` is the Express API and serves the built web app in production.
- `android/` is a native, full-screen WebView wrapper for `https://books.nikunjserver.duckdns.org/`. It is not a Trusted Web Activity and must not launch Chrome or show system bars.

## Android behavior

- The launcher activity is `android/app/src/main/java/org/duckdns/nikunjserver/thinkread/LauncherActivity.java`.
- Keep JavaScript and DOM storage enabled for the PWA. Keep HTTPS-only navigation for the ThinkRead host, and send external links to the user's browser.
- The Android WebView has storage separate from Chrome and browser-installed PWAs. Users must sign in and cache their books inside the Android app before offline reading.
- The site's web UI updates from the hosted server; only native wrapper changes require a new APK.
- The Android package ID is `org.duckdns.nikunjserver.thinkread`. Preserve it and the signing key to allow updates to installed copies.

## Build and verification

- Web: run `npm run build` in `web/` and `node --test web/tests/offline-cache.test.mjs` from the repository root.
- Android: with JDK 17 and Android SDK platform 36 installed, run `.\gradlew.bat assembleRelease` from `android/` on Windows. The signed APK is `android/app/build/outputs/apk/release/app-release.apk` when the local signing files exist.
- Verify Android changes on a device with `android run` or `adb install -r`, then inspect the screen. The browser toolbar, Chrome notification, and status bar must not appear while the app is open.
- `android/android.keystore` and `android/.signing-password` are private local files excluded from Git. Never commit or print them. See `android/README.md` for backup and install instructions.

## Publishing

- Pushing this repository to GitHub does not update the hosted site or Docker Hub image.
- Do not assume the Android app shares cached books with Chrome or that a newly installed app can launch offline before its first online load.
