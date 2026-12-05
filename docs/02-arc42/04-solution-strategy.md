# 4. Solution strategy

This section gives the main technology choices and how they meet the quality goals in section 1.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Packaging for Android | Capacitor 7 wraps a React web app in a WebView (one code base for UI and shell) | [ADR-0002](../04-adr/0002-capacitor-hybrid-android-shell.md) |
| User interface | React 19, react-router-dom 7 (`BrowserRouter`), Vite 6 build | (inferred) component model and fast dev build. `Unlimitade Storage/package.json` |
| Styling and UI parts | Tailwind CSS 4, class-variance-authority, clsx and tailwind-merge, lucide-react icons, sonner toasts, next-themes for light and dark mode | (inferred) utility CSS and ready UI pieces. `Unlimitade Storage/src/globals.css`, `Unlimitade Storage/src/components/ui/`, `Unlimitade Storage/src/lib/utils.ts` |
| Client state | zustand for the upload queue, React hooks for other state | Small shared state. [ADR-0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md), `Unlimitade Storage/src/stores/upload-store.ts` |
| File bytes | Telegram Bot API, the user's own bot and channel | No server, no storage cost. [ADR-0003](../04-adr/0003-telegram-bot-api-as-storage-backend.md) |
| Large files | 19 MB parts, with a `chunks` list per file | Telegram upload limit. [ADR-0005](../04-adr/0005-chunk-files-above-19-mb.md) |
| File index | sql.js in memory, saved to Capacitor Preferences after each write | SQL queries on the device. [ADR-0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md) |
| Secrets | AES-GCM 256 over the settings, key in Preferences | The token is not stored as plain text. [ADR-0006](../04-adr/0006-client-side-encryption-for-settings.md) |
| Thumbnails | Canvas resize to a 200 px WebP, uploaded as a Telegram photo | Grid view without full downloads. `Unlimitade Storage/src/lib/services/thumbnails.ts` |
| Mobile use | Bottom navigation, safe-area classes, Android back button handled in `main.tsx` | Simple mobile use (quality goal 3). `Unlimitade Storage/src/components/layout/mobile-nav.tsx` |

## Structure

The code is in layers. Pages and components call hooks. Hooks call services. Services call the
Telegram Bot API, sql.js or Preferences. Components do not call the Telegram API directly, except
`Unlimitade Storage/src/components/files/file-card.tsx` and `Unlimitade Storage/src/components/files/file-preview.tsx`,
which call the service layer for download URLs.

Startup order: the Android back-button listener is set, the database is initialised, and then React
renders (`Unlimitade Storage/src/main.tsx`). See [runtime scenario 1](06-runtime-view.md#scenario-1-app-start).

## How the quality goals are met

- **Security (goal 1):** encryption of the settings, HTTPS only, no backup, and the INTERNET
  permission as the only permission. See [section 8](08-crosscutting-concepts.md#security-configuration).
- **Reliability (goal 2):** split uploads with a part caption, and a file row written only after
  every part is sent. See [runtime scenario 2](06-runtime-view.md#scenario-2-upload-a-file).
- **Usability (goal 3):** the setup gate and the test button. See [runtime scenario 1](06-runtime-view.md#scenario-1-app-start).
- **Cost (goal 4):** the storage is Telegram, so the app runs no server.

**Evidence:** `Unlimitade Storage/package.json`, `Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/src/App.tsx`,
`Unlimitade Storage/src/lib/services/thumbnails.ts`, `Unlimitade Storage/src/stores/upload-store.ts`, `Unlimitade Storage/src/globals.css`
