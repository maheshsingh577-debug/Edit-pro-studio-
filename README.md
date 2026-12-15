# EditPro Studio — Android starter project

This is a starter Android Studio project, not a finished CapCut replacement and not a prebuilt APK.

## Current working scope
- Android video picker
- Video preview
- Basic start/end trimming
- MP4 export through AndroidX Media3 Transformer
- Dark starter interface

## Not implemented yet
- Multi-track timeline and clip splitting
- Music mixing / voice-over
- Text overlays and subtitles
- Filters, transitions, speed ramping and keyframes
- AI photo-to-video or AI voice generation
- Free/Premium billing, watermark controls and cloud accounts

## Build an APK
1. Install Android Studio on a Windows, Mac or Linux computer.
2. Open this folder in Android Studio.
3. Allow Gradle to sync and install the Android SDK Platform 35 if prompted.
4. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio will show the generated APK location.

## Important
- The first build requires an internet connection to download Gradle dependencies.
- Exported files are saved in the app-specific Movies directory. They are not automatically copied to the public Gallery.
- Test on a real Android device with sample videos before using important footage.
- AI generation requires a separately configured provider/backend and API credentials. Never put private API keys directly in the Android app.
- Before publishing, add privacy policy, app icon, testing, billing integration (if desired), and comply with Play Store requirements.

## Build from your phone using GitHub Actions
1. Create a GitHub account or sign in at https://github.com.
2. In GitHub, create a new **public or private repository** named `EditProStudio`.
3. Upload the contents of this ZIP into the repository root (not the ZIP file itself). Keep the `.github/workflows/android-build.yml` folder and file.
4. Open the repository's **Actions** tab. If asked, enable workflows.
5. Select **Build EditPro Studio APK** and tap **Run workflow** (or wait for the first push build).
6. When the run completes with a green check, open it and download the `EditProStudio-debug-apk` artifact.
7. Extract the downloaded artifact ZIP on your phone and install `app-debug.apk`. Android may ask you to allow installs from that browser/file manager.

The cloud workflow builds the starter project. It does not add the unfinished features listed above.
