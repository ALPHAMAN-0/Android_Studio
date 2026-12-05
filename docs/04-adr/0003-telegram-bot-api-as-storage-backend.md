---
status: accepted
date: 2026-03-28
decision-makers: project maintainers
---

# Use the Telegram Bot API as the file storage backend

## Context and Problem Statement

The app stores user files without a server of its own. The setup screen tells the user to connect
a Telegram bot and a private channel "to start storing files for free"
(`Unlimitade Storage/src/components/setup/setup-wizard.tsx`). File bytes are sent to
https://api.telegram.org from the device, and each upload is a message in the channel
(`Unlimitade Storage/src/lib/services/telegram.ts`). The user enters the bot token and channel ID.
Where should the file bytes live?

## Decision Drivers

* No server to run and no storage cost for the maintainers
* The user controls where the files are held
* Files must fit the storage service's limits

## Considered Options

* Telegram Bot API, with the user's own bot and private channel
* Own backend with object storage (for example S3 or Google Cloud Storage)
* Google Drive or another consumer cloud API
* Local-only storage on the device

## Decision Outcome

Chosen option: "Telegram Bot API, with the user's own bot and private channel", because it needs no
server, costs the maintainers nothing for storage, and the files stay in a channel the user
controls. The app calls the Telegram Bot API directly from the client with the user's bot token.
The file index is kept on the device (see [ADR-0004](0004-sql-js-database-persisted-in-preferences.md)).

### Consequences

* Good, because there is no server to run and no cost to the maintainers for storage.
* Good, because files are held in a channel the user controls.
* Bad, because each file must fit Telegram's per-file limit. The code uses 19 MB parts
  ([ADR-0005](0005-chunk-files-above-19-mb.md)).
* Bad, because the bot token is part of every Bot API URL. Anyone who sees a request URL sees the
  token (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-01).
* Bad, because files depend on the Telegram service and its terms of use.

### Confirmation

`Unlimitade Storage/src/lib/services/telegram.ts` is the only file that calls the Bot API host, and
`Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml` allows only HTTPS. A
new storage service needs a new ADR.

## Pros and Cons of the Options

### Own backend with object storage (for example S3 or Google Cloud Storage)

* Good, because it gives full control and no file size limit set by a third party.
* Bad, because it needs a server, accounts, billing, privacy and security work.
* Bad, because the repository has no server code and no cloud SDK (inferred).

### Google Drive or another consumer cloud API

* Good, because it has large storage quotas and is familiar to users.
* Bad, because it needs an OAuth flow and token handling in the client, and quotas and terms change.
* Bad, because no such SDK or OAuth code appears in the repository (inferred).

### Local-only storage on the device

* Good, because there is no third party and no network.
* Bad, because there is no sharing and no sync, and storage is limited to the device.
* Bad, because the app's purpose is cloud storage through a bot (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Unlimitade Storage/src/lib/services/telegram.ts` and `Unlimitade Storage/src/components/setup/setup-wizard.tsx`,
first added in commit `2f066a1` (2026-03-28). The app checks the token in the background and warns
the user if it is revoked (`Unlimitade Storage/src/hooks/use-settings.ts`). If the bot is removed
from the channel or the token is revoked, downloads fail. The file index lives only on the device,
so losing it loses the file list, even though the files remain in the channel.
The original reasoning was not recorded; points marked (inferred) are reconstructed.
