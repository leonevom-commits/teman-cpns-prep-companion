# Siap CPNS 2027 Latihan Soal Gratis

An Indonesian CPNS preparation app. Study content is bundled with the app, and progress stays on the device; no account or hosted server is required.

## Android Studio

Prerequisites: Bun, Android Studio, and an Android SDK installation. Open the `android/` folder as the Android Studio project.

```sh
bun install
bun run build:android
bun run open:android
```

`build:android` builds the web app and copies the files into the Android project. After changing app code, run it again before launching from Android Studio. You can also open `android/` directly after syncing.

The current Android application ID is `com.siapcpns2027.app`; choose a unique final ID before publishing to an app store.

## Browser development

```sh
bun install
bun run dev
```
