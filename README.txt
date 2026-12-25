SK FLY ASH BRICKS — Android-ready offline web app

FILES
- index.html: complete app
- manifest.webmanifest and sw.js: PWA install/offline support

USE ON ANDROID
1. Put these files on an HTTPS website (for example, your own hosting).
2. Open the website in Chrome on Android.
3. Chrome menu (⋮) → Install app / Add to Home screen.
4. Open the installed app. Records are stored locally on that device.
5. Use Settings → Download Backup regularly.

IMPORTANT
This package is an installable PWA, not a signed Android APK. A real APK needs an Android build environment and signing key. This runtime does not have Android SDK/Gradle, so an APK cannot be compiled here. The app itself works in a mobile browser and can be installed from HTTPS as a home-screen app.

DATA
- Local browser storage; not automatically synced between phone and computer.
- Export a JSON backup from Settings and restore it on another device.
- Non-GST billing; 6-inch brick default.
