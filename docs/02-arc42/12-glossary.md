# 12. Glossary

Terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture decision record. See the [ADR index](../04-adr/README.md) |
| AES-GCM | Authenticated encryption mode used for the stored settings (`Unlimitade Storage/src/lib/services/crypto.ts`) |
| arc42 | Template for architecture documentation with 12 sections. These pages |
| Bot token | Secret string from Telegram that identifies the bot. Entered by the user and stored encrypted |
| C4 model | Set of diagrams at four zoom levels (context, container, component, code). See the [C4 model](../03-c4-model/README.md) |
| Capacitor | Framework that wraps a web app as a native app. Version 7 here |
| Channel ID | Telegram chat ID of the private channel where files are posted |
| Chunk, part | One piece of a file larger than 19 MB. Each part is stored as its own Telegram message |
| Drive | The root file list page (`Unlimitade Storage/src/pages/DrivePage.tsx`) |
| Favourite | A file marked with a star |
| File index | The SQLite database of folders and file metadata, held in sql.js |
| Folder | A group of files. Folders can nest |
| MADR | Markdown Architectural Decision Records, the format of the ADRs here |
| Preferences | Capacitor key-value storage on the device (Device Preferences in the C4 model) |
| Preview | Full-screen view of an image or video (`Unlimitade Storage/src/components/files/file-preview.tsx`) |
| RTM | Requirements traceability matrix. See the [RTM](../05-rtm/README.md) |
| sql.js | SQLite compiled to WebAssembly, used in the browser WebView |
| Thumbnail | A 200 px WebP image uploaded as a Telegram photo for the grid view |
| Upload store | zustand store that tracks upload progress (`Unlimitade Storage/src/stores/upload-store.ts`) |
| WebView | Android component that shows the web app |
| Mermaid | Text format for diagrams, used in these docs |
