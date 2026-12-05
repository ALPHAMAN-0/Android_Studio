---
status: accepted
date: 2026-03-28
decision-makers: project maintainers
---

# Encrypt the saved settings on the device with AES-GCM

## Context and Problem Statement

The saved settings hold the Telegram bot token and channel ID (`Unlimitade Storage/src/types/index.ts`).
The token gives full control of the bot. The settings are stored with Capacitor Preferences
(`Unlimitade Storage/src/lib/services/settings.ts`), which is a plain key-value store, so the value
could be read directly from device storage. How should the token be protected at rest?

## Decision Drivers

* The bot token is a secret and must not be readable as plain text
* The user should not have to enter the token on every launch
* Only tools available in the WebView and Capacitor should be needed

## Considered Options

* Encrypt the settings JSON with AES-GCM 256 in the app, with the key in Preferences
* Store the token in plain text
* Android Keystore through a Capacitor plugin
* Ask for the token on every launch

## Decision Outcome

Chosen option: "Encrypt the settings JSON with AES-GCM 256 in the app, with the key in Preferences",
because it stops the token from being stored as readable text, and needs no extra plugin. The key is
generated once per install with the Web Crypto API and stored under `unlimitade-ek` in Preferences
(`Unlimitade Storage/src/lib/services/crypto.ts`). Older plain-text settings are read and migrated.

### Consequences

* Good, because the token is not stored as readable text. Tools that only read the JSON value see
  ciphertext.
* Good, because legacy plain settings are migrated the first time they are read
  (`Unlimitade Storage/src/lib/services/settings.ts`).
* Bad, because the key sits in the same Preferences store as the ciphertext. Anyone with access to
  the store can read both, so the encryption adds limited protection (see
  [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-03).

### Confirmation

`Unlimitade Storage/src/lib/services/crypto.ts` uses AES-GCM with a 256-bit key and a 12-byte random IV
for each encryption. `settings.ts` is the only code that saves the settings. A move to a hardware-backed
key store needs a new ADR.

## Pros and Cons of the Options

### Store the token in plain text

* Good, because it is the simplest option.
* Bad, because anyone who reads the Preferences file gets the token. The code avoids it.

### Android Keystore through a Capacitor plugin

* Good, because the key is held in hardware-backed storage and cannot be exported.
* Bad, because it needs an extra plugin and platform-specific code.
* Bad, because no Keystore plugin is in `Unlimitade Storage/package.json` (inferred).

### Ask for the token on every launch

* Good, because nothing is stored.
* Bad, because the user experience is poor.
* Bad, because the app stores the token so the user can open files without setup (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/src/lib/services/settings.ts`,
`Unlimitade Storage/src/types/index.ts`, first added in commit `2f066a1` (2026-03-28). Risks: a device that
is rooted or has an unlocked app data folder exposes both key and ciphertext. The token also appears in
request URLs, which this decision does not change (see [ADR-0003](0003-telegram-bot-api-as-storage-backend.md)
and [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-01).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
