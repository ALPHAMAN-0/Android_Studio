# C4 Level 1: System context, Unlimitade Storage

This diagram shows the app as one box, the person who uses it and the external Telegram service it
depends on. It is for everyone who needs to know what the app does and what it talks to.

```mermaid
flowchart TB
    user(["<b>App user</b><br/>[Person]<br/>Stores, finds and opens files on an Android phone"])
    app["<b>Unlimitade Storage</b><br/>[Software System: Android app]<br/>Stores files as Telegram messages and indexes them on the device"]
    tg["<b>Telegram Bot API</b><br/>[External System: HTTPS api.telegram.org]<br/>Stores file messages in the user's private channel"]

    user -->|"Uploads, browses and downloads files using<br/>[Android UI]"| app
    app -->|"Sends, reads and deletes file messages using<br/>[HTTPS, Bot API]"| tg

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class user c4person
    class app c4system
    class tg c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| App user | Person | Android phone | Creates the Telegram bot and channel, then enters the bot token and channel ID in the app |
| Unlimitade Storage | Software system | Android app (Capacitor 7, React 19) | Shows the file list, uploads and downloads files, and keeps the file index |
| Telegram Bot API | External system | HTTPS JSON and multipart API | Receives file messages in the user's private channel and returns file IDs and bytes |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| App user | Unlimitade Storage | Uploads, browses and downloads files | Android UI |
| Unlimitade Storage | Telegram Bot API | Checks the bot token (`getMe`), sends files (`sendDocument`, `sendPhoto`), gets file paths (`getFile`), downloads bytes, deletes messages (`deleteMessage`) | HTTPS, Bot API |

The Bot API host is the only remote host the app uses. The base URL is fixed in
`Unlimitade Storage/src/lib/services/telegram.ts`, and cleartext traffic is off in
`Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`.

**Evidence:** `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/components/setup/setup-wizard.tsx`,
`Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`
