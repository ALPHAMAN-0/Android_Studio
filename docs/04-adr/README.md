# Architecture Decision Records

This folder records the significant technical decisions of the Unlimitade Storage app in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-capacitor-hybrid-android-shell.md) | Wrap the React web app as an Android app with Capacitor | accepted | 2026-03-28 |
| [0003](0003-telegram-bot-api-as-storage-backend.md) | Use the Telegram Bot API as the file storage backend | accepted | 2026-03-28 |
| [0004](0004-sql-js-database-persisted-in-preferences.md) | Keep the file index in sql.js and persist it in Capacitor Preferences | accepted | 2026-03-28 |
| [0005](0005-chunk-files-above-19-mb.md) | Split files larger than 19 MB into parts | accepted | 2026-03-28 |
| [0006](0006-client-side-encryption-for-settings.md) | Encrypt the saved settings on the device with AES-GCM | accepted | 2026-03-28 |

The dates of ADR-0002 to ADR-0006 are the first commit that added the code they describe
(`2f066a1`, 2026-03-28). The records were backfilled from the code on 2026-12-05 and converted to
MADR on 2026-12-06. The original reasoning was not recorded; points marked (inferred) are
reconstructed.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
