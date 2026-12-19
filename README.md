# Bot Archive Android — starter scaffold

This is an Android WebView starter project for the Galaxy Tab A9 and other Android devices.

## Important status

This starter currently opens Chess.com's Computer page inside a WebView. **It does not yet include the Bot Archive Chrome extension functionality.** The ZIP supplied earlier is a Manifest V3 browser extension, so its Chrome APIs and Chess.com page-injection logic must be ported to Android-compatible code before archived bots can appear in the app.

## Build APK with GitHub Actions

1. Upload these project files and folders to the repository root.
2. Open the **Actions** tab.
3. Select **Build Android APK**.
4. Press **Run workflow**.
5. When the run finishes, open it and download the `Bot-Archive-debug-APK` artifact.

The artifact is a ZIP containing `app-debug.apk`; extract it to get the APK.

## Project layout

- `app/src/main/java/.../MainActivity.java` — WebView activity.
- `app/src/main/AndroidManifest.xml` — app permissions and launcher activity.
- `app/build.gradle` — Android app build configuration.
- `.github/workflows/build-apk.yml` — cloud APK build workflow.

Do not treat this starter as a completed Bot Archive port.
