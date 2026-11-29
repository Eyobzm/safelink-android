# SafeLink Android

Native Android client (Tier 1) for SafeLink. It intercepts links, runs local checks, requests backend validation, and enforces Safe/Suspicious/Dangerous UX.

## Requirements

- Android Studio (latest stable)
- Android SDK 34
- A device/emulator with Android 8.0+ (API 26+)

## Configure backend endpoint

This project reads runtime constants from `local.properties` (gitignored).

In `safelink-android/local.properties`, add:

```properties
# Emulator default
API_BASE_URL=http://10.0.2.2:8000/
APP_TOKEN=change-me
RULES_PUBLIC_KEY_B64=
```

For a real phone on the same Wi-Fi, replace `API_BASE_URL` with your PC IP:

```properties
API_BASE_URL=http://192.168.1.20:8000/
```

Keep the trailing slash.

## Build and run

1. Open `safelink-android` in Android Studio.
2. Let Gradle sync and SDK downloads finish.
3. Select a device/emulator.
4. Run the `app` configuration.

## Testing link interception

- Complete onboarding.
- Open Android's “Open by default” settings from onboarding/settings.
- Allow SafeLink for supported links.
- Tap a link from another app and verify it opens in SafeLink first.

## Build APK

In Android Studio:

- Debug APK: **Build > Build APK(s)**
- Release APK/AAB: **Build > Generate Signed Bundle / APK**

Use release builds with HTTPS backend for production.