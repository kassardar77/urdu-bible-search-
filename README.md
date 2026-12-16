# Urdu Bible Search (Android)

An offline Android app shell for the Urdu Open Urdu Contemporary Version (UOCV) data supplied by the project owner. It supports Urdu-script text search and a basic Roman Urdu transliteration search. Search is performed on-device; no internet permission is requested.

## Build APK with GitHub Actions
1. Create a new GitHub repository (for example `urdu-bible-search`).
2. Upload the **contents** of this project folder to the repository root (so `app/`, `build.gradle`, `settings.gradle`, and `.github/` are at the top level).
3. Open the repository's **Actions** tab. Enable Actions if GitHub asks.
4. Select **Build Urdu Bible Search (APK + AAB)** and press **Run workflow**. A push to `main` also starts a build.
5. Open the completed workflow run. Under **Artifacts**, download `Urdu-Bible-Search-debug-apk` and extract `app-debug.apk`.
6. Transfer the APK to the Samsung Galaxy A16, open it, and allow installation from that source when Android asks.

## Build locally
Requires JDK 17, Android SDK Platform 36, and Gradle 8.11.1:

```bash
gradle assembleDebug bundleRelease
```

APK output: `app/build/outputs/apk/debug/app-debug.apk`.
AAB output: `app/build/outputs/bundle/release/app-release.aab` (unsigned unless a signing configuration is added).

## Translation attribution and license
The included text is **Biblica® آزادانہ اردو ہم عصر ترجمہ™ / Biblica® Open Urdu Contemporary Version™**, copyright © 1999, 2005, 2022, 2024 Biblica, Inc. The source archive identifies the text as Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). The app includes this attribution and license notice. Original work is available free at **www.biblica.com** and **open.bible**. Any redistributed adaptations/contributions must comply with CC BY-SA 4.0. This app does not claim ownership of the translation or the Biblica trademark.

License: https://creativecommons.org/licenses/by-sa/4.0/
