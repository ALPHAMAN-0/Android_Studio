# 11. Risks and technical debt

This section lists the real risks and debt seen in the code, the most serious first. Each mitigation is
a suggestion, not a plan the team has agreed.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | Bot token appears in request URLs | `getMe`, `sendDocument`, `getFile` and file download URLs in `Unlimitade Storage/src/lib/services/telegram.ts` | Anyone who sees a request URL (proxy logs, crash reports, debugging tools) sees the token | Keep URLs out of logs and reports. Do not add URL logging. If a leak is suspected, revoke the token in Telegram and set a new one |
| R-02 | Token URL opened in a new window | `window.open` on the URL from `getFileUrl` in the grid card download (`Unlimitade Storage/src/components/files/file-card.tsx`). The comment in `Unlimitade Storage/src/components/files/file-preview.tsx` says token-bearing URLs stay out of history, which this path does not do | The token shows in WebView navigation and history | Download through `fetch` and a blob URL, as `Unlimitade Storage/src/components/files/file-preview.tsx` does |
| R-03 | Encryption key stored with the ciphertext | `unlimitade-ek` and `unlimitade-settings` both in Preferences (`Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/src/lib/services/settings.ts`) | Encryption gives limited protection on a compromised device | Store the key in the Android Keystore through a plugin ([ADR-0006](../04-adr/0006-client-side-encryption-for-settings.md) alternative 2) |
| R-04 | Index loss if app data is cleared | `allowBackup` is false. The index is only in Preferences ([ADR-0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md)) | Files stay in Telegram, but the app shows none of them | Add an export and import of the index, or a backup path. Document recovery steps |
| R-05 | Deletes leave Telegram messages behind | Deletes remove only `telegramMessageId` (`Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/pages/FolderPage.tsx`, `Unlimitade Storage/src/pages/FavoritesPage.tsx`). Part messages and thumbnail messages stay | The channel fills with unused messages. Storage grows | Delete all `chunks` message IDs and `thumbnailMessageId` too. Report failures |
| R-06 | Message deletion failures are hidden | An empty `catch` on `deleteMessage` in the page files | The user is not told about orphan messages | Show a warning or retry |
| R-07 | The database is re-saved in full | `saveDatabase` in `Unlimitade Storage/src/lib/services/database.ts` exports and encodes the whole database on each write | Slow saves for large libraries (inferred) | Use a native SQLite file, or batch the saves |
| R-08 | Large argument spread in byte conversion | The byte-to-string conversion passes the whole array as spread arguments to `fromCharCode` in `Unlimitade Storage/src/lib/services/database.ts` and `Unlimitade Storage/src/lib/services/crypto.ts` | May exceed JavaScript argument limits for big data (inferred) | Convert in a loop or in chunks |
| R-09 | Overlapping saves | Each write calls `saveDatabase` without a queue | The last write may store an older snapshot (inferred) | Serialise saves through a single queue |
| R-10 | No automated tests | No test script in `Unlimitade Storage/package.json`. `Unlimitade Storage/android/app/src/test/java/com/getcapacitor/myapp/ExampleUnitTest.java` asserts `4 == 2 + 2`. `Unlimitade Storage/android/app/src/androidTest/java/com/getcapacitor/myapp/ExampleInstrumentedTest.java` declares the package `com.getcapacitor.myapp`, which does not match the app ID `com.unlimitade.storage`. Both are template files | No regression check. The template instrumented test does not test this app | Add a test runner for the services. Remove or fix the Android template tests |
| R-11 | Dead code | `downloadFile` in `Unlimitade Storage/src/lib/services/telegram.ts` has no caller. `Unlimitade Storage/src/components/layout/sidebar.tsx` is not imported | Confusion. Extra code to maintain | Remove or wire in |
| R-12 | Logout not reachable | `logout` in `Unlimitade Storage/src/hooks/use-settings.ts` has no UI caller | Users cannot clear the token from the app | Add a settings action that calls `logout` |
| R-13 | `dateTaken` is never written | The upload code does not set it (`Unlimitade Storage/src/hooks/use-upload.ts`). Photos sort by upload time (`Unlimitade Storage/src/lib/services/database.ts`, `getPhotos`) | Photo order differs from capture time | Read the EXIF date for images, or drop the field |
| R-14 | Zoom disabled | `user-scalable=no` in the viewport tag of `Unlimitade Storage/index.html` | Hard for users with low vision to zoom | Allow zoom |
| R-15 | No content security policy | `Unlimitade Storage/index.html` has no CSP meta tag (inferred risk) | Less protection if injected content reaches the page | Add a CSP that allows only the app and the Telegram API host |
| R-16 | Root notes out of date | The root `README.md` and `ARCHITECTURE.md` name nodes such as `AppShell`, `Services` and `Pages` that are not folders in the repository | Misleading for new readers | Point those files to `docs/`, or update them |
| R-17 | Unused plugin dependency | `@capacitor/status-bar` is in `Unlimitade Storage/package.json`, but no file in `Unlimitade Storage/src/` or `Unlimitade Storage/capacitor.config.ts` uses it (checked by search) | Extra native code in the build, and a false picture of the app's features | Remove the dependency, or use it for the status bar style |
| R-18 | Historical secret in git history | Commit `ffe03b3` added a `.env` file that holds an `AUTH_API_KEY` value (name only recorded here). It is absent from the current tree (removed in `e99b7e4`). Commit `36aac15` also removed a key from an environment file | Anyone with a copy of the history can read the value | Treat the key as exposed: revoke or rotate it in the service that issued it. Do not rewrite history without the owner's decision |
| R-19 | Injected code in past commits | Commit `8fba436` removes a remote-eval backdoor from `Unlimitade Storage/capacitor.config.ts`. Commit `e99b7e4` removes injected files, including `.vscode` task and settings files and font assets. The current tree has no `eval`, `new Function`, install hooks or process spawning in `Unlimitade Storage/src/`, `Unlimitade Storage/package.json` or the Android app sources (checked by search) | A reader who checks out an old commit may run code that is no longer in the current tree | Build from the current tree only. Review new config and editor task files in each change |

## Secrets

The current tree holds no real secret that search found: there is no environment file, keystore or
`google-services.json` file (the last is optional and absent). Git history does hold an environment
file with an API key (see R-18). Its value is not copied here.

**Evidence:** `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/files/file-card.tsx`,
`Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/lib/services/database.ts`,
`Unlimitade Storage/src/hooks/use-settings.ts`, `Unlimitade Storage/capacitor.config.ts`, `Unlimitade Storage/index.html`,
git history (`ffe03b3`, `36aac15`, `8fba436`, `e99b7e4`)
