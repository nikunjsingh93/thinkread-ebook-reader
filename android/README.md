# ThinkRead for Android

This is a full-screen Android app that opens `https://books.nikunjserver.duckdns.org/` in its own WebView. It does not open Chrome or display browser controls. The web app's service worker and Cache API run inside the app, so the library and downloaded books can be used offline after they have been loaded and cached here.

The Android app has separate storage from Chrome and the installed browser PWA. Sign in once while online, then open or cache the books you want to read offline in this app. Web changes are served by the website; only changes to the native wrapper require a new APK.

Version 1.0.2 forwards Android connectivity changes to the web app. When Wi-Fi is turned off, the library switches to offline mode and marks books whose complete files are cached. Turning Wi-Fi off also disconnects wireless ADB, so test this behavior on the device itself.

## Build on Windows

Install JDK 17 and Android SDK platform 36. Set `JAVA_HOME` and `ANDROID_HOME`, then run from this directory:

```powershell
.\gradlew.bat assembleRelease
```

The APK is written to `app/build/outputs/apk/release/app-release.apk`. The release build is signed when `android.keystore` and `.signing-password` exist beside this README. Both files are excluded from Git. **Back them up privately:** losing the signing key prevents future APKs from updating the installed app with package ID `org.duckdns.nikunjserver.thinkread`.

The existing APK has been installed on the Alldocube iPlay80miniTurbo and Samsung S26. To update another connected device:

```powershell
adb install -r app/build/outputs/apk/release/app-release.apk
```
