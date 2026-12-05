# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    q["Quality"] --> sec["Security"]
    q --> rel["Reliability"]
    q --> use["Usability"]
    q --> maint["Maintainability"]
    sec --> s1["Token encrypted at rest"]
    sec --> s2["HTTPS only"]
    sec --> s3["No backup of app data"]
    rel --> r1["Large files split and rejoined"]
    rel --> r2["Token revocation warning"]
    use --> u1["Setup in steps with test button"]
    use --> u2["Preview and search without a server"]
    maint --> m1["Typed code with strict TypeScript"]
    maint --> m2["Automated tests"]
```

Note: no automated test exists, so the maintainability branch `m2` is not met today.

## Quality scenarios

| ID | Quality | Stimulus | Response | Measure (from code) |
|----|---------|----------|----------|---------------------|
| QS-01 | Security | Settings are read from storage | Value is AES-GCM ciphertext | Algorithm and 12-byte IV in `Unlimitade Storage/src/lib/services/crypto.ts` |
| QS-02 | Security | App sends a request to a host | Only the Telegram Bot API host (https://api.telegram.org) is used | Cleartext off in `Unlimitade Storage/android/app/src/main/res/xml/network_security_config.xml` |
| QS-03 | Reliability | User uploads a 45 MB video | File is split into parts of at most 19 MB, each sent, then recorded | Chunk size constant in `Unlimitade Storage/src/hooks/use-upload.ts` |
| QS-04 | Reliability | User previews a split file | All parts are fetched in order and joined before playback | `downloadChunkedFile` in `Unlimitade Storage/src/lib/services/telegram.ts` |
| QS-05 | Usability | User picks 21 files | Upload is refused with a message | Batch limit of 20 in `Unlimitade Storage/src/hooks/use-upload.ts` |
| QS-06 | Usability | User opens the app without setup | User is sent to the setup screen | Route gate in `Unlimitade Storage/src/App.tsx` |
| QS-07 | Reliability | Bot token is revoked after setup | User sees a warning at next start | Background check in `Unlimitade Storage/src/hooks/use-settings.ts` |
| QS-08 | Compatibility | App runs on Android 6.0 and later | Install succeeds on minimum SDK 23 | `Unlimitade Storage/android/variables.gradle` (not tested in repo) |

Each measure is what the code states. The repo has no performance tests, so no timing targets are documented.
