# 3. Context and scope

## Business context
| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| App user | Files to store, folder and file names, bot token and channel ID | File list, previews, downloads |
| Telegram Bot API | HTTPS requests with the bot token | File IDs, message IDs, file bytes |
| Telegram private channel | Documents and photos posted by the bot | Stored file bytes |

## Technical context
The app runs on an Android device. Its web code runs in a WebView. The app talks to two things:

- The Telegram Bot API at https://api.telegram.org (methods `getMe`, `sendDocument`, `sendPhoto`,
  `getFile`, `deleteMessage`, and file download under the /file/ path with the bot token).
- Capacitor Preferences on the device, which holds the encrypted settings, the encryption key and the
  database blob.

```mermaid
flowchart LR
    user["User"] --> app["Unlimitade Storage app on Android"]
    app --> prefs["Capacitor Preferences on device"]
    app --> tg["Telegram Bot API api.telegram.org"]
    tg --> chan["Private Telegram channel with file messages"]
```

## Scope
In scope: the Android app, its web code under `Unlimitade Storage/src/`, and its Gradle and Capacitor
configuration.

Out of scope: the Telegram service, the bot and channel that the user creates, and the root
notes files in the repository.

Generated output (the Android build folder and installed packages) is not documented.
