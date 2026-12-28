# ANSEER book — Android Studio APK Project

This project wraps your **ANSEER book Chromebook Launcher** (`app/src/main/assets/index.html`) inside a fullscreen Android WebView with a native JavaScript bridge (`window.AnseerAndroid`).

## Features Included
- `QUERY_ALL_PACKAGES` permission in `AndroidManifest.xml` to list all installed Android apps on your Chromebook.
- Real app names, package names, and PNG icons sent automatically to the **Applications** drawer.
- Direct app launching via `window.AnseerAndroid.launchApp(packageName)`.
- Fullscreen / immersive mode via the `⛶ Fullscreen` button.
- File chooser (`<input type="file">`) enabled for uploading `index.html` pages and wallpapers.

## How to Build the APK (Android Studio)
1. Unzip `anseer-book-android.zip`.
2. Open **Android Studio** -> **Open** -> select the `anseer-book-android` folder.
3. Wait for Gradle Sync to finish.
4. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Copy the generated `app-debug.apk` to your Chromebook and install it (enable Linux/Developer APK sideloading if prompted on ChromeOS).
