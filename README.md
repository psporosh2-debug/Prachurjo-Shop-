# Prachurjo Dwonloder Native APK Project

This project packages the current Prachurjo Dwonloder HTML UI and routes media-download
buttons to Android's native DownloadManager, so the browser is not opened for downloads.

Build:
1. Open this folder in Android Studio.
2. Let Gradle sync.
3. Build > Build APK(s).
4. Install the generated APK.

Important:
- The APK still uses the existing HTML interface for the current UI.
- Downloads are handled natively by Android DownloadManager and go to Downloads.
- The actual downloader API/service used by the HTML must remain online for extraction to work.
