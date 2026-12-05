# Requirements traceability matrix

Last updated: 2026-12-05.

## Where the requirements come from
The repository has no requirements document and no issue tracker files. The README has a diagram
only. Requirements were inferred from the code, the setup screen text and comments in the source.
Each row names its source. Where a requirement is taken from a file in the repo, the source column
gives that file.

## Status legend
| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading shows |
| `Partial` | Some of the requirement is in the code. A gap is listed in the Gaps section |
| `Not implemented` | Described but missing in code |
| `Unverified` | Cannot tell from static reading (for example, a build result) |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Connect the app to a Telegram bot and a private channel | `Unlimitade Storage/src/components/setup/setup-wizard.tsx` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-telegram-bot-api-as-storage-backend.md) | `Unlimitade Storage/src/components/setup/setup-wizard.tsx`, `Unlimitade Storage/src/lib/services/settings.ts` | None (no automated test) | Implemented |
| FR-02 | Test the bot token before saving it | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/setup/setup-wizard.tsx` | None (no automated test) | Implemented |
| FR-03 | Send the user to setup until a token and channel are saved | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/hooks/use-settings.ts` | None (no automated test) | Implemented |
| FR-04 | Upload a file of 19 MB or less as one Telegram document | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-chunk-files-above-19-mb.md) | `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts` | None (no automated test) | Implemented |
| FR-05 | Upload a file larger than 19 MB in parts and record every part | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-chunk-files-above-19-mb.md) | `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts` | None (no automated test) | Implemented |
| FR-06 | Join the parts of a split file for preview and download | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-chunk-files-above-19-mb.md) | `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/files/file-preview.tsx` | None (no automated test) | Implemented |
| FR-07 | Accept at most 20 files per upload batch and reject empty files | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Unlimitade Storage/src/hooks/use-upload.ts` | None (no automated test) | Implemented |
| FR-08 | Show progress and status for each upload | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Unlimitade Storage/src/stores/upload-store.ts`, `Unlimitade Storage/src/components/upload/upload-progress.tsx`, `Unlimitade Storage/src/hooks/use-upload.ts` | None (no automated test) | Implemented |
| FR-09 | Create, rename and delete folders. Deleting a folder moves its files and subfolders to the root | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-sql-js-database-persisted-in-preferences.md) | `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/pages/FolderPage.tsx` | None (no automated test) | Implemented |
| FR-10 | Browse folders with a breadcrumb path | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Unlimitade Storage/src/pages/FolderPage.tsx`, `Unlimitade Storage/src/components/layout/breadcrumbs.tsx`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Implemented |
| FR-11 | Rename a file | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/lib/utils.ts` | None (no automated test) | Implemented |
| FR-12 | Delete a file and its Telegram messages | Inferred from code | [§6](../architecture/06-runtime-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/lib/services/telegram.ts` | None (no automated test) | Partial |
| FR-13 | Mark and unmark favourites and list them | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Unlimitade Storage/src/pages/FavoritesPage.tsx`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Implemented |
| FR-14 | Show photos and videos in one view, sorted by date | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Unlimitade Storage/src/pages/PhotosPage.tsx`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Partial |
| FR-15 | Search files by name, type and date range | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Unlimitade Storage/src/pages/SearchPage.tsx`, `Unlimitade Storage/src/hooks/use-search.ts`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Implemented |
| FR-16 | Show image thumbnails in the file grid | Inferred from code | [§4](../architecture/04-solution-strategy.md) | `Unlimitade Storage/src/lib/services/thumbnails.ts`, `Unlimitade Storage/src/components/files/file-card.tsx` | None (no automated test) | Implemented |
| FR-17 | Preview images and videos full screen, with previous and next | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Unlimitade Storage/src/components/files/file-preview.tsx` | None (no automated test) | Implemented |
| FR-18 | Download a file to the device | Inferred from code | [§6](../architecture/06-runtime-view.md) | `Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/components/files/file-card.tsx` | None (no automated test) | Partial |
| FR-19 | Warn the user when the saved bot token is revoked | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `Unlimitade Storage/src/hooks/use-settings.ts` | None (no automated test) | Implemented |
| FR-20 | Log out and clear the saved token and channel | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `Unlimitade Storage/src/hooks/use-settings.ts`, `Unlimitade Storage/src/lib/services/settings.ts` | None (no automated test) | Partial |
| FR-21 | Switch between light and dark theme | Another repo file: `Unlimitade Storage/src/components/layout/theme-toggle.tsx` | [§8](../architecture/08-crosscutting-concepts.md) | `Unlimitade Storage/src/components/layout/theme-toggle.tsx`, `Unlimitade Storage/src/App.tsx` | None (no automated test) | Implemented |
| FR-22 | Keep the file index across app restarts | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-sql-js-database-persisted-in-preferences.md) | `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/main.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Store the bot token and channel ID encrypted on the device | Inferred from code | [ADR-0006](../adr/0006-client-side-encryption-for-settings.md), [§8](../architecture/08-crosscutting-concepts.md) | `Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/src/lib/services/settings.ts` | None (no automated test) | Partial |
| NFR-02 | Allow HTTPS only, with no cleartext traffic | `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml` | [§8](../architecture/08-crosscutting-concepts.md) | `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`, `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | None (no automated test) | Implemented |
| NFR-03 | Do not back up app data to the cloud or a computer | `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | [§11](../architecture/11-risks-and-technical-debt.md) | `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | None (no automated test) | Implemented |
| NFR-04 | Support Android 6.0 and later, and target Android 15 (SDK 35) | `Unlimitade Storage/android/variables.gradle` | [§7](../architecture/07-deployment-view.md) | `Unlimitade Storage/android/variables.gradle`, `Unlimitade Storage/android/app/build.gradle` | None (no automated test) | Implemented |
| NFR-05 | Build with pinned tool versions | `Unlimitade Storage/package-lock.json` | [§7](../architecture/07-deployment-view.md) | `Unlimitade Storage/package-lock.json`, `Unlimitade Storage/android/gradle/wrapper/gradle-wrapper.properties` | None (no automated test) | Implemented |
| NFR-06 | Keep the Telegram token out of URLs the user can see | `Unlimitade Storage/src/components/files/file-preview.tsx` (comment on token-free history) | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/components/files/file-card.tsx` | None (no automated test) | Partial |
| NFR-07 | Pass the type check and the production build | `Unlimitade Storage/package.json` | [§7](../architecture/07-deployment-view.md) | `Unlimitade Storage/package.json`, `Unlimitade Storage/tsconfig.json`, `Unlimitade Storage/vite.config.ts` | None (no automated test) | Unverified |

## Coverage summary
- Requirements: 29 in total (22 FR, 7 NFR).
- With automated tests: 0. No test script exists, and the Android test files are unrelated template files.
- Implemented: 22 (18 FR, 4 NFR).
- Partial: 6 (4 FR: FR-12, FR-14, FR-18, FR-20; 2 NFR: NFR-01, NFR-06).
- Not implemented: 0. FR-20 has a hook function but no UI caller, so it is Partial.
- Unverified: 1 (NFR-07).

## Gaps
Requirements without automated tests: all 29. There is no test runner configured.

Requirements that are partial or missing:
- FR-12: Deleting a file removes its first message only. Part messages and the thumbnail message stay in the channel (`Unlimitade Storage/src/lib/services/telegram.ts` has no helper for them).
- FR-14: Photos are sorted by upload time, because `dateTaken` is never set during upload (`Unlimitade Storage/src/hooks/use-upload.ts`).
- FR-18: The grid download in `Unlimitade Storage/src/components/files/file-card.tsx` opens the token-bearing URL in a new window.
- FR-20: `logout` in `Unlimitade Storage/src/hooks/use-settings.ts` has no UI caller.
- NFR-01: The encryption key is in the same store as the encrypted settings.
- NFR-06: Token-bearing URLs are used in `Unlimitade Storage/src/lib/services/telegram.ts` and `Unlimitade Storage/src/components/files/file-card.tsx`.

Documented features missing from the code: none. The root `README.md` and `ARCHITECTURE.md` describe the structure, and the code matches the folder names they use for `Unlimitade Storage/`. Their diagram nodes (`AppShell`, `Services` and others) are not folders, see arc42 section 11, R-16.
