# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| AES-GCM | Authenticated encryption mode used for stored settings (`Unlimitade Storage/src/lib/services/crypto.ts`) |
| Bot token | Secret string from Telegram that identifies the bot. Entered by the user |
| Capacitor | Framework that wraps a web app as a native app. Version 7 here |
| Channel ID | Telegram chat ID of the private channel where files are posted |
| Chunk, part | One 19 MB piece of a file larger than 19 MB. Stored as its own Telegram message |
| Drive | The root file list page (`Unlimitade Storage/src/pages/DrivePage.tsx`) |
| File index | The SQLite database of folders and file metadata |
| Folder | A group of files. Folders can nest |
| Favourite | A file marked with a star |
| Preferences | Capacitor key-value storage on the device |
| Preview | Full-screen view of an image or video (`Unlimitade Storage/src/components/files/file-preview.tsx`) |
| sql.js | SQLite compiled to WebAssembly, used in the browser WebView |
| Thumbnail | 200 px WebP image uploaded as a Telegram photo for grid display |
| Upload store | Zustand store that tracks upload progress (`Unlimitade Storage/src/stores/upload-store.ts`) |
| WebView | Android component that shows the web app |
| ADR | Architecture decision record, see [../adr/README.md](../adr/README.md) |
| RTM | Requirements traceability matrix, see [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md) |
| arc42 | Template for architecture documentation with 12 sections |
| Mermaid | Text format for diagrams used in these docs |
