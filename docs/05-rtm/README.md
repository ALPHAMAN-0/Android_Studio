# Requirements Traceability Matrix

Last updated: 2026-12-06, traced against the source as of commit `8a49e5d`. The repository has no
requirements document and no issue tracker files, and the README has only a diagram. The requirements
below were inferred from the code, the setup screen text and comments in the source. Each row names its
source. Where a requirement is taken from a file in the repository, the Source column gives that file.
Requirements marked "Inferred from code" describe behaviour the code clearly implements.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Connect the app to a Telegram bot and a private channel | `Unlimitade Storage/src/components/setup/setup-wizard.tsx` | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-telegram-bot-api-as-storage-backend.md) | `Unlimitade Storage/src/components/setup/setup-wizard.tsx`, `Unlimitade Storage/src/lib/services/settings.ts` | None (no automated test) | Implemented |
| FR-02 | Test the bot token before saving it | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [C4 Level 3](../03-c4-model/03-component.md) | `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/setup/setup-wizard.tsx` | None (no automated test) | Implemented |
| FR-03 | Send the user to setup until a token and channel are saved | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/hooks/use-settings.ts` | None (no automated test) | Implemented |
| FR-04 | Upload a file of 19 MB or less as one Telegram document | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-chunk-files-above-19-mb.md) | `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts` | None (no automated test) | Implemented |
| FR-05 | Upload a file larger than 19 MB in parts and record every part | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-chunk-files-above-19-mb.md) | `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts` | None (no automated test) | Implemented |
| FR-06 | Join the parts of a split file for preview and download | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-chunk-files-above-19-mb.md) | `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/files/file-preview.tsx` | None (no automated test) | Implemented |
| FR-07 | Accept at most 20 files per upload batch and reject empty files | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `Unlimitade Storage/src/hooks/use-upload.ts` | None (no automated test) | Implemented |
| FR-08 | Show progress and status for each upload | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§5](../02-arc42/05-building-block-view.md) | `Unlimitade Storage/src/stores/upload-store.ts`, `Unlimitade Storage/src/components/upload/upload-progress.tsx`, `Unlimitade Storage/src/hooks/use-upload.ts` | None (no automated test) | Implemented |
| FR-09 | Create, rename and delete folders. Deleting a folder moves its files and subfolders to the root | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md) | `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/pages/FolderPage.tsx` | None (no automated test) | Implemented |
| FR-10 | Browse folders with a breadcrumb path | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Unlimitade Storage/src/pages/FolderPage.tsx`, `Unlimitade Storage/src/components/layout/breadcrumbs.tsx`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Implemented |
| FR-11 | Rename a file | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/lib/utils.ts` | None (no automated test) | Implemented |
| FR-12 | Delete a file and its Telegram messages | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/lib/services/telegram.ts` | None (no automated test) | Partial |
| FR-13 | Mark and unmark favourites and list them | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Unlimitade Storage/src/pages/FavoritesPage.tsx`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Implemented |
| FR-14 | Show photos and videos in one view, sorted by date | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/pages/PhotosPage.tsx`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Partial |
| FR-15 | Search files by name, type and date range | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `Unlimitade Storage/src/pages/SearchPage.tsx`, `Unlimitade Storage/src/hooks/use-search.ts`, `Unlimitade Storage/src/lib/services/database.ts` | None (no automated test) | Implemented |
| FR-16 | Show image thumbnails in the file grid | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [C4 Level 3](../03-c4-model/03-component.md) | `Unlimitade Storage/src/lib/services/thumbnails.ts`, `Unlimitade Storage/src/components/files/file-card.tsx` | None (no automated test) | Implemented |
| FR-17 | Preview images and videos full screen, with previous and next | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `Unlimitade Storage/src/components/files/file-preview.tsx` | None (no automated test) | Implemented |
| FR-18 | Download a file to the device | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/components/files/file-card.tsx` | None (no automated test) | Partial |
| FR-19 | Warn the user when the saved bot token is revoked | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) | `Unlimitade Storage/src/hooks/use-settings.ts` | None (no automated test) | Implemented |
| FR-20 | Log out and clear the saved token and channel | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/hooks/use-settings.ts`, `Unlimitade Storage/src/lib/services/settings.ts` | None (no automated test) | Partial |
| FR-21 | Switch between light and dark theme | `Unlimitade Storage/src/components/layout/theme-toggle.tsx` (another repository file) | [§8](../02-arc42/08-crosscutting-concepts.md) | `Unlimitade Storage/src/components/layout/theme-toggle.tsx`, `Unlimitade Storage/src/App.tsx` | None (no automated test) | Implemented |
| FR-22 | Keep the file index across app restarts | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md) | `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/main.tsx` | None (no automated test) | Implemented |
| FR-23 | The Android back button goes back in the app history, and exits the app when there is no history | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§6](../02-arc42/06-runtime-view.md) | `Unlimitade Storage/src/main.tsx` | None (no automated test) | Implemented |
| FR-24 | Files uploaded from a folder page are stored in that folder | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/pages/FolderPage.tsx`, `Unlimitade Storage/src/pages/DrivePage.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Store the bot token and channel ID encrypted on the device | Inferred from code | [ADR-0006](../04-adr/0006-client-side-encryption-for-settings.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/src/lib/services/settings.ts` | None (no automated test) | Partial |
| NFR-02 | Allow HTTPS only, with no cleartext traffic | `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml` | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-telegram-bot-api-as-storage-backend.md) | `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`, `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | None (no automated test) | Implemented |
| NFR-03 | Do not back up app data to the cloud or a computer | `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | [§11](../02-arc42/11-risks-and-technical-debt.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | None (no automated test) | Implemented |
| NFR-04 | Support Android 6.0 and later, and target Android 15 (SDK 35) | `Unlimitade Storage/android/variables.gradle` | [§7](../02-arc42/07-deployment-view.md) | `Unlimitade Storage/android/variables.gradle`, `Unlimitade Storage/android/app/build.gradle` | None (no automated test) | Implemented |
| NFR-05 | Build with pinned tool versions | `Unlimitade Storage/package-lock.json` | [§7](../02-arc42/07-deployment-view.md) | `Unlimitade Storage/package-lock.json`, `Unlimitade Storage/android/gradle/wrapper/gradle-wrapper.properties` | None (no automated test) | Implemented |
| NFR-06 | Keep the Telegram token out of URLs the user can see | `Unlimitade Storage/src/components/files/file-preview.tsx` (comment on token-free history) | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/components/files/file-card.tsx` | None (no automated test) | Partial |
| NFR-07 | Pass the type check and the production build | `Unlimitade Storage/package.json` | [§7](../02-arc42/07-deployment-view.md) | `Unlimitade Storage/package.json`, `Unlimitade Storage/tsconfig.json`, `Unlimitade Storage/vite.config.ts` | None (no automated test) | Unverified |
| NFR-08 | Ask for no permission other than INTERNET | `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | [§8](../02-arc42/08-crosscutting-concepts.md) | `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 32 (24 FR, 8 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 25 / 6 / 0 / 1 / 0 |

Partial: 6 (4 FR: FR-12, FR-14, FR-18, FR-20; 2 NFR: NFR-01, NFR-06). Unverified: 1 (NFR-07, the build,
which this documentation did not run).

## Gaps

- **No automated test:** all 32 requirements. The repository has no test runner configured, and the Android
  test files are template files that do not test this app (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-10).
- **Partial:**
  - FR-12: deleting a file removes its first message only. Part messages and the thumbnail message stay in the
    channel (`Unlimitade Storage/src/lib/services/telegram.ts` has no helper for them).
  - FR-14: photos are sorted by upload time, because `dateTaken` is never set during upload
    (`Unlimitade Storage/src/hooks/use-upload.ts`).
  - FR-18: the grid download in `Unlimitade Storage/src/components/files/file-card.tsx` opens the token-bearing URL in a new window.
  - FR-20: `logout` in `Unlimitade Storage/src/hooks/use-settings.ts` has no UI caller.
  - NFR-01: the encryption key is in the same store as the encrypted settings.
  - NFR-06: token-bearing URLs are used in `Unlimitade Storage/src/lib/services/telegram.ts` and `Unlimitade Storage/src/components/files/file-card.tsx`.
- **Unverified:** NFR-07. Reading the code cannot tell whether the build passes, and no build was run.
- **Documented features missing from the code:** none. The root `README.md` and `ARCHITECTURE.md` describe the
  structure, and the code matches the folder names they use for `Unlimitade Storage/`, except the diagram nodes
  noted in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-16.

**Rows added on 2026-12-06:** FR-23, FR-24 and NFR-08 (found while re-reading the code; they were not in the 2026-12-05 matrix).
