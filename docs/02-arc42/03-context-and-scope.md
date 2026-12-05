# 3. Context and scope

This section says who and what the app talks to, and where its scope ends.

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| App user | Files to store, folder and file names, bot token and channel ID | File list, previews, downloads |
| Telegram Bot API | HTTPS requests with the bot token | File IDs, message IDs, file bytes |
| Telegram private channel | Documents and photos posted by the bot | Stored file bytes |

## Technical context

The app runs on an Android device. Its web code runs in a WebView. The app talks to two things:

- The Telegram Bot API at `https://api.telegram.org`. The methods used are `getMe`, `sendDocument`,
  `sendPhoto`, `getFile`, `deleteMessage`, and file download under the `/file/` path. Every request
  carries the bot token in the URL (see [section 11](11-risks-and-technical-debt.md), R-01).
- Capacitor Preferences on the device, which holds the encrypted settings, the encryption key and the
  database blob.

**Diagram:** [C4 Level 1: System context](../03-c4-model/01-system-context.md) shows the same picture
as a diagram. [C4 Level 2: Container](../03-c4-model/02-container.md) shows the parts inside the app.

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Telegram Bot API | HTTPS, JSON responses, multipart uploads | Internet, `api.telegram.org` only |
| Capacitor Preferences | Key-value text (`unlimitade-settings`, `unlimitade-ek`, `unlimitade-db`) | On-device storage |
| Android back button | Capacitor app plugin event | Android OS to WebView |

## Scope

In scope: the Android app, its web code under `Unlimitade Storage/src/`, and its Gradle and Capacitor
configuration in `Unlimitade Storage/android/` and `Unlimitade Storage/capacitor.config.ts`.

Out of scope: the Telegram service, the bot and channel that the user creates, the root notes files in
the repository, and the generated output (the Android build folder and installed packages).

**Evidence:** `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/lib/services/settings.ts`,
`Unlimitade Storage/src/lib/services/database.ts`, `Unlimitade Storage/src/main.tsx`
