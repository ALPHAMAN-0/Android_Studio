---
status: accepted
date: 2026-03-28
decision-makers: project maintainers
---

# Split files larger than 19 MB into parts

## Context and Problem Statement

Telegram limits the size of a file that a bot can send. The upload code states the limit as 20 MB
(`Unlimitade Storage/src/hooks/use-upload.ts`). Users want to store files larger than that, such as
videos. How should the app store a file that is over the limit?

## Decision Drivers

* Users can store large media files
* Each request stays under the Telegram per-file limit
* No server is available to split or join files ([ADR-0003](0003-telegram-bot-api-as-storage-backend.md))

## Considered Options

* Split the file in the app into parts of 19 MB, each sent as its own document
* Reject files over the limit
* Compress or transcode files before upload
* Run a server that splits and joins files

## Decision Outcome

Chosen option: "Split the file in the app into parts of 19 MB", because it lets users store files of
any size, with no server and without changing the user's bytes. Any file over `CHUNK_SIZE` (19 MB)
is split into parts. Each part is sent as its own document with the caption
`__chunk__:<name>:<index>:<total>`. The file row keeps a JSON list of the part IDs and message IDs
in the `chunks` column. Files at or under 19 MB are sent as one document.

### Consequences

* Good, because files of any size can be stored, one part at a time.
* Good, because progress is reported across all parts (`Unlimitade Storage/src/hooks/use-upload.ts`).
* Bad, because chunked files are downloaded whole before they can be played or saved. The preview
  shows a "Load & Play" step (`Unlimitade Storage/src/components/files/file-preview.tsx`).
* Bad, because a failed part fails the whole upload, and parts already sent stay in the channel.
* Bad, because deleting a chunked file removes only its first message. The other parts stay in the
  channel (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-05).

### Confirmation

`CHUNK_SIZE` is defined in `Unlimitade Storage/src/hooks/use-upload.ts`, and the chunk path is covered
by the upload flow in [runtime scenario 2](../02-arc42/06-runtime-view.md). No automated test checks
the split (see the [RTM](../05-rtm/README.md), FR-05).

## Pros and Cons of the Options

### Reject files over the limit

* Good, because it is simple and has no reassembly code.
* Bad, because users cannot store large media (inferred: the app is a general file store).

### Compress or transcode files before upload

* Good, because files are smaller and there are fewer parts.
* Bad, because it changes the user's file, is costly on a phone, and not all formats compress
  (inferred: not in the code).

### Run a server that splits and joins files

* Good, because it could offer a larger upload path.
* Bad, because it needs a server, which [ADR-0003](0003-telegram-bot-api-as-storage-backend.md)
  rules out.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`Unlimitade Storage/src/hooks/use-upload.ts` and `Unlimitade Storage/src/lib/services/telegram.ts`
(`uploadChunk`, `downloadChunkedFile`), first added in commit `2f066a1` (2026-03-28). The code has no
multi-part upload path, so the app splits files itself. The Bot API call used is a single
`sendDocument` (inferred). Parts are held in memory as Blobs during download, so very large files may
fail on low-memory devices (inferred).
The original reasoning was not recorded; points marked (inferred) are reconstructed.
