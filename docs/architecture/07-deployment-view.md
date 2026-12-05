# 7. Deployment view

The app has no server. It is built on a developer machine and installed on an Android device.

## Build and run commands
Run from `Unlimitade Storage/`. These are the scripts in `Unlimitade Storage/package.json`.

| Step | Command | What it does |
|------|---------|--------------|
| Install packages | `npm install` (inferred standard step; `Unlimitade Storage/package-lock.json` is present) | Installs dependencies |
| Dev server | `npm run dev` | Starts Vite on the web code |
| Type check and build | `npm run build` | Runs `tsc` then `vite build`, output in the dist folder (`Unlimitade Storage/vite.config.ts`) |
| Preview build | `npm run preview` | Serves the dist folder locally |
| Copy web build to Android | `npm run cap:sync` | Runs `npx cap sync android` |
| Open Android project | `npm run cap:open` | Runs `npx cap open android` |
| Run on device | `npm run cap:run` | Runs `npx cap run android` |

To build the APK or AAB, use the Gradle wrapper in `Unlimitade Storage/android/gradlew` or open the
project in Android Studio (inferred standard step). The repo does not define a signing configuration.

## Android build settings
| Setting | Value | Source |
|---------|-------|--------|
| Application ID and namespace | com.unlimitade.storage | `Unlimitade Storage/android/app/build.gradle` |
| Version | versionCode 1, versionName 1.0 | `Unlimitade Storage/android/app/build.gradle` |
| Min, target and compile SDK | 23, 35, 35 | `Unlimitade Storage/android/variables.gradle` |
| Release build | minifyEnabled false, ProGuard file proguard-rules.pro | `Unlimitade Storage/android/app/build.gradle`, `Unlimitade Storage/android/app/proguard-rules.pro` |
| Optional Google services | Applied only if a google-services.json file exists. The file is not in the repo | `Unlimitade Storage/android/app/build.gradle` |

## Hosting and infrastructure
- No hosting. The web code is packaged into the APK.
- No container files (Dockerfile or compose file) and no CI workflow in the repo.
- Distribution is outside the repo (not documented here).

## Configuration
- The code reads no environment variables. Vite environment access and Node process environment access are not used in `Unlimitade Storage/src/`.
- The bot token and channel ID are entered in the setup screen at run time, not read from configuration.
- Native settings: `Unlimitade Storage/capacitor.config.ts` (app ID, name, web directory, splash screen).
- Network policy: `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`.

## Node and Gradle versions
Node version is not pinned in the repo (no version file and no engines field in `Unlimitade Storage/package.json`). Gradle is pinned by the wrapper.
