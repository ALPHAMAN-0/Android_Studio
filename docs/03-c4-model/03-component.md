# C4 Level 3: Component, Web App

This diagram zooms into the Web App container. It is for developers who change the code. Only the
Web App has a component diagram: the Android Shell is one empty `BridgeActivity` subclass plus
generated Capacitor code, and Device Preferences is a platform store.

## Web App

```mermaid
flowchart TB
    shell["<b>Android Shell</b><br/>[Container: Android app]"]
    prefs[("<b>Device Preferences</b><br/>[Container: Capacitor Preferences]")]
    tg["<b>Telegram Bot API</b><br/>[External System]"]
    subgraph webBoundary ["Web App [Container: React 19, Vite 6]"]
        boot["<b>Bootstrap</b><br/>[Component: main.tsx]<br/>Back button, database start, first render"]
        router["<b>Router and layout</b><br/>[Component: App.tsx]<br/>Routes, setup gate, bottom navigation"]
        pages["<b>Pages</b><br/>[Component: React pages]<br/>One screen per route"]
        filecmp["<b>File components</b><br/>[Component: React]<br/>Grid, cards, preview, icons"]
        setup["<b>Setup wizard</b><br/>[Component: React form]<br/>Bot token and channel form with test"]
        hooks["<b>Hooks</b><br/>[Component: React hooks]<br/>Settings, files, search, upload"]
        store["<b>Upload store</b><br/>[Component: zustand]<br/>Upload queue with status and progress"]
        tgsvc["<b>Telegram service</b><br/>[Component: TypeScript]<br/>Bot API calls, chunked download"]
        dbsvc["<b>Database service</b><br/>[Component: sql.js]<br/>Schema, file and folder queries, save"]
        cryptosvc["<b>Settings and crypto service</b><br/>[Component: Web Crypto]<br/>Encrypted settings and key"]
        thumbsvc["<b>Thumbnail service</b><br/>[Component: Canvas]<br/>200 px WebP thumbnails"]
    end

    shell -->|"Loads the built web code<br/>[WebView]"| boot
    boot -->|"Renders and mounts<br/>[React]"| router
    router -->|"Renders screens<br/>[React Router]"| pages
    pages -->|"Use components for<br/>[React props]"| filecmp
    pages -->|"Calls file and folder actions through<br/>[hooks]"| hooks
    router -->|"Shows setup until configured<br/>[hooks]"| setup
    hooks -->|"Reads and writes the queue through<br/>[zustand]"| store
    hooks -->|"Calls file and folder queries through<br/>[function calls]"| dbsvc
    hooks -->|"Calls Bot API functions through<br/>[function calls]"| tgsvc
    hooks -->|"Reads and writes settings through<br/>[function calls]"| cryptosvc
    hooks -->|"Creates thumbnails through<br/>[function calls]"| thumbsvc
    boot -->|"Initialises the database through<br/>[function calls]"| dbsvc
    tgsvc -->|"Sends and reads files using<br/>[HTTPS, Bot API]"| tg
    dbsvc -->|"Loads and saves the database blob using<br/>[Preferences API]"| prefs
    cryptosvc -->|"Reads and writes ciphertext and key using<br/>[Preferences API]"| prefs

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class shell,prefs c4container
    class tg c4external
    class boot,router,pages,filecmp,setup,hooks,store,tgsvc,dbsvc,cryptosvc,thumbsvc c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Bootstrap | Component | TypeScript, React DOM | `Unlimitade Storage/src/main.tsx` | Sets the Android back-button listener, starts the database, then renders |
| Router and layout | Component | React Router, next-themes | `Unlimitade Storage/src/App.tsx` | Route table, setup gate, bottom navigation and upload panel |
| Pages | Component | React | `Unlimitade Storage/src/pages/` | Setup, Drive, Folder, Photos, Favorites and Search screens |
| File components | Component | React, lucide-react | `Unlimitade Storage/src/components/files/` | File grid, file and folder cards, full-screen preview, file icons |
| Setup wizard | Component | React | `Unlimitade Storage/src/components/setup/setup-wizard.tsx` | Asks for the bot token and channel ID, and tests the token |
| Hooks | Component | React hooks | `Unlimitade Storage/src/hooks/` | Settings, files, search and upload logic used by the pages |
| Upload store | Component | zustand | `Unlimitade Storage/src/stores/upload-store.ts` | Upload queue with status (`queued`, `uploading`, `processing`, `done`, `error`) and progress |
| Telegram service | Component | TypeScript, fetch and XHR | `Unlimitade Storage/src/lib/services/telegram.ts` | Bot API calls: test, send, chunk upload, thumbnail, file URL, delete |
| Database service | Component | sql.js | `Unlimitade Storage/src/lib/services/database.ts` | Schema, file and folder queries, search, save to Preferences |
| Settings and crypto service | Component | Web Crypto, Capacitor Preferences | `Unlimitade Storage/src/lib/services/settings.ts`, `Unlimitade Storage/src/lib/services/crypto.ts` | Encrypted settings, key creation, migration from plain settings |
| Thumbnail service | Component | Canvas, WebP | `Unlimitade Storage/src/lib/services/thumbnails.ts` | Makes a 200 px WebP thumbnail and reads image size |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Bootstrap | Router and layout | Renders the app | React |
| Router and layout | Pages | Shows the page for each route | React Router |
| Pages | File components | Show files and folders | React props |
| Pages | Hooks | Run file, folder, search and upload actions | React hooks |
| Hooks | Upload store | Track upload progress | zustand |
| Hooks | Database service, Telegram service, Settings and crypto service, Thumbnail service | Query the index, send files, read settings, make thumbnails | Function calls |
| Telegram service | Telegram Bot API | Bot API calls | HTTPS |
| Database service | Device Preferences | Loads and saves the database blob (`unlimitade-db`) | Capacitor Preferences API |
| Settings and crypto service | Device Preferences | Reads and writes ciphertext (`unlimitade-settings`) and the key (`unlimitade-ek`) | Capacitor Preferences API |

Pages and file components call the Telegram service directly for download URLs in two places:
`Unlimitade Storage/src/components/files/file-card.tsx` and `Unlimitade Storage/src/components/files/file-preview.tsx`.
The remaining call paths go through hooks.

**Evidence:** `Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/src/App.tsx`, `Unlimitade Storage/src/pages/`,
`Unlimitade Storage/src/components/`, `Unlimitade Storage/src/hooks/`, `Unlimitade Storage/src/stores/upload-store.ts`,
`Unlimitade Storage/src/lib/services/`
