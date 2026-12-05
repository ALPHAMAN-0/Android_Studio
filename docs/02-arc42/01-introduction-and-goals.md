# 1. Introduction and goals

This section says what the app is for, which features it has and which quality goals matter most.

## Purpose

`Unlimitade Storage` is an Android app for storing files. The user connects their own Telegram bot
and a private channel. The app uploads each file to that channel and shows the files in folders,
photos, favourites and search. The app's package is `com.unlimitade.storage`
(`Unlimitade Storage/capacitor.config.ts`, `Unlimitade Storage/android/app/build.gradle`).

## Repository type

The repository holds one application, in the `Unlimitade Storage/` folder. It is not a collection of
exercises. The repository root has a short `README.md` with an architecture diagram, and some short
notes files (`ARCHITECTURE.md`, `Pages.md`, `Services.md` and others). Those notes predate this
folder. The [C4 model](../03-c4-model/README.md) and these arc42 pages are the source of truth for
the architecture.

## Requirements overview

The app has 24 functional requirements. The key ones are listed here, and the full list with IDs,
design links, code paths, tests and status is in the [RTM](../05-rtm/README.md#functional-requirements).

- Connect a Telegram bot and channel, and test the bot token. Setup wizard in
  `Unlimitade Storage/src/components/setup/setup-wizard.tsx` ([FR-01](../05-rtm/README.md#functional-requirements), FR-02).
- Upload files, up to 20 per batch. Files over 19 MB are split into parts
  (`Unlimitade Storage/src/hooks/use-upload.ts`, [FR-04](../05-rtm/README.md#functional-requirements), FR-05).
- Folders with create, rename, delete and breadcrumbs (`Unlimitade Storage/src/pages/FolderPage.tsx`, FR-09, FR-10).
- Photos and videos in one view (`Unlimitade Storage/src/pages/PhotosPage.tsx`, FR-14).
- Favourites (`Unlimitade Storage/src/pages/FavoritesPage.tsx`, FR-13).
- Search by name, type and date (`Unlimitade Storage/src/pages/SearchPage.tsx`, FR-15).
- Full-screen preview with previous and next, and download (`Unlimitade Storage/src/components/files/file-preview.tsx`, FR-17, FR-18).
- Light and dark theme (`Unlimitade Storage/src/components/layout/theme-toggle.tsx`, FR-21).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Security: protect the bot token | The token gives control of the bot. It is encrypted at rest ([ADR-0006](../04-adr/0006-client-side-encryption-for-settings.md), NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements))) and is sent only to the Telegram host over HTTPS (NFR-02). |
| 2 | Reliability: keep files intact | Uploads and downloads must match the original bytes, including split files (FR-05, FR-06). The motivation is inferred from the code: the repository states no target. |
| 3 | Usability: simple mobile use | Few steps from install to first upload. The app sends the user to setup until a token and channel are saved (FR-03). Motivation (inferred). |
| 4 | Cost: no running cost for storage | Files live in Telegram, not on a paid server ([ADR-0003](../04-adr/0003-telegram-bot-api-as-storage-backend.md)). Motivation stated in the setup screen text (`Unlimitade Storage/src/components/setup/setup-wizard.tsx`). |

## Stakeholders

| Role | Interest |
|------|----------|
| Maintainer | Builds and changes the app. The ADRs name them as "project maintainers". |
| App user | Stores personal files. Sets up their own bot and channel. |
| Telegram Bot API (external service) | Provides the bot API and file storage. Its terms apply. |

No individual maintainer or team name is recorded in the repository.

**Evidence:** `Unlimitade Storage/capacitor.config.ts`, `Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/hooks/use-upload.ts`,
`Unlimitade Storage/src/components/setup/setup-wizard.tsx`, [RTM](../05-rtm/README.md)
