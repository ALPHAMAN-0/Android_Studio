# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    android["Android shell"] --> web["Web app in src"]
    web --> services["Services layer"]
    services --> tg["Telegram Bot API"]
    services --> prefs["Capacitor Preferences"]
    services --> sql["sql.js database"]
    sql --> prefs
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Android shell | Native app, WebView host, manifest, Gradle build | `Unlimitade Storage/android/` |
| Web app | Routes, pages, components, hooks, state | `Unlimitade Storage/src/` |
| Services layer | Telegram calls, database, settings, encryption, thumbnails | `Unlimitade Storage/src/lib/services/` |
| Telegram Bot API | External file storage (not in repo) | `Unlimitade Storage/src/lib/services/telegram.ts` |
| Preferences | Device key-value store, provided by Capacitor (not in repo) | `Unlimitade Storage/src/lib/services/settings.ts` |

## Level 2: web app

```mermaid
flowchart TD
    main["Bootstrap main.tsx"] --> app["Router App.tsx"]
    app --> pages["Pages"]
    pages --> comps["Components files and layout"]
    pages --> hooks["Hooks"]
    comps --> hooks
    hooks --> stores["Zustand upload store"]
    hooks --> services["Services"]
    services --> tgsvc["telegram.ts"]
    services --> dbsvc["database.ts"]
    services --> cryptosvc["crypto.ts and settings.ts"]
    services --> thumbsvc["thumbnails.ts"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bootstrap | Back button, database init, render | `Unlimitade Storage/src/main.tsx` |
| Router | Route table, setup gate, layout with bottom nav and upload progress | `Unlimitade Storage/src/App.tsx` |
| Pages | One screen per route: setup, drive, folder, photos, favourites, search | `Unlimitade Storage/src/pages/` |
| File components | Grid, card, preview, icons, folder card | `Unlimitade Storage/src/components/files/` |
| Layout components | Top bar, breadcrumbs, bottom nav, add button, theme toggle, sidebar | `Unlimitade Storage/src/components/layout/` |
| Setup component | Token and channel form, test button, setup steps | `Unlimitade Storage/src/components/setup/setup-wizard.tsx` |
| Upload component | Progress list for uploads | `Unlimitade Storage/src/components/upload/upload-progress.tsx` |
| UI primitives | Button, dialog, input, sheet, tooltip and others | `Unlimitade Storage/src/components/ui/` |
| Hooks | Settings, files, search, upload | `Unlimitade Storage/src/hooks/` |
| Upload store | Upload queue state with status and progress | `Unlimitade Storage/src/stores/upload-store.ts` |
| Services | Telegram, database, settings, crypto, thumbnails | `Unlimitade Storage/src/lib/services/` |
| Types | Shared TypeScript types for files, folders, settings | `Unlimitade Storage/src/types/index.ts` |
| Utilities | Class merge, size format, name sanitising, IDs | `Unlimitade Storage/src/lib/utils.ts` |

## Notes
- `Unlimitade Storage/src/components/layout/sidebar.tsx` is not imported by any file (checked by reading imports).
- `downloadFile` in `Unlimitade Storage/src/lib/services/telegram.ts` has no caller.
