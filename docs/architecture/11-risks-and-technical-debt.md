# 11. Risks and technical debt

Each item is seen in the code. The mitigation is a suggestion, not a plan the team has agreed.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | Bot token appears in request URLs | `getMe`, `sendDocument`, `getFile` and file download URLs in `Unlimitade Storage/src/lib/services/telegram.ts` | Anyone who sees a request URL (proxy logs, crash reports, debugging tools) sees the token | Keep URLs out of logs and reports. Do not add URL logging. If a leak is suspected, revoke the token in Telegram and set a new one |
| R-02 | Token URL opened in a new window | A window open call in `Unlimitade Storage/src/components/files/file-card.tsx`. The comment in `Unlimitade Storage/src/components/files/file-preview.tsx` says the token URL is kept out of history, which this path does not do | Token shows in WebView navigation and history | Download through `fetch` and a blob URL, as `Unlimitade Storage/src/components/files/file-preview.tsx` does |
| R-03 | Encryption key stored with ciphertext | `unlimitade-ek` and `unlimitade-settings` both in Preferences (`Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/src/lib/services/settings.ts`) | Encryption gives limited protection on a compromised device | Store the key in the Android Keystore through a plugin (ADR-0006 alternative 2) |
| R-04 | Index loss if app data is cleared | `allowBackup` is false. Index is only in Preferences (ADR-0004) | Files stay in Telegram, but the app shows none of them | Add an export and import of the index, or a backup path. Document recovery steps |
| R-05 | Deletes leave Telegram messages behind | Deletes remove only `telegramMessageId` (`Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/pages/FolderPage.tsx`, `Unlimitade Storage/src/pages/FavoritesPage.tsx`). Part messages and thumbnail messages stay | Channel fills with unused messages. Storage grows | Delete all `chunks` message IDs and `thumbnailMessageId` too. Report failures |
| R-06 | Message deletion failures are hidden | An empty catch handler on `deleteMessage` in the page files | User is not told about orphan messages | Show a warning or retry |
| R-07 | Database is re-saved in full | `saveDatabase` in `Unlimitade Storage/src/lib/services/database.ts` exports and encodes the whole database on each write | Slow saves for large libraries (inferred) | Use a native SQLite file or batch the saves |
| R-08 | Large argument spread in byte conversion | The byte-to-string conversion passes the whole array as spread arguments to `fromCharCode` in `Unlimitade Storage/src/lib/services/database.ts` and `Unlimitade Storage/src/lib/services/crypto.ts` | May exceed JavaScript argument limits for big data (inferred) | Convert in a loop or in chunks |
| R-09 | Overlapping saves | Each write calls `saveDatabase` without a queue | Last write may store an older snapshot (inferred) | Serialise saves through a single queue |
| R-10 | No automated tests | No test script in `Unlimitade Storage/package.json`. `Unlimitade Storage/android/app/src/test/java/com/getcapacitor/myapp/ExampleUnitTest.java` asserts 2 + 2. `Unlimitade Storage/android/app/src/androidTest/java/com/getcapacitor/myapp/ExampleInstrumentedTest.java` expects package com.getcapacitor.app, but the app ID is com.unlimitade.storage. Both are template files | No regression check. The template instrumented test would not match the app | Add a test runner for the services. Remove or fix the Android template tests |
| R-11 | Dead code | `downloadFile` in `Unlimitade Storage/src/lib/services/telegram.ts` has no caller. `Unlimitade Storage/src/components/layout/sidebar.tsx` is not imported | Confusion. Extra code to maintain | Remove or wire in |
| R-12 | Logout not reachable | `logout` in `Unlimitade Storage/src/hooks/use-settings.ts` has no UI caller | Users cannot clear the token from the app | Add a settings action that calls `logout` |
| R-13 | `dateTaken` is never written | Upload code does not set it (`Unlimitade Storage/src/hooks/use-upload.ts`). Photos sort by upload time (`Unlimitade Storage/src/pages/PhotosPage.tsx`) | Photo order differs from capture time | Read the EXIF date for images, or drop the field |
| R-14 | Zoom disabled | `user-scalable=no` in the viewport tag of `Unlimitade Storage/index.html` | Hard for users with low vision to zoom | Allow zoom |
| R-15 | No content security policy | `Unlimitade Storage/index.html` has no CSP meta tag (inferred risk) | Less protection if injected content reaches the page | Add a CSP that allows only the app and the Telegram API host |
| R-16 | Root notes out of date | Root `README.md` and `ARCHITECTURE.md` name nodes such as `AppShell` and `Services` that are not folders in the repo | Misleading for new readers | Point those files to `docs/` or update them |

## Secrets
No real secret is committed. A scan of the repository for common key patterns found none. The
repository has no environment file, keystore or google-services.json file (the last is optional and absent).
