# 4. Solution strategy

| Concern | Choice | Why | Record |
|---------|--------|-----|--------|
| Platform | Capacitor 7 wrapper around a React web app | One code base for UI and Android shell | [ADR-0002](../adr/0002-capacitor-hybrid-android-shell.md) |
| UI framework | React 19, react-router-dom 7, Vite 6 | (inferred) Component model and fast dev build | `Unlimitade Storage/package.json` |
| Styling | Tailwind CSS 4, class-variance-authority, lucide-react icons, sonner toasts | (inferred) Utility CSS and ready UI pieces | `Unlimitade Storage/src/globals.css`, `Unlimitade Storage/src/components/ui/` |
| Client state | zustand for the upload queue, hooks for other state | Small shared state | [ADR-0004](../adr/0004-sql-js-database-persisted-in-preferences.md), `Unlimitade Storage/src/stores/upload-store.ts` |
| File storage | Telegram Bot API, user's own bot and channel | No server. Free storage | [ADR-0003](../adr/0003-telegram-bot-api-as-storage-backend.md) |
| Large files | 19 MB parts with a `chunks` list per file | Telegram upload limit | [ADR-0005](../adr/0005-chunk-files-above-19-mb.md) |
| File index | sql.js in memory, saved to Preferences | SQL queries on device | [ADR-0004](../adr/0004-sql-js-database-persisted-in-preferences.md) |
| Secrets | AES-GCM over settings, key in Preferences | Token not plain text | [ADR-0006](../adr/0006-client-side-encryption-for-settings.md) |
| Thumbnails | Canvas resize to 200 px WebP, uploaded as a photo | Grid view without full downloads | `Unlimitade Storage/src/lib/services/thumbnails.ts` |

## Structure
The code is in layers. Pages and components call hooks. Hooks call services. Services call the
Telegram Bot API, sql.js or Preferences. Components do not call the Telegram API directly, except
`Unlimitade Storage/src/components/files/file-card.tsx` and `Unlimitade Storage/src/components/files/file-preview.tsx`,
which call the service layer for download URLs.

Startup order: the Android back-button listener is set, the database is initialised, and then React renders
(`Unlimitade Storage/src/main.tsx`).
