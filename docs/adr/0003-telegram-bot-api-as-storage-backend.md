# ADR-0003: Use the Telegram Bot API as the file storage backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app stores user files without a server of its own. The setup screen tells the user to connect a
Telegram bot and a private channel "to start storing files for free"
(`Unlimitade Storage/src/components/setup/setup-wizard.tsx`). File bytes are sent to
https://api.telegram.org from the device, and each upload is a message in the channel
(`Unlimitade Storage/src/lib/services/telegram.ts`). The bot token and channel ID are entered by the user.

## Decision
We store every file as a Telegram document or photo message in the user's own private channel. The
app calls the Telegram Bot API directly from the client with the user's bot token. The file index is
kept on the device (see ADR-0004).

## Alternatives Considered
### Alternative 1: Own backend with object storage (for example S3 or Google Cloud Storage)
- **Pros**: Full control. No file size limit set by a third party.
- **Cons**: Needs a server, accounts and billing. Needs privacy and security work.
- **Why not**: (inferred) The repository has no server code and no cloud SDK. The app is meant to be
  free to run.

### Alternative 2: Google Drive or another consumer cloud API
- **Pros**: Large storage quotas. Familiar to users.
- **Cons**: OAuth flow and token handling in the client. Quotas and terms change.
- **Why not**: (inferred) No such SDK or OAuth code appears in the repository.

### Alternative 3: Local-only storage on the device
- **Pros**: No third party. No network.
- **Cons**: No sharing and no sync. Storage is limited to the device.
- **Why not**: (inferred) The app's purpose is cloud storage through a bot. Local storage is not the goal.

## Consequences
### Positive
- No server to run. No cost to the maintainers for storage.
- Files are held in a channel the user controls.

### Negative
- Each file must fit Telegram's per-file limit. The code uses 19 MB parts (ADR-0005).
- The bot token is part of every API URL (the API host, followed by the bot token in the path). Anyone who
  sees a request URL sees the token.
- Files depend on the Telegram service and its terms of use.

### Risks
- If the bot is removed from the channel or the token is revoked, downloads fail. The app checks the
  token in the background and warns the user (`Unlimitade Storage/src/hooks/use-settings.ts`).
- The file index lives only on the device. Losing the index loses the list of files, even though the
  files remain in the channel (see arc42 section 11).
