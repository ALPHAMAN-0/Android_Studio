# C4 Level 4: Code, data types of the file index

This diagram shows the data types that the file index and the settings use. There is no ORM and no
migration tool: the table layout is in `Unlimitade Storage/src/lib/services/database.ts`, and these
TypeScript types are the shapes the app passes around. The diagram is for developers who change
the file model.

```mermaid
classDiagram
    class FileItem {
        +string id
        +string originalName
        +string mimeType
        +string size
        +boolean isImage
        +boolean isVideo
        +boolean isFavorite
        +string folderId
        +string telegramFileId
        +number telegramMessageId
        +string thumbnailFileId
        +number thumbnailMessageId
        +number width
        +number height
        +string createdAt
        +string dateTaken
    }
    class FileChunk {
        +string telegramFileId
        +number telegramMessageId
    }
    class FolderItem {
        +string id
        +string name
        +string parentId
        +string createdAt
    }
    class AppSettings {
        +string botToken
        +string channelId
    }
    FileItem "1" *-- "0..*" FileChunk : chunks (JSON column, only for split files)
    FolderItem "0..1" o-- "0..*" FileItem : folderId, files in folder
    FolderItem "0..1" o-- "0..*" FolderItem : parentId, subfolders
```

## Notes

- `FileItem.folderId` and `FolderItem.parentId` are `null` for the root.
- `FileItem.chunks` is `null` for a single-document file. A split file has one `FileChunk` per part,
  and the first part's IDs are also stored in `telegramFileId` and `telegramMessageId`.
- `dateTaken` is never written by the upload code, so it is always `null` for new files
  (`Unlimitade Storage/src/hooks/use-upload.ts`).
- `AppSettings` is the only value stored in encrypted form. The bot token is never shown in this diagram.

**Evidence:** `Unlimitade Storage/src/types/index.ts`, `Unlimitade Storage/src/lib/services/database.ts`,
`Unlimitade Storage/src/hooks/use-upload.ts`
