# 6. Runtime view

This section shows four scenarios that matter most: app start, upload, preview of a split file and
delete. The participant names match [C4 Level 2](../03-c4-model/02-container.md) and
[Level 3](../03-c4-model/03-component.md).

## Scenario 1: App start

The database loads before the first render. The settings gate sends new users to setup.

```mermaid
sequenceDiagram
    participant Main as main.tsx
    participant DB as database.ts
    participant Prefs as Device Preferences
    participant App as App.tsx
    participant Hook as use-settings.ts
    Main->>DB: initDatabase()
    DB->>Prefs: get unlimitade-db
    Prefs-->>DB: base64 blob or nothing
    DB->>DB: load or create empty database and create tables
    DB->>Prefs: save database
    Main->>App: render inside React StrictMode
    App->>Hook: useSettings()
    Hook->>Prefs: get settings, decrypt
    alt no token or channel
        App-->>App: redirect to /setup
    else configured
        App-->>App: show /drive
    end
```

Notes:

- The WebAssembly file of sql.js is fetched as a URL before the database opens
  (`Unlimitade Storage/src/lib/services/database.ts`).
- If the stored database blob cannot be read, the app starts with an empty database.
- In the background, a saved token is checked with `getMe`. If Telegram rejects it, the app shows a
  toast. A network error is ignored (`Unlimitade Storage/src/hooks/use-settings.ts`).

**Evidence:** `Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/src/lib/services/database.ts`,
`Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/hooks/use-settings.ts`

## Scenario 2: Upload a file

The upload hook decides between one document and parts. Images also get a thumbnail. The file row is
written only after every part is sent.

```mermaid
sequenceDiagram
    participant User as App user
    participant Hook as use-upload.ts
    participant TG as telegram.ts
    participant Bot as Telegram Bot API
    participant DB as database.ts
    User->>Hook: choose files
    Hook->>Hook: read files, reject empty, max 20
    alt file 19 MB or less
        Hook->>TG: uploadFile
        TG->>Bot: sendDocument
        Bot-->>TG: file_id and message_id
        opt image file
            Hook->>TG: uploadThumbnail
            TG->>Bot: sendPhoto
        end
    else larger than 19 MB
        loop each part
            Hook->>TG: uploadChunk
            TG->>Bot: sendDocument with chunk caption
        end
    end
    Hook->>DB: createFile
    DB->>DB: insert row and save database
```

Notes:

- The browser reads each file into a Blob before the size check, because on Android a `content://`
  file can report size 0 until it is read (`Unlimitade Storage/src/hooks/use-upload.ts`).
- Chunk uploads do not create a thumbnail, and their file row has `chunks` set.
- A failed part fails the whole upload with the message "Upload failed (part N)". Parts already sent stay in the channel.
- The upload store shows each file as `queued`, `uploading`, `processing`, `done` or `error`.

**Evidence:** `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts`,
`Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/stores/upload-store.ts`

## Scenario 3: Preview a split file

A split file is downloaded part by part, joined into one Blob, then shown or saved.

```mermaid
sequenceDiagram
    participant User as App user
    participant Prev as file-preview.tsx
    participant TG as telegram.ts
    participant Bot as Telegram Bot API
    User->>Prev: open file with more than one part
    User->>Prev: Load and Play
    loop each part in order
        Prev->>TG: getFileUrl for part
        TG->>Bot: getFile
        Bot-->>TG: file path
        Prev->>Bot: fetch part bytes
    end
    Prev->>Prev: join Blobs and create object URL
    Prev-->>User: show video or image
```

Notes:

- The preview of a split file asks for the parts only after the user presses "Load & Play".
- The parts are joined in memory (`downloadChunkedFile` in `Unlimitade Storage/src/lib/services/telegram.ts`).
- Single-document files are fetched through a blob URL, so the token-bearing Telegram URL is not
  opened in the browser (`Unlimitade Storage/src/components/files/file-preview.tsx`). The grid card
  download is the exception, see [section 11](11-risks-and-technical-debt.md), R-02.

**Evidence:** `Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/lib/services/telegram.ts`

## Scenario 4: Delete a file

The row is removed first. The first Telegram message is deleted in the background, and errors are
ignored.

```mermaid
sequenceDiagram
    participant User as App user
    participant Page as DrivePage.tsx
    participant DB as database.ts
    participant TG as telegram.ts
    User->>Page: delete file
    Page->>DB: deleteFile
    DB->>DB: delete row and save database
    Page->>TG: deleteMessage for first message only
    TG-->>Page: request sent, errors ignored
    Page-->>User: toast File deleted
```

Source: `Unlimitade Storage/src/pages/DrivePage.tsx`, `Unlimitade Storage/src/pages/FolderPage.tsx`,
`Unlimitade Storage/src/pages/FavoritesPage.tsx`. Each page has the same delete flow.
The part messages and the thumbnail message are not deleted (see [section 11](11-risks-and-technical-debt.md), R-05).

**Evidence:** the three pages above, `Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/lib/services/telegram.ts`
