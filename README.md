# SLICE AI Android wrapper (starter project)

This Android project packages the existing public SLICE AI website in a native Android WebView shell.

Website: https://mahirathan88-coder.github.io/slice-ai/

## What this project does
- Creates an Android launcher app named **SLICE AI**.
- Opens the existing HTTPS SLICE AI website inside the app.
- Enables JavaScript and DOM storage because the website uses them for its UI and local task data.
- Opens external links in the browser.
- Targets Android 16 (API 36), the Google Play target for new app submissions from 31 August 2026.

## Build using GitHub Actions (no Android Studio needed on your phone)
1. Extract this ZIP.
2. Upload the `android` folder and the `.github` folder into the root of your existing `slice-ai` GitHub repository. The `.github/workflows/android-build.yml` file must end up at the repository path `.github/workflows/android-build.yml`.
3. Also upload/commit the `README.md` if you want to keep these instructions in the repository.
4. Commit the new files to the `main` branch.
5. In GitHub, open the repository's **Actions** tab.
6. Select **Build SLICE AI Android**.
7. Tap **Run workflow** and confirm.
8. Wait for the workflow to finish successfully.
9. Open the completed workflow run and download the artifact named `SLICE-AI-Android-build`.
10. Extract the downloaded artifact. It contains a debug APK for testing and an unsigned release AAB.

## Important: Play Store signing and review
The debug APK is for testing on your own Android device. The release AAB produced here is unsigned and is **not ready to upload to Play Console**. A release signing key and secure Gradle signing configuration must be added before Play distribution. Never commit a keystore or passwords to this public repository.

This first wrapper is a technical starting point, not a guarantee of Play approval. Google Play may reject apps that provide only a thin WebView of a website or have limited functionality. Before submission, add meaningful native functionality, test on real devices, provide a privacy policy and accurate Data safety/content-rating declarations, and complete Google's review requirements.

The current SLICE website itself states that V1 is a local-mode prototype and is not connected to a live generative AI model. This wrapper does not add an AI backend or change that limitation.

## Package details
- Application ID: `com.sliceai.assistant`
- App name: `SLICE AI`
- Version: `1.0`
- Minimum Android: Android 6.0 (API 23)
- Target Android: Android 16 (API 36)

## Source tree
- `android/` Android application source and Gradle project
- `.github/workflows/android-build.yml` automated build workflow
