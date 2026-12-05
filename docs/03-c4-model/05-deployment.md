# C4 deployment diagram: build and install

This diagram shows where the app is built and where it runs. The repository has no server, no
Dockerfile and no CI workflow, so the only deployment evidence is the Gradle and npm build. How the
APK is distributed is not in the repository and is unknown.

```mermaid
flowchart TB
    subgraph devmachine ["Developer machine [Deployment node: npm and Gradle]"]
        web["<b>Web App</b><br/>[Container: built with npm run build]"]
        shellC["<b>Android Shell</b><br/>[Container: built with gradlew]"]
    end
    apk["<b>Android package (APK)</b><br/>[Artifact: built by Gradle, not in repo]<br/>com.unlimitade.storage"]
    subgraph device ["Android device [Deployment node: Android 6.0 or later]"]
        appI["<b>Unlimitade Storage</b><br/>[Container: installed app]"]
        prefsI[("<b>Device Preferences</b><br/>[Container: Capacitor Preferences]")]
    end
    tg["<b>Telegram Bot API</b><br/>[External System]"]

    web -->|"Copied into the Android project by<br/>[npx cap sync android]"| shellC
    shellC -->|"Packaged into<br/>[Gradle assembleRelease, inferred]"| apk
    apk -->|"Installed on the device by the user<br/>[inferred]"| appI
    appI -->|"Reads and writes<br/>[Capacitor Preferences API]"| prefsI
    appI -->|"Calls<br/>[HTTPS, Bot API]"| tg

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class web,shellC,appI c4container
    class prefsI c4container
    class tg c4external
    class apk c4artifact
    style devmachine fill:none,stroke:#444444
    style device fill:none,stroke:#444444
```

Legend: the dashed box is an artifact (the APK file). It is produced by the build and installed on
the device.

## Elements

| Element | Type | Where it runs | Evidence |
|---------|------|---------------|----------|
| Web App | Container | Developer machine, then inside the installed app | `Unlimitade Storage/package.json` (`build`: `tsc && vite build`) |
| Android Shell | Container | Developer machine (Gradle build) | `Unlimitade Storage/android/build.gradle`, `Unlimitade Storage/android/app/build.gradle` |
| Android package (APK) | Artifact | Produced on the developer machine | `Unlimitade Storage/android/gradle/wrapper/gradle-wrapper.properties` |
| Unlimitade Storage | Container | Android device, Android 6.0 (SDK 23) or later | `Unlimitade Storage/android/variables.gradle` |
| Device Preferences | Container | Android device | `Unlimitade Storage/src/lib/services/database.ts` |
| Telegram Bot API | External system | Telegram cloud | `Unlimitade Storage/src/lib/services/telegram.ts` |

## Notes

- The app build uses `npm run build` and the Gradle wrapper (`Unlimitade Storage/android/gradlew`). The
  repository does not define a signing configuration, so a release build is unsigned here.
- `google-services.json` is optional and not in the repository. The Google services plugin is applied
  only if the file exists.
- Production hosting, distribution channel and environments are not documented in the repository
  (unknown).

**Evidence:** `Unlimitade Storage/package.json`, `Unlimitade Storage/capacitor.config.ts`,
`Unlimitade Storage/android/app/build.gradle`, `Unlimitade Storage/android/variables.gradle`,
`Unlimitade Storage/android/gradle/wrapper/gradle-wrapper.properties`
