# Build the Folia Android package

This package wraps the official Folia web source in Capacitor. It is a community-built Android WebView package, not an upstream-maintained Android app. Android-only native integrations are not added by this wrapper.

## Requirements

- Node.js 24+
- JDK 21
- Android SDK with platform 36 and build tools 36.0.0

## Build

From the `folia-major` project directory:

```bash
npm ci
npm install --no-save --package-lock=false \
  @capacitor/core@8.4.2 \
  @capacitor/cli@8.4.2 \
  @capacitor/android@8.4.2
npm run build
npx cap sync android
cd android
./gradlew :app:assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. The source archive includes the generated Android Studio project and the exact upstream commit used for the matching APK.
