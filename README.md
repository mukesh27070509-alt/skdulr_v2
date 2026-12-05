# Skdulr (Kotlin Android app)

A Kotlin WebView wrapper around the Skdulr planner page. The page is bundled unchanged
at `app/src/main/assets/planner.html`.

## Build the APK

**Android Studio:** open this folder, let Gradle sync, then
Build > Build Bundle(s) / APK(s) > Build APK(s).
Output: `app/build/outputs/apk/debug/app-debug.apk`

**Command line (Gradle 8.9+, JDK 17, Android SDK 34):** `gradle assembleDebug`

**GitHub (no installs):** push this folder to a repo, open Actions > Build APK > Run workflow,
then download `Skdulr-debug-apk` from the run.

Requires Android 10 (API 29) or newer.

Install the APK on your phone (allow "install unknown apps" for the app you open it from).
