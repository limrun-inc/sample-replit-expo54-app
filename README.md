# Replit Expo 54 sample

A pnpm workspace created on Replit whose Expo SDK 54 app, Contact Swiper, lives in
`artifacts/mobile`. You build the app and run it on [Limrun](https://limrun.com) cloud
devices, with no Mac, Xcode or Android SDK on your machine. The `ios/` and `android/`
projects are generated during builds and are not committed.

## Setup

Get an API key from [Limrun Console](https://console.limrun.com), then install the `lim` CLI:

```bash
npm install --global lim
export LIM_API_KEY=lim_...
```

## Build and run with Limrun

Run these commands from the repository root, where `pnpm-lock.yaml` is, so the install sees
the whole workspace. `--expo-app-dir` names the app directory.

### iOS

```bash
lim xcode build . --ios --expo-app-dir artifacts/mobile
```

This builds the app on a remote Xcode sandbox, creates an iOS simulator, then installs and
launches the app on it. The command prints a URL where you can watch the simulator. The
Release build includes the JavaScript bundle, so the app runs without Metro.

### Android

```bash
lim gradle build . --expo-app-dir artifacts/mobile --task assembleRelease
lim android create
lim gradle attach-emulator <android-instance-id>
```

`lim android create` prints the emulator's instance ID. The attach installs and launches the
latest APK, and every later successful build installs the same way.

## Check the app

Take a screenshot and read the screen:

```bash
lim ios screenshot ./home.jpg --id <ios-instance-id>
lim ios ax tree --json --id <ios-instance-id>

lim android screenshot ./home.png --id <android-instance-id>
lim android element-tree --json --id <android-instance-id>
```

`lim ios list` and `lim android list` show the instance IDs. Delete the instances when you
finish, with `lim ios delete <ios-instance-id>` and `lim android delete <android-instance-id>`.

## Docs

See [Build an app inside a monorepo](https://docs.limrun.com/frameworks/expo#build-an-app-inside-a-monorepo)
in the Limrun Expo guide.
