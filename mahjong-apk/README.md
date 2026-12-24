# 麻将助手 Pro Android

Offline Android wrapper for the standalone Mahjong Assistant web app.

## Build

Requires Node.js, JDK 17, and Android SDK platform/build tools for API 34.

```sh
npm ci
npx cap sync android
cd android
./gradlew assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.
The signed v2.1 APK is also available in the repository root.
