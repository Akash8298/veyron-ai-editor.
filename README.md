# VEYRON AI Editor (Android MVP)

A free/open-source-first Android app for turning a VALORANT recording into a short vertical montage.

## What this MVP actually does
- Lets you select a local video using Android's file picker.
- Lets you enter highlight start/end times (seconds).
- Builds a 9:16 montage by concatenating those selected segments.
- Exports an MP4 to the app's Movies/VEYRON folder.
- Includes a GitHub Actions workflow to build a debug APK in the cloud, so you can develop from an Android phone.

## Important limitations
This first version does **not** automatically recognise kills or control CapCut. Reliable VALORANT highlight detection needs a vision/OCR pipeline and testing on real gameplay. This MVP provides the working video selection and rendering foundation. The Gemini API is not required and no paid service is used.

## Build from an Android phone
1. Create a GitHub account and a new repository named `veyron-ai-editor`.
2. Upload all files in this project to the repository (GitHub mobile website or app).
3. Open the repository's **Actions** tab.
4. Enable GitHub Actions if prompted.
5. Run **Build Android APK** (or push a commit to `main`).
6. Open the completed workflow run and download the `veyron-debug-apk` artifact.
7. Extract the ZIP on your phone and install the APK. Android may ask you to allow installation from that browser/file manager.

The build runs on GitHub-hosted Ubuntu; no Android Studio installation is needed on your phone.

## Editing
1. Open VEYRON AI Editor.
2. Tap **Choose gameplay** and select your MP4.
3. Add segments using start/end seconds. Use timestamps from your own review for now.
4. Tap **Render montage**.
5. The output is saved under `Movies/VEYRON/`.

## Project structure
- `app/src/main/java/com/veyron/editor/MainActivity.kt` – UI and segment workflow.
- `app/src/main/java/com/veyron/editor/MontageExporter.kt` – Media3 Transformer export.
- `.github/workflows/android.yml` – cloud APK build.
- `app/build.gradle.kts` – Android and Media3 dependencies.

## Tech
- Kotlin + Jetpack Compose
- Android Media3 Transformer
- Android Storage Access Framework
- GitHub Actions

## License
MIT. See `LICENSE`.
