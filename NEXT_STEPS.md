# GymNotes: Next Steps

_Status as of 2026-12-19:_ the toolchain is installed, the Expo SDK 58 starter app is committed and pushed, and the Android build has been verified on the emulator. No app features have been built yet. See [README.md](README.md) for setup and daily commands.

## 1. Check the app runs on the iPhone

- [ ] Install **Expo Go** from the App Store
- [ ] Run `npx expo start`, scan the QR code with the iPhone camera (same Wi-Fi as the PC)

## 2. Decisions to make before coding

These shape the code, so settle them first.

- [ ] **Editor style.** Plain text + checklists (quick to build) or rich text like Apple Notes (bold, headings, lists, inline checkboxes; needs an editor library and more work). Leaning toward rich text from the start.
- [ ] **Storage.** Recommended: local SQLite database on the phone (`expo-sqlite`). Works offline and can sync later.
- [ ] **Sync across devices.** Needed at launch, or later? The data model should allow for it either way.
- [ ] **Hidden features.** Decide the general kind (hidden/locked notes, gestures, secret screens…). Some need early groundwork, such as encrypted storage or Face ID (`expo-local-authentication`, `expo-secure-store`).
- [ ] **App ID.** Replace the placeholder `com.anonymous.gymnotes` with your own (e.g. `com.ciprian.gymnotes`) in `app.json`, under `ios.bundleIdentifier` and `android.package`.

## 3. Build the core app (in this order)

1. [ ] Clear the starter screens: `npm run reset-project`
2. [ ] Data model + local database (notes, folders, timestamps, pinned, deleted)
3. [ ] Note list screen: search, pinned notes, sorted by last edited
4. [ ] Note editor: autosave, title taken from the first line
5. [ ] Folders
6. [ ] Delete with a "Recently Deleted" folder, swipe actions
7. [ ] Apple-style look: large titles, light and dark mode

## 4. Later

- [ ] EAS cloud builds so the app installs on the iPhone without Expo Go (needs an Expo account and an Apple Developer account, $99/yr)
- [ ] Sync across devices
- [ ] Hidden features
- [ ] Release to the App Store and Google Play

## Reminders

- Linux can't build iOS locally: use Expo Go for testing and EAS for builds.
- Add packages with `npx expo install <pkg>`, not `npm install`.
- Before committing: `npx tsc --noEmit && npx expo lint && npx expo-doctor`
- Android emulator: `emulator -avd Pixel_API_37 &`, then press `a` in the Expo terminal. Tap **Allow** on the "nearby devices" prompt.
- The GitHub repo is currently **public**.
