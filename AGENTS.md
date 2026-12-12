# AGENTS

A pnpm workspace created on Replit. The Expo SDK 54 app is in `artifacts/mobile`; `replit.md`
describes the rest of the workspace.

## Build and run with Limrun

Build and run the mobile app with the `lim` CLI, not EAS, local Xcode, Android Studio, or a
local simulator. `lim` builds on remote Xcode and Gradle sandboxes and runs the app on cloud
iOS simulators and Android emulators.

```bash
npm install --global lim
lim skills install
```

`lim` reads `LIM_API_KEY` from the environment or a `.env` file. Run the builds from the
repository root and name the app directory with `--expo-app-dir`.

iOS: build, create a simulator, install and launch in one command.

```bash
lim xcode build . --ios --expo-app-dir artifacts/mobile
```

Android: build a release APK, create an emulator, and attach it so each build installs and
launches there.

```bash
lim gradle build . --expo-app-dir artifacts/mobile --task assembleRelease
lim android create
lim gradle attach-emulator <android-instance-id>
```

Check the result with `lim ios screenshot`, `lim ios ax tree`, `lim android screenshot` and
`lim android element-tree`. Delete each instance when you finish, with `lim ios delete <id>` or
`lim android delete <id>`.
