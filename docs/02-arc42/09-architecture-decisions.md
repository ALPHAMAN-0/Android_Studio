# 9. Architecture decisions

This section lists the architecture decisions. The full records, with options and reasons, are in the
[ADR index](../04-adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-capacitor-hybrid-android-shell.md) | Wrap the React web app as an Android app with Capacitor | accepted | 2026-03-28 |
| [0003](../04-adr/0003-telegram-bot-api-as-storage-backend.md) | Use the Telegram Bot API as the file storage backend | accepted | 2026-03-28 |
| [0004](../04-adr/0004-sql-js-database-persisted-in-preferences.md) | Keep the file index in sql.js and persist it in Capacitor Preferences | accepted | 2026-03-28 |
| [0005](../04-adr/0005-chunk-files-above-19-mb.md) | Split files larger than 19 MB into parts | accepted | 2026-03-28 |
| [0006](../04-adr/0006-client-side-encryption-for-settings.md) | Encrypt the saved settings on the device with AES-GCM | accepted | 2026-03-28 |

The dates of ADR-0002 to ADR-0006 are the first commit that added the code they describe (`2f066a1`).
These records were backfilled from the code, so the original decision dates are not known.

**Evidence:** `docs/04-adr/` (the ADR files), `git log --diff-filter=A` on the files named in each ADR
