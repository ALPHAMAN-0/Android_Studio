# 5. Building block view

This section shows the main parts of the app and what each one is responsible for. The C4 diagrams are
in the [C4 model](../03-c4-model/README.md).

## Level 1: whole system

The app has an Android shell that hosts the web app, and the web app uses three services and two
storage targets. [C4 Level 2: Container](../03-c4-model/02-container.md) draws the same blocks.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Android Shell | Native app, WebView host, manifest, Gradle build | `Unlimitade Storage/android/` |
| Web App | Routes, pages, components, hooks, state, services | `Unlimitade Storage/src/` |
| Services layer | Telegram calls, database, settings, encryption, thumbnails | `Unlimitade Storage/src/lib/services/` |
| Telegram Bot API | External file storage (not in the repository) | `Unlimitade Storage/src/lib/services/telegram.ts` (client code only) |
| Device Preferences | Device key-value store, provided by Capacitor (not in the repository) | `Unlimitade Storage/src/lib/services/settings.ts`, `Unlimitade Storage/src/lib/services/database.ts` |

## Level 2: Web App

[C4 Level 3: Component](../03-c4-model/03-component.md) draws the same parts with their technology.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Bootstrap | Back button, database start, first render | `Unlimitade Storage/src/main.tsx` |
| Router and layout | Route table, setup gate, layout with bottom navigation and upload progress | `Unlimitade Storage/src/App.tsx` |
| Pages | One screen per route: setup, drive, folder, photos, favourites, search | `Unlimitade Storage/src/pages/` |
| File components | Grid, card, preview, icons, folder card | `Unlimitade Storage/src/components/files/` |
| Layout components | Top bar, breadcrumbs, bottom nav, add button, theme toggle | `Unlimitade Storage/src/components/layout/` |
| Setup wizard | Token and channel form, test button, setup steps | `Unlimitade Storage/src/components/setup/setup-wizard.tsx` |
| Upload component | Progress list for uploads | `Unlimitade Storage/src/components/upload/upload-progress.tsx` |
| UI primitives | Button, dialog, input, sheet, tooltip and others | `Unlimitade Storage/src/components/ui/` |
| Hooks | Settings, files, search, upload | `Unlimitade Storage/src/hooks/` |
| Upload store | Upload queue state with status and progress | `Unlimitade Storage/src/stores/upload-store.ts` |
| Services | Telegram, database, settings, crypto, thumbnails | `Unlimitade Storage/src/lib/services/` |
| Types | Shared TypeScript types for files, folders, uploads and settings | `Unlimitade Storage/src/types/index.ts` |
| Utilities | Class merge, size format, name sanitising, random IDs | `Unlimitade Storage/src/lib/utils.ts` |

## Important interfaces

- **Services to hooks:** the hooks call the service functions directly. Each service exports plain
  async functions (for example `uploadFile`, `uploadChunk`, `downloadChunkedFile` in
  `Unlimitade Storage/src/lib/services/telegram.ts`).
- **Database to Preferences:** `saveDatabase` in `Unlimitade Storage/src/lib/services/database.ts`
  writes the whole database blob after each change.

## Notes

- `Unlimitade Storage/src/components/layout/sidebar.tsx` is not imported by any file (checked by search of the imports).
- `downloadFile` in `Unlimitade Storage/src/lib/services/telegram.ts` has no caller (checked by search).
- The root `README.md` and `ARCHITECTURE.md` name nodes such as `AppShell`, `Services` and `Pages`. Those are not
  folders in the repository. The folders are the ones in the tables above (see [section 11](11-risks-and-technical-debt.md), R-16).

**Evidence:** `Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/src/pages/`,
`Unlimitade Storage/src/components/`, `Unlimitade Storage/src/hooks/`, `Unlimitade Storage/src/lib/services/`,
`Unlimitade Storage/src/types/index.ts`
