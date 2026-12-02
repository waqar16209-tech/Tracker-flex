# Amazon Flex Live Tracker

Floating delivery counter for Amazon Flex riders. Kotlin, no third-party libraries.

## Build the APK with GitHub Actions
1. Create a new GitHub repository and upload everything in this folder (keep the `.github` folder).
2. Push to `main` (or open **Actions → Build APK → Run workflow**).
3. When the run finishes, open it and download the **AmazonFlexLiveTracker-debug-apk** artifact (a zip containing `app-debug.apk`).

Local build: open the folder in Android Studio and press Run, or run `gradle assembleDebug` (Gradle 8.9, JDK 17).
Optional: run `gradle wrapper --gradle-version 8.9` once to add a Gradle wrapper.

## Install and set up
1. Copy `app-debug.apk` to the phone and install it (allow "install unknown apps").
2. Open **Flex Live Tracker → Open Accessibility settings → Flex Live Tracker → turn ON**.
   - Android 13+ may grey the toggle out for sideloaded apps: Settings → Apps → Flex Live Tracker → ⋮ → **Allow restricted settings**, then try again.
3. Enter **Total packages today** and tap **Set**. The floating counter appears; drag it anywhere.
4. Overlay: **+ / −** correct the count. Tap the "/ N pkgs" text to open the app.

## How counting works
- The service only receives events from `com.amazon.rabbit` (Amazon Flex).
- On each screen change it looks for short labels matching your **detection phrases** (default: delivered, delivery complete, ...). Whole words only, so "undelivered" does not match.
- A delivery is counted once, then locked until that screen disappears (2.5 s) and at least 8 s have passed since the last count.
- At the start of a new day (midnight; change `DAY_START_HOUR` in `Tracker.kt`) counters and total reset. Every day's result is kept in History.

## Calibrate (important)
I could not test against the live Flex app, and its wording differs by version and language.
- Do one real delivery. If it does not count, or counts on the wrong screen, edit **Detection phrases** in the app to the exact label shown on the confirmation screen.
- Confirm the package name on your phone: `adb shell pm list packages | grep amazon`. If it is not `com.amazon.rabbit`, change it in `res/xml/accessibility_config.xml` and `FlexAccessibilityService.FLEX_PACKAGE`.
- Use **−** / **+** whenever the automatic count is wrong.

## Privacy and safety
- Reads only short UI labels inside Flex, compares them to your phrases, and discards them. Password and editable fields are skipped.
- Nothing is logged, uploaded or shared; there is no INTERNET permission. Data stays in local app storage.
- The service never taps, swipes, types or submits anything in Flex.
- Check Amazon Flex's current terms for third-party tools before relying on this.
