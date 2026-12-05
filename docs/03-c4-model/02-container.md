# C4 Level 2: Container, Unlimitade Storage

This diagram zooms into the app. It shows the three runnable or stored parts of the app and the
external Telegram service. It is for technical people who need to know where code and data live.

```mermaid
flowchart TB
    user(["<b>App user</b><br/>[Person]"])
    subgraph boundary ["Unlimitade Storage [Software System: Android app]"]
        shell["<b>Android Shell</b><br/>[Container: Android app, Capacitor 7 and Gradle]<br/>Hosts the WebView and starts the app"]
        web["<b>Web App</b><br/>[Container: React 19, Vite 6, TypeScript]<br/>Screens, file index queries, Telegram calls and uploads"]
        prefs[("<b>Device Preferences</b><br/>[Container: Capacitor Preferences]<br/>Encrypted settings, encryption key, file index blob")]
    end
    tg["<b>Telegram Bot API</b><br/>[External System]<br/>Stores file messages in the user's private channel"]

    user -->|"Uses<br/>[Android UI]"| shell
    shell -->|"Loads the built web code into<br/>[WebView]"| web
    web -->|"Reads and writes settings, key and index<br/>[Capacitor Preferences API]"| prefs
    web -->|"Sends, reads and deletes file messages<br/>[HTTPS, Bot API]"| tg

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class shell,web c4container
    class prefs c4container
    class tg c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| App user | Person | Android phone | Uses the app to store and open files |
| Android Shell | Container | Android app, Capacitor 7, Gradle (AGP 8.7.2) | Runs `MainActivity`, a `BridgeActivity` subclass, and holds the manifest and permissions |
| Web App | Container | React 19, react-router-dom 7, Vite 6, sql.js, zustand | All screens, file index queries, Telegram calls, uploads, thumbnails and encryption |
| Device Preferences | Container (data store) | Capacitor Preferences (`@capacitor/preferences`) | Stores the encrypted settings (`unlimitade-settings`), the key (`unlimitade-ek`) and the database blob (`unlimitade-db`) |
| Telegram Bot API | External system | HTTPS | Holds the file bytes in the user's private channel |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| App user | Android Shell | Opens the app and uses its screens | Android UI |
| Android Shell | Web App | Loads the built web code (`dist`) into the WebView | WebView (Capacitor) |
| Web App | Device Preferences | Reads and writes the settings, the key and the database blob | Capacitor Preferences API |
| Web App | Telegram Bot API | Sends, reads and deletes file messages, and checks the token | HTTPS, Bot API |

The Web App is the only container that calls the network or the database. The Android Shell
contains no app logic of its own.

**Evidence:** `Unlimitade Storage/android/app/src/main/java/com/unlimitade/storage/MainActivity.java`,
`Unlimitade Storage/android/app/src/main/AndroidManifest.xml`, `Unlimitade Storage/capacitor.config.ts`,
`Unlimitade Storage/src/main.tsx`, `Unlimitade Storage/src/lib/services/database.ts`,
`Unlimitade Storage/src/lib/services/settings.ts`, `Unlimitade Storage/src/lib/services/crypto.ts`,
`Unlimitade Storage/package.json`
