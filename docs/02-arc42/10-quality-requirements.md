# 10. Quality requirements

This section turns the quality goals of [section 1](01-introduction-and-goals.md) into scenarios with
measures taken from the code. Each scenario names the related requirement in the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    q["Quality"] --> sec["Security"]
    q --> rel["Reliability"]
    q --> use["Usability"]
    q --> comp["Compatibility"]
    q --> maint["Maintainability"]
    sec --> s1["Token encrypted at rest<br/>QS-01"]
    sec --> s2["HTTPS only<br/>QS-02"]
    sec --> s3["No backup of app data<br/>QS-09"]
    rel --> r1["Large files split and rejoined<br/>QS-03, QS-04"]
    rel --> r2["Token revocation warning<br/>QS-07"]
    use --> u1["Batch limit<br/>QS-05"]
    use --> u2["Setup gate<br/>QS-06"]
    comp --> c1["Android 6.0 and later<br/>QS-08"]
    maint --> m1["Typed code with TypeScript<br/>QS-10"]
    maint --> m2["Automated tests<br/>not met"]
```

Note: no automated test exists, so the maintainability branch for tests is not met today
(see [RTM](../05-rtm/README.md#gaps), NFR-07 and the FR rows).

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure (from code) | Related requirement |
|----|---------|---------------------------------------|---------------------|---------------------|
| QS-01 | Security | Settings are read from storage: the value is AES-GCM ciphertext | AES-GCM 256 with a 12-byte IV in `Unlimitade Storage/src/lib/services/crypto.ts` | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Security | The app sends a request to a host: only the Telegram Bot API host is used | Cleartext off in `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml` | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Reliability | The user uploads a 45 MB video: the file is split into parts of at most 19 MB, each sent, then recorded | Chunk size constant in `Unlimitade Storage/src/hooks/use-upload.ts` | FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Reliability | The user previews a split file: all parts are fetched in order and joined before playback | `downloadChunkedFile` in `Unlimitade Storage/src/lib/services/telegram.ts` | FR-06 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-05 | Usability | The user picks 21 files: the upload is refused with a message | Batch limit of 20 in `Unlimitade Storage/src/hooks/use-upload.ts` | FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Usability | The user opens the app without setup: the user is sent to the setup screen | Route gate in `Unlimitade Storage/src/App.tsx` | FR-03 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-07 | Reliability | The bot token is revoked after setup: the user sees a warning at the next start | Background check in `Unlimitade Storage/src/hooks/use-settings.ts` | FR-19 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-08 | Compatibility | The app runs on Android 6.0 and later: install succeeds on minimum SDK 23 | `Unlimitade Storage/android/variables.gradle` (not tested in the repository) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-09 | Security | Android backs up the app data: no backup is made | `allowBackup="false"` in `Unlimitade Storage/android/app/src/main/AndroidManifest.xml` | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-10 | Maintainability | A type error is introduced: the build fails | `tsc && vite build` in `Unlimitade Storage/package.json`; not run in this documentation | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

Each measure is what the code states. The repository has no performance tests, so no timing targets
are documented. QS-10 is a check that exists in the scripts, but this documentation did not run it.

**Evidence:** `Unlimitade Storage/src/lib/services/crypto.ts`, `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml`,
`Unlimitade Storage/src/hooks/use-upload.ts`, `Unlimitade Storage/src/lib/services/telegram.ts`, `Unlimitade Storage/src/App.tsx`,
`Unlimitade Storage/src/hooks/use-settings.ts`, `Unlimitade Storage/android/variables.gradle`, `Unlimitade Storage/package.json`
