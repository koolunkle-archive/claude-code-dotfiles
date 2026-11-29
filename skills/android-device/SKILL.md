---
name: android-device
description: Builds, installs and launches an Android app (native or Flutter) on a connected device or emulator with adb, then reads its logs, crash stack traces, screenshots and UI hierarchy to verify a change or debug a crash. Use when the user asks to run the app, check that a change works on the device, find why the app crashes, read logcat, or see the current screen.
---

# Running and inspecting an Android app

Run these in the Bash tool (Git Bash). In Windows PowerShell 5.1, `>` re-encodes output and corrupts binary files such as screenshots.

## 1. Device and package

- `adb devices` — if empty, ask the user to start an emulator or connect a phone with USB debugging; with several devices, pass `-s <serial>` to every command.
- Package name: `applicationId` in `app/build.gradle(.kts)` (debug builds may add `applicationIdSuffix`, e.g. `.debug`).

## 2. Build, install, launch

```bash
./gradlew installDebug
adb logcat -c                                     # clear old logs so only this run shows
adb shell monkey -p <pkg> -c android.intent.category.LAUNCHER 1
```

## 3. Logs and crashes

```bash
adb logcat -d --pid=$(adb shell pidof -s <pkg>)   # this app's logs only
adb logcat -d -b crash                            # crash buffer: use when the process already died
adb logcat -d '*:E' | tail -100                   # errors from every process (ANR, system)
```

An empty `pidof` result after launch means the app crashed — read the crash buffer. Report the exception, the first stack frame in the app's own package, and the `Caused by:` line; those point to the cause, not the framework frames above them.

## 4. See the screen

```bash
adb exec-out screencap -p > "<scratchpad>/screen.png"   # then open it with the Read tool
adb exec-out uiautomator dump /dev/tty                    # view tree with text and bounds
adb shell input tap <x> <y>                                # x, y = center of a node's bounds
adb shell input text '<text>'                              # spaces as %s
adb shell input keyevent KEYCODE_BACK
```

Use the screenshot to check layout, and the UI dump to find exact coordinates before tapping. Compose views without `testTag` or `contentDescription` may appear only as their text.

## 5. Flutter apps

`flutter run` waits for keyboard input (hot reload with `r`), so do not run it in the Bash tool. Use these instead, then steps 3 and 4 as usual:

```bash
flutter devices
flutter build apk --debug && flutter install --debug     # or: adb install -r build/app/outputs/flutter-apk/app-debug.apk
adb logcat -d -s flutter                                  # print() and debugPrint() output
```

- Package name: `applicationId` in `android/app/build.gradle(.kts)`.
- Dart exceptions do not kill the process; they appear in the `flutter` tag as `EXCEPTION CAUGHT BY ...`, so check logs even when `pidof` still returns a PID.
- If the `dart` MCP server is connected and the user has the app running with `flutter run`, use it for hot reload, runtime errors and the widget tree instead of rebuilding.
- Tests: `flutter test` (no device), `flutter test integration_test` (device).

## 6. Tests on the device

`./gradlew connectedDebugAndroidTest` runs instrumented tests; unit tests (`./gradlew testDebugUnitTest`) need no device and are faster — prefer them when the code under test has no Android dependency.

Do not run `adb uninstall`, `pm clear` or `adb shell rm` without asking: they delete the user's app data on the device.
