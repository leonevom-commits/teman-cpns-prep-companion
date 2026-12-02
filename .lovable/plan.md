# Android Studio handoff

## Goal
Make Siap CPNS 2027 Latihan Soal Gratis importable as a Capacitor Android project while keeping study data on-device and requiring no login.

## Work
- Add Capacitor runtime, CLI, and Android platform packages with Android-specific project scripts.
- Configure static route output and Capacitor to package local app files, not a hosted URL.
- Generate the native `android/` project with the app name and a stable default application ID.
- Add concise Android Studio import and sync instructions to the project README.
- Keep the question content and scoring rules unchanged in this Android packaging pass.

## Verification
- Confirm the web build emits the local entry file and route assets expected by Capacitor.
- Sync the generated Android project and inspect its project files.
- Run the existing tests and review the preview build diagnostics.
- Android Studio/Gradle execution cannot be verified in this environment because Java and Gradle are not installed; document that limitation.

## Technical details
- Use Capacitor 9 with `com.siapcpns2027.app` as a default Android application ID.
- Configure TanStack Start static prerender output for the app's fixed routes; retain client-side handling for dynamic result IDs.
- The app remains local-first; no Cloud, account, or remote server dependency is added.