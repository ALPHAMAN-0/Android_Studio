# ADR-0004: Keep the file index in sql.js and persist it in Capacitor Preferences

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app must list folders, files and favourites, and search them by name, type and date. The file
bytes are in Telegram (ADR-0003), so the app keeps only metadata. The metadata needs SQL queries
(`Unlimitade Storage/src/lib/services/database.ts`). The app has no server database.

## Decision
We run SQLite in memory with sql.js (WebAssembly build, `Unlimitade Storage/public/sql-wasm.wasm`).
After each write, the whole database is exported, encoded as base64 and stored under the
`unlimitade-db` key in Capacitor Preferences. The database is loaded from that key when the app starts,
before the first render (`Unlimitade Storage/src/main.tsx`).

## Alternatives Considered
### Alternative 1: Capacitor SQLite plugin (native SQLite)
- **Pros**: Native file on disk. Faster for large data. Writes do not copy the whole database.
- **Cons**: Another native plugin to install and sync.
- **Why not**: (inferred) No native SQLite plugin is listed in `Unlimitade Storage/package.json`.

### Alternative 2: IndexedDB or localStorage
- **Pros**: Built into the WebView. No WebAssembly.
- **Cons**: No SQL. Querying by many fields needs custom code.
- **Why not**: (inferred) The search and folder queries are SQL statements in `Unlimitade Storage/src/lib/services/database.ts`.

### Alternative 3: Store the index in the Telegram channel
- **Pros**: No local state. The index would survive reinstalls.
- **Cons**: Slow to read. Needs a search over messages and more API calls.
- **Why not**: (inferred) Not in the code. The Telegram Bot API does not offer a simple query over channel messages.

## Consequences
### Positive
- Real SQL with indexes on folder, image, favourite and parent folder
  (`Unlimitade Storage/src/lib/services/database.ts`).
- Preferences is a standard Capacitor store, which works on Android.

### Negative
- The whole database is rewritten on every change. Its size grows with the number of files.
- Preferences is not designed for large values.

### Risks
- Data loss if the app data is cleared or the app is uninstalled, because `allowBackup` is false
  (`Unlimitade Storage/android/app/src/main/AndroidManifest.xml`).
- The base64 conversion spreads the byte array into fromCharCode (in `Unlimitade Storage/src/lib/services/database.ts`). For a large database
  this spread may exceed JavaScript argument limits (inferred).
- Each save reads the full database and sends it to Preferences. Two saves that run close together
  could finish out of order (inferred).
