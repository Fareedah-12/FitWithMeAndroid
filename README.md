# Fit With Me — Android starter project

A beginner-friendly, offline-first women's home fitness app built with Kotlin and Jetpack Compose.

## Included in this starter
- Home dashboard
- Four sample workout routines
- Workout details and a start/pause/reset timer
- Simple workout completion counter
- Progress screen
- Premium preview screen (no billing is enabled)

## Open and build
1. Install Android Studio (current stable release).
2. Open this `FitWithMeAndroid` folder in Android Studio.
3. Allow Gradle sync to finish. Use JDK 17 if prompted.
4. Run on an Android emulator or a physical Android phone with USB debugging enabled.
5. To create a Play Store bundle: **Build > Generate Signed Bundle / APK > Android App Bundle**.
6. Create a new upload key when prompted and keep the keystore and passwords safe.

Application ID: `com.fitwithme.app`
Version: `1.0.0` (versionCode 1)
Minimum Android: API 23
Target SDK: API 35

## Before publishing
This is a starter app, not a finished, store-approved release. Test it on multiple screen sizes and real devices; review exercise instructions and safety language; add your own original graphics and app icon; complete the Play Console app-content, data-safety, age-rating, target-audience and store-listing forms; and upload a signed AAB. Google Play may require a closed test for new personal developer accounts. Check the current Play Console requirements.

The app currently stores its workout completion count only in memory, so it resets when the app process is restarted. It does not collect or transmit personal data and has no ads, analytics, account system, or payment processing in this starter. Update the privacy disclosures if you add any SDKs, accounts, analytics, ads, cloud sync or payments.

## Premium features
The premium screen is a preview only. No subscription or in-app purchase flow is implemented. Before charging users, implement Google Play Billing and verify its current policy requirements.

## Health and safety
The app is for general fitness information, not medical advice. Users should choose a suitable level, warm up, rest as needed and stop if they feel pain, dizziness or unwell. Consider having a qualified fitness professional review all exercise content before release.


## Build using only an Android phone (GitHub Actions)
1. Download and unzip this project on your phone.
2. Create/sign in to a GitHub account in your phone browser.
3. On GitHub, create a new repository named `FitWithMeAndroid`. For easiest setup, choose **Public** (GitHub Actions minutes are generally available for public repositories); do not upload passwords, signing keys or private data.
4. In the repository, use **Add file > Upload files** and upload all the contents inside the unzipped project folder, including the hidden `.github` folder. If your phone file picker hides `.github`, create `.github/workflows/android-build.yml` using GitHub's web editor and paste the workflow content from this project.
5. Commit the files to the `main` branch.
6. Open the repository's **Actions** tab. Select **Build Fit With Me Android app**, then **Run workflow** (or wait for the push build).
7. When the run succeeds, open it, scroll to **Artifacts**, and download `fit-with-me-debug-apk`. Extract the APK and install it on your phone. You may need to allow installation from your browser/files app.

This workflow builds a **debug APK for testing only**. It is not the signed Play Store AAB. We must set up a protected upload key and a separate release workflow before publishing. Never share your Google password, Play Console password, keystore, or signing passwords in chat or in a public repository.
