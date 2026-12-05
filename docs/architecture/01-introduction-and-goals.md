# 1. Introduction and goals

## Purpose
`Unlimitade Storage` is an Android app for storing files. The user connects a Telegram bot and a
private channel. The app uploads each file to that channel and shows the files in folders, photos,
favourites and search. The app's package is com.unlimitade.storage
(`Unlimitade Storage/capacitor.config.ts`).

## Repository type
This repository holds one application, in the `Unlimitade Storage/` folder. It is not a collection
of exercises. The root `README.md` has a diagram only and no description.

## Key features
- Connect a Telegram bot and channel, and test the bot token (`Unlimitade Storage/src/components/setup/setup-wizard.tsx`).
- Upload files one at a time, up to 20 per batch. Files over 19 MB are split into parts
  (`Unlimitade Storage/src/hooks/use-upload.ts`).
- Folders with create, rename, delete and breadcrumbs (`Unlimitade Storage/src/pages/FolderPage.tsx`).
- Photos and videos view (`Unlimitade Storage/src/pages/PhotosPage.tsx`).
- Favourites (`Unlimitade Storage/src/pages/FavoritesPage.tsx`).
- Search by name, type and date (`Unlimitade Storage/src/pages/SearchPage.tsx`).
- Full-screen preview with previous and next, and download (`Unlimitade Storage/src/components/files/file-preview.tsx`).
- Light and dark theme (`Unlimitade Storage/src/components/layout/theme-toggle.tsx`).

## Top quality goals
1. **Protect the bot token.** The token gives control of the bot. It is encrypted at rest (ADR-0006).
2. **Keep files intact.** Uploads and downloads must match the original bytes, including split files.
3. **Simple mobile use.** Few steps from install to first upload.
4. **No running cost for storage.** Files live in Telegram, not on a paid server (ADR-0003).

## Stakeholders
| Role | Interest |
|------|----------|
| Repository maintainers | Build and change the app. Named in the ADRs as "repository maintainers". |
| App user | Stores personal files. Sets up their own bot and channel. |
| Telegram (external service) | Provides bot API and file storage. Its terms apply. |

No individual maintainer or team name is recorded in the repository.
