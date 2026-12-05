# 6. Runtime view

Four scenarios cover the main flows.

## Scenario 1: App start
The database loads before the first render. The settings gate sends new users to setup.

```mermaid
sequenceDiagram
    participant Main as main.tsx
    participant DB as database.ts
    participant Prefs as Preferences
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

Source: `Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/src/lib/services/database.ts`,
`Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/hooks/use-settings.ts`.

## Scenario 2: Upload a file
The upload hook decides between one document and parts. Images also get a thumbnail.

```mermaid
sequenceDiagram
    participant User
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

Source: `Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts`,
`Unlimitade Storage/src/lib/services/database.ts`.

## Scenario 3: Preview a split file
A split file is downloaded part by part, joined into one Blob, then shown or saved.

```mermaid
sequenceDiagram
    participant User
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

Source: `Unlimitade Storage/src/components/files/file-preview.tsx`, `Unlimitade Storage/src/lib/services/telegram.ts`.

## Scenario 4: Delete a file
The row is removed first. The Telegram message is deleted in the background, and errors are ignored.

```mermaid
sequenceDiagram
    participant User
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
The part messages and the thumbnail message are not deleted (see section 11).
