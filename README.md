# GymNotes

A cross-platform (iOS + Android) note-taking app built with [Expo](https://expo.dev) (SDK 58, React Native 0.88, TypeScript, Expo Router).

## Toolchain (Linux dev machine)

Installed per-user, no root needed. Paths are set in `~/.config/fish/conf.d/mobile-dev.fish` and `~/.zshrc`.

| Tool | Location |
| --- | --- |
| Node.js LTS + npm | `~/.local/share/node` |
| JDK 17 (Temurin) | `~/.local/share/jdk` (`JAVA_HOME`) |
| Android SDK, platform 37, build-tools, NDK, emulator | `~/Android/Sdk` (`ANDROID_HOME`) |
| Android emulator | AVD `Pixel_API_37` |

## Daily development

```bash
npm install          # first time / after pulling
npx expo start       # start the dev server
```

- **iPhone:** install **Expo Go** from the App Store, scan the QR code with the Camera app. Phone and PC must be on the same Wi-Fi (or use `npx expo start --tunnel`).
- **Android emulator:** `emulator -avd Pixel_API_37 &`, then press `a` in the Expo terminal.

Code lives in `src/`; every file in `src/app/` is a screen (file-based routing).

Before committing:

```bash
npx tsc --noEmit && npx expo lint && npx expo-doctor
```

Add packages with `npx expo install <pkg>` (not `npm install`) so versions match the Expo SDK.

## Native builds

`ios/` and `android/` are generated (`npx expo prebuild`) and git-ignored: configure native behaviour in `app.json`, never by hand.

- **Android (local):** `npx expo run:android`. On first launch, debug builds ask for the "nearby devices" (local network) permission so they can reach Metro: tap **Allow**.
- **iOS:** cannot be built on Linux. Use EAS cloud builds: `npx eas-cli@latest build -p ios`. Requires an Expo account, and an Apple Developer account ($99/yr) to install on devices or ship to the App Store.

Once the app needs a native module not included in Expo Go, switch to a development build (`eas build --profile development`).
