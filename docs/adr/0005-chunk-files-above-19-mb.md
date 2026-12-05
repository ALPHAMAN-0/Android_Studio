# ADR-0005: Split files larger than 19 MB into parts

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Telegram limits the size of a file that a bot can send. The upload code states the limit as 20 MB
(`Unlimitade Storage/src/hooks/use-upload.ts`). Users want to store files larger than that, such as
videos. The code has no multi-part upload path, so the app splits files itself (inferred: the
Bot API call used is a single `sendDocument`).

## Decision
We split any file over `CHUNK_SIZE` (19 MB) into parts. Each part is sent as its own document with a
caption `__chunk__:<name>:<index>:<total>`. The file row keeps a JSON list of the part IDs and message
IDs in the `chunks` column. Files at or under 19 MB are sent as one document.

## Alternatives Considered
### Alternative 1: Reject files over the limit
- **Pros**: Simple. No reassembly code.
- **Cons**: Users cannot store large media.
- **Why not**: (inferred) The app is a general file store. Large files are a normal use.

### Alternative 2: Compress or transcode files before upload
- **Pros**: Smaller files. Fewer parts.
- **Cons**: Changes the user's file. Costly on a phone. Not all formats compress.
- **Why not**: (inferred) Not in the code. Would alter user data.

### Alternative 3: Run a server that splits and joins files
- **Pros**: Could use a larger upload path.
- **Cons**: Needs a server (see ADR-0003).
- **Why not**: The app has no server.

## Consequences
### Positive
- Files of any size can be stored, one part at a time.
- Progress is reported across all parts (`Unlimitade Storage/src/hooks/use-upload.ts`).

### Negative
- Chunked files are downloaded whole before they can be played or saved. The preview shows a
  "Load & Play" step (`Unlimitade Storage/src/components/files/file-preview.tsx`).
- A failed part fails the whole upload. Parts already sent stay in the channel.

### Risks
- Deleting a chunked file removes only its first message. The other parts stay in the channel
  (see arc42 section 11).
- Parts are held in memory as Blobs during download, so very large files may fail on low-memory
  devices (inferred).
