# 7. Deployment view

This section says how the app is built and installed. The app has no server: it is built on a
developer machine and installed on an Android device. The [C4 deployment diagram](../03-c4-model/05-deployment.md)
shows the same picture.

## Infrastructure

- No hosting. The web code is packaged into the APK.
- No container files (Dockerfile or compose file) and no CI workflow in the repository.
- Distribution of the APK is outside the repository and is not documented here (unknown).

## Build and run commands

Run from `Unlimitade Storage/`. These are the scripts in `Unlimitade Storage/package.json`.

| Step | Command | What it does |
|------|---------|--------------|
| Install packages | `npm install` (inferred standard step; `Unlimitade Storage/package-lock.json` is present) | Installs dependencies |
| Dev server | `npm run dev` | Starts Vite on the web code |
| Type check and build | `npm run build` | Runs `tsc` then `vite build`, output in the `dist` folder (`Unlimitade Storage/vite.config.ts`) |
| Preview build | `npm run preview` | Serves the `dist` folder locally |
| Copy web build to Android | `npm run cap:sync` | Runs `npx cap sync android` |
| Open Android project | `npm run cap:open` | Runs `npx cap open android` |
| Run on device | `npm run cap:run` | Runs `npx cap run android` |

To build the APK or AAB, use the Gradle wrapper in `Unlimitade Storage/android/gradlew`, or open the
project in Android Studio (inferred standard step). The repository does not define a signing configuration.

## Android build settings

| Setting | Value | Source |
|---------|-------|--------|
| Application ID and namespace | `com.unlimitade.storage` | `Unlimitade Storage/android/app/build.gradle` |
| Version | versionCode 1, versionName 1.0 | `Unlimitade Storage/android/app/build.gradle` |
| Min, target and compile SDK | 23, 35, 35 | `Unlimitade Storage/android/variables.gradle` |
| Release build | `minifyEnabled false`, ProGuard file `proguard-rules.pro` | `Unlimitade Storage/android/app/build.gradle`, `Unlimitade Storage/android/app/proguard-rules.pro` |
| Optional Google services | Plugin applied only if a `google-services.json` file exists and is not empty. The file is not in the repository | `Unlimitade Storage/android/app/build.gradle` |

## Configuration

Names only. The app reads no environment variables.

| Setting | Purpose | Required |
|---------|---------|----------|
| Bot token | Telegram bot identity, entered in the setup screen and stored encrypted | Yes, before the first upload |
| Channel ID | Telegram chat where the files are posted, entered in the setup screen and stored encrypted | Yes, before the first upload |

- The code reads no environment variables. Vite environment access and Node process environment access
  are not used in `Unlimitade Storage/src/`.
- Native settings: `Unlimitade Storage/capacitor.config.ts` (app ID, name, web directory, splash screen, mixed content off).
- Network policy: `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`.

## Node and Gradle versions

Node version is not pinned in the repository: there is no version file and no `engines` field in
`Unlimitade Storage/package.json`. Gradle is pinned by the wrapper (8.11.1).

**Evidence:** `Unlimitade Storage/package.json`, `Unlimitade Storage/capacitor.config.ts`, `Unlimitade Storage/android/variables.gradle`,
`Unlimitade Storage/android/app/build.gradle`, `Unlimitade Storage/android/gradle/wrapper/gradle-wrapper.properties`
