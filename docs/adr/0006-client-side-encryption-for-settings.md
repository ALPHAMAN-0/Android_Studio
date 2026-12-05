# ADR-0006: Encrypt the saved settings on the device with AES-GCM

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The saved settings hold the Telegram bot token and channel ID (`Unlimitade Storage/src/types/index.ts`).
The token gives full control of the bot. The settings are stored with Capacitor Preferences
(`Unlimitade Storage/src/lib/services/settings.ts`). Preferences is a plain key-value store, so the
value could be read directly from the device's storage.

## Decision
We encrypt the settings JSON with AES-GCM 256 before storing it. The key is generated once per
install with the Web Crypto API and stored under `unlimitade-ek` in Preferences
(`Unlimitade Storage/src/lib/services/crypto.ts`). Older plain-text settings are read and migrated.

## Alternatives Considered
### Alternative 1: Store the token in plain text
- **Pros**: Simplest.
- **Cons**: Anyone who reads the Preferences file gets the token.
- **Why not**: Not acceptable for a secret. The code avoids it.

### Alternative 2: Android Keystore through a Capacitor plugin
- **Pros**: Key held in hardware-backed storage. Key cannot be exported.
- **Cons**: Extra plugin. Platform-specific code.
- **Why not**: (inferred) No Keystore plugin is in `Unlimitade Storage/package.json`.

### Alternative 3: Ask for the token on every launch
- **Pros**: Nothing stored.
- **Cons**: Poor user experience.
- **Why not**: (inferred) The app stores the token so the user can open files without setup.

## Consequences
### Positive
- The token is not stored as readable text. Tools that only read the JSON value see ciphertext.
- Legacy plain settings are migrated the first time they are read (`Unlimitade Storage/src/lib/services/settings.ts`).

### Negative
- The key sits in the same Preferences store as the ciphertext. Anyone with access to the store
  can read both, so the encryption adds limited protection.

### Risks
- A device that is rooted or has an unlocked app data folder exposes both key and ciphertext.
- The token is also placed in request URLs (see ADR-0003 and arc42 section 11).
