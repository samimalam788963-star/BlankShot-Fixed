# BlankShot Floating (Android)

A minimal Android floating panel with MediaProjection screen capture, pixel calibration,
and an optional Accessibility tap action.

## Build APK on GitHub
1. Create a new GitHub repository.
2. Extract this ZIP and upload **all files and folders inside it** to the repository root.
3. Open **Actions** → **Build BlankShot APK** → **Run workflow**.
4. Open the completed workflow run and download the `BlankShot-debug-apk` artifact.

The project targets Android 14 (API 34) and supports Android 8.0+ (minSdk 26).
For Android 13 / Redmi 10, allow overlay permission, enable the accessibility service,
then start capture and approve Android's screen-capture prompt.

## Important
- Android requires a fresh screen-capture approval each time a new capture session starts.
- Wait until the floating panel says `Screen capture ready` before calibrating.
- Calibration samples the pixel at the center of the upper quarter of the display.
- The tap location defaults to 85% of screen width and 80% of screen height.
- Pixel-difference detection is a basic prototype and may need tuning for the particular game/screen.
- Accessibility tapping only works after the user explicitly enables the service in Android Settings.
