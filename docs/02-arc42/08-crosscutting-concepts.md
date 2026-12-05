# 8. Crosscutting concepts

This section describes the concepts that apply across the app: security, persistence, errors, state
and routing. Each concept lists its source files.

## Authentication and secrets

- There are no user accounts, logins or sessions in the app.
- The user provides a Telegram bot token. The app checks it with `getMe` before saving
  (`Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/setup/setup-wizard.tsx`).
- The token and channel ID are saved as encrypted JSON (see [ADR-0006](../04-adr/0006-client-side-encryption-for-settings.md)).
- The token is part of every Telegram request URL, as the Bot API requires. See [section 11](11-risks-and-technical-debt.md), R-01.

## Encryption

- AES-GCM 256 with a 12-byte random IV per encryption (`Unlimitade Storage/src/lib/services/crypto.ts`).
- The key is created once per install and stored in Preferences under `unlimitade-ek`.
- Only the settings value is encrypted. The file index (`unlimitade-db`) is stored as plain base64 SQLite.

## Input validation

- File names: control characters and the characters `< > : " / \ | ? *` are removed. Empty, `.` and `..`
  names are rejected. Names over 255 characters are rejected (`Unlimitade Storage/src/lib/utils.ts`).
- Uploads: empty files are rejected, and a batch over 20 files is rejected (`Unlimitade Storage/src/hooks/use-upload.ts`).
- Search: the type filter is one of images, videos, audio, PDFs or all (`Unlimitade Storage/src/pages/SearchPage.tsx`).
- SQL: queries use `?` placeholders for values (`Unlimitade Storage/src/lib/services/database.ts`). The search
  type filter is fixed text in the code, not user input.
- Setup: the Save button needs both token and channel ID to be non-empty
  (`Unlimitade Storage/src/components/setup/setup-wizard.tsx`). The token is not checked for format beyond the `getMe` call.

## Error handling

- Uploads: each file has a status and an error message in the upload store (`Unlimitade Storage/src/stores/upload-store.ts`).
- Chunk uploads show which part failed, for example "Upload failed (part 2)" (`Unlimitade Storage/src/lib/services/telegram.ts`).
- Message deletion ignores errors through an empty `catch` handler in the three page files (DrivePage, FolderPage, FavoritesPage).
- Settings decrypt errors fall back to reading the legacy plain value (`Unlimitade Storage/src/lib/services/settings.ts`).
- Background token check: a failed result shows a toast. A network error is ignored (`Unlimitade Storage/src/hooks/use-settings.ts`).
- Toasts use sonner (`Unlimitade Storage/src/components/ui/sonner.tsx`).

## Logging

Not applicable: the app writes no logs of its own. It uses no logging library, and debug output is not configured.

## Persistence

- sql.js in memory, exported after each write to Preferences ([ADR-0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md)).
- Tables: `folders` and `files`. The `files` table has a `chunks` column (JSON text) and the thumbnail and
  message IDs. Indexes on folder, image, favourite and parent ID (`Unlimitade Storage/src/lib/services/database.ts`).
- Schema changes use `CREATE TABLE IF NOT EXISTS`. The `chunks` column is added with an `ALTER TABLE`
  statement in a `try` block, which is ignored if the column already exists.
- IDs are 32 hex characters from `crypto.getRandomValues` (`Unlimitade Storage/src/lib/utils.ts`).
- Deleting a folder moves its files and subfolders to the root, instead of deleting them
  (`deleteFolder` in `Unlimitade Storage/src/lib/services/database.ts`).

## State management

- Global upload queue: zustand store (`Unlimitade Storage/src/stores/upload-store.ts`).
- Lists: `useFiles`, `usePhotos` and `useFavorites` read from the database and refresh with `mutate`
  (`Unlimitade Storage/src/hooks/use-files.ts`).
- Settings: `useSettings` loads once at start (`Unlimitade Storage/src/hooks/use-settings.ts`).

## Routing and navigation

- React Router with `BrowserRouter`. Until a token and channel are saved, every route redirects to `/setup`.
  After setup, unknown routes redirect to `/drive` (`Unlimitade Storage/src/App.tsx`).
- Routes: `/drive`, `/drive/:folderId`, `/photos`, `/favorites`, `/search`.
- Bottom navigation with Drive, Photos, Favorites and Search (`Unlimitade Storage/src/components/layout/mobile-nav.tsx`).
- The Android back button goes back in history, or exits the app when there is no history (`Unlimitade Storage/src/main.tsx`).

## Theming and UI

- `next-themes` with system default and class-based dark mode (`Unlimitade Storage/src/App.tsx`).
- Mobile layout with safe-area classes (`Unlimitade Storage/src/components/layout/mobile-nav.tsx`).

## Internationalisation

Not applicable: the UI text is English and hard-coded in the components. No translation library is used.

## Offline behaviour

Not applicable as a feature: no offline cache exists. The file index is local, so the file list works
offline, but downloads and uploads need network access.

## Security configuration

- Cleartext HTTP is off for all connections (`Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`).
- Android backup is off (`Unlimitade Storage/android/app/src/main/AndroidManifest.xml`).
- The app asks for one permission: INTERNET (`Unlimitade Storage/android/app/src/main/AndroidManifest.xml`).
- The `FileProvider` is declared with `exported` false. Its paths are in `Unlimitade Storage/android/app/src/main/res/xml/file_paths.xml`.
- Mixed content is off in the Capacitor settings (`Unlimitade Storage/capacitor.config.ts`).

**Evidence:** `Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/src/lib/services/settings.ts`,
`Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/lib/services/telegram.ts`,
`Unlimitade Storage/src/hooks/use-settings.ts`, `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/App.tsx`,
`Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/android/app/src/main/AndroidManifest.xml`
