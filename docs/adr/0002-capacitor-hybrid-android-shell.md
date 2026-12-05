# ADR-0002: Wrap a React web app as an Android app with Capacitor

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app is a single Android app. Its user interface is a React 19 single-page app built with Vite 6
(`Unlimitade Storage/package.json`, `Unlimitade Storage/vite.config.ts`). The app needs native
pieces: an Android back-button handler, a splash screen, a status bar and a persistent key-value
store. The Android project lives under `Unlimitade Storage/android/`, and the Capacitor settings are
in `Unlimitade Storage/capacitor.config.ts`.

## Decision
We use Capacitor 7 to wrap the built web app (the dist folder) in an Android WebView. The native project is
the Capacitor-generated Gradle project in `Unlimitade Storage/android/`.

## Alternatives Considered
### Alternative 1: Native Android with Kotlin and Jetpack Compose
- **Pros**: Full platform access. No WebView.
- **Cons**: A second UI code base. The web code would have to be rewritten.
- **Why not**: (inferred) The repository is built around React components, Tailwind and sql.js.
  A native rewrite was not needed for the features in scope.

### Alternative 2: React Native
- **Pros**: React skills carry over. Native components.
- **Cons**: Different component model. The Tailwind UI would be rewritten.
- **Why not**: (inferred) No React Native packages appear in `Unlimitade Storage/package.json`.

### Alternative 3: Progressive web app only
- **Pros**: No Android project to maintain.
- **Cons**: Less control over the back button, splash screen and status bar.
- **Why not**: (inferred) The code calls the Capacitor app plugin for the back button in
  `Unlimitade Storage/src/main.tsx`, which a PWA cannot use.

## Consequences
### Positive
- One web code base produces the app. The Android side needs little custom code
  (`Unlimitade Storage/android/app/src/main/java/com/unlimitade/storage/MainActivity.java` is an empty subclass of `BridgeActivity`).
- Capacitor plugins give the back button, preferences and splash screen.

### Negative
- The app depends on WebView behaviour. The code notes WebView quirks with content URI files
  in `Unlimitade Storage/src/hooks/use-upload.ts`.
- Native changes need `npm run cap:sync` after web changes (`Unlimitade Storage/package.json`).

### Risks
- Capacitor major version upgrades can change plugin APIs. The version range in `Unlimitade Storage/package.json` is 7.0.0 or newer within major version 7.
