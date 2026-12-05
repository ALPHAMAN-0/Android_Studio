---
status: accepted
date: 2026-03-28
decision-makers: project maintainers
---

# Keep the file index in sql.js and persist it in Capacitor Preferences

## Context and Problem Statement

The app must list folders, files and favourites, and search them by name, type and date. The file
bytes are in Telegram ([ADR-0003](0003-telegram-bot-api-as-storage-backend.md)), so the app keeps
only metadata, and that metadata needs SQL queries (`Unlimitade Storage/src/lib/services/database.ts`).
The app has no server database. Where should the metadata live, and how should it be stored?

## Decision Drivers

* SQL queries on the device, without a server
* A storage option that works on Android with the Capacitor plugins already in use
* The index must survive app restarts

## Considered Options

* sql.js (SQLite compiled to WebAssembly) in memory, saved to Capacitor Preferences
* Capacitor SQLite plugin (native SQLite)
* IndexedDB or localStorage
* Store the index in the Telegram channel

## Decision Outcome

Chosen option: "sql.js in memory, saved to Capacitor Preferences", because it gives real SQL with
indexes and uses only the Preferences store that the app already needs. The database runs in
memory (`Unlimitade Storage/public/sql-wasm.wasm`). After each write, the whole database is exported,
encoded as base64 and stored under the `unlimitade-db` key in Capacitor Preferences. The database is
loaded from that key when the app starts, before the first render (`Unlimitade Storage/src/main.tsx`).

### Consequences

* Good, because the app has SQL with indexes on folder, image, favourite and parent folder
  (`Unlimitade Storage/src/lib/services/database.ts`).
* Good, because Preferences is a standard Capacitor store and works on Android.
* Bad, because the whole database is rewritten on every change, so its size grows with the number
  of files.
* Bad, because Preferences is not designed for large values.

### Confirmation

`Unlimitade Storage/package.json` lists `sql.js` and no native SQLite plugin. All database access goes
through the functions in `Unlimitade Storage/src/lib/services/database.ts`. The startup order in
`Unlimitade Storage/src/main.tsx` initialises the database before rendering. A switch to native SQLite
needs a new ADR.

## Pros and Cons of the Options

### Capacitor SQLite plugin (native SQLite)

* Good, because the database is a native file on disk, is faster for large data, and writes do not
  copy the whole database.
* Bad, because it is another native plugin to install and sync.
* Bad, because no native SQLite plugin is listed in `Unlimitade Storage/package.json` (inferred).

### IndexedDB or localStorage

* Good, because it is built into the WebView and needs no WebAssembly.
* Bad, because there is no SQL, so querying by many fields needs custom code.
* Bad, because the search and folder queries are SQL statements in
  `Unlimitade Storage/src/lib/services/database.ts` (inferred).

### Store the index in the Telegram channel

* Good, because there is no local state, and the index would survive reinstalls.
* Bad, because it is slow to read and needs a search over messages and more API calls.
* Bad, because the Telegram Bot API does not offer a simple query over channel messages (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/main.tsx` and
`Unlimitade Storage/package.json`, first added in commit `2f066a1` (2026-03-28). Risks: data is lost if
the app data is cleared or the app is uninstalled, because `allowBackup` is false
(`Unlimitade Storage/android/app/src/main/AndroidManifest.xml`). The base64 conversion spreads the byte
array into `fromCharCode` for a large database, which may exceed JavaScript argument limits (inferred).
Two saves that run close together could finish out of order (inferred).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
