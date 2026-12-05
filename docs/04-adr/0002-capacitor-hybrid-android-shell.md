---
status: accepted
date: 2026-03-28
decision-makers: project maintainers
---

# Wrap the React web app as an Android app with Capacitor

## Context and Problem Statement

The app is a single Android app whose user interface is a React 19 single-page app built with
Vite 6 (`Unlimitade Storage/package.json`, `Unlimitade Storage/vite.config.ts`). The app needs
native pieces: an Android back-button handler, a splash screen, a status bar and a persistent
key-value store. Which technology should package the web app for Android?

## Decision Drivers

* One code base for the user interface and the Android shell
* Access to the Android back button and a persistent key-value store
* A small amount of native code to maintain

## Considered Options

* Capacitor 7 wrapping the built web app in an Android WebView
* Native Android with Kotlin and Jetpack Compose
* React Native
* Progressive web app only

## Decision Outcome

Chosen option: "Capacitor 7 wrapping the built web app in an Android WebView", because the React
and Tailwind user interface can be reused as it is, and Capacitor gives the native plugins the
app needs. The native project is the Capacitor-generated Gradle project in
`Unlimitade Storage/android/`, and the Capacitor settings are in `Unlimitade Storage/capacitor.config.ts`.

### Consequences

* Good, because one web code base produces the app. The Android side needs little custom code:
  `Unlimitade Storage/android/app/src/main/java/com/unlimitade/storage/MainActivity.java` is an
  empty subclass of `BridgeActivity`.
* Good, because Capacitor plugins provide the back button (`@capacitor/app`) and preferences
  (`@capacitor/preferences`), and the splash screen is configured in `capacitor.config.ts`.
* Bad, because the app depends on WebView behaviour. The code notes WebView quirks with content
  URI files in `Unlimitade Storage/src/hooks/use-upload.ts`.
* Bad, because native changes need `npm run cap:sync` after web changes
  (`Unlimitade Storage/package.json`).
* Neutral, because `@capacitor/status-bar` is listed in `Unlimitade Storage/package.json`, but no
  file in `Unlimitade Storage/src/` calls it (checked by search).

### Confirmation

`Unlimitade Storage/package.json` lists the `@capacitor/*` packages at version 7. The back button
listener is in `Unlimitade Storage/src/main.tsx`. A change to the major version needs a new ADR.

## Pros and Cons of the Options

### Native Android with Kotlin and Jetpack Compose

* Good, because it has full platform access and no WebView.
* Bad, because it is a second user interface code base, and the web code would have to be
  rewritten.
* Bad, because the repository is built around React components, Tailwind and sql.js (inferred).

### React Native

* Good, because React skills carry over and the components are native.
* Bad, because the component model is different, so the Tailwind user interface would be
  rewritten.
* Bad, because no React Native packages appear in `Unlimitade Storage/package.json` (inferred).

### Progressive web app only

* Good, because there is no Android project to maintain.
* Bad, because the app has less control over the back button, splash screen and status bar.
* Bad, because the code calls the Capacitor app plugin for the back button in
  `Unlimitade Storage/src/main.tsx`, which a PWA cannot use (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Unlimitade Storage/package.json`, `Unlimitade Storage/capacitor.config.ts`,
`Unlimitade Storage/android/variables.gradle` and `Unlimitade Storage/android/app/src/main/java/com/unlimitade/storage/MainActivity.java`,
all first added in commit `2f066a1` (2026-03-28). The Capacitor version range in `package.json` is
7.0.0 or newer within major version 7. Capacitor major upgrades can change plugin APIs.
The original reasoning was not recorded; points marked (inferred) are reconstructed.
