# Architecture (arc42)

This folder holds the architecture of the `Unlimitade Storage` Android app, in the 12 arc42 sections
(https://arc42.org). The app is a Capacitor 7 shell around a React 19 web app. It stores files as
messages in a private Telegram channel through the user's own bot, and keeps the file index in a
local sql.js database saved to Capacitor Preferences. The project has no server of its own.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the app does, its key features, four quality goals and the stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Capacitor 7, Android SDK 23 to 35, Telegram 20 MB limit, no server, sql.js |
| 3 | [Context and scope](03-context-and-scope.md) | The app talks to the Telegram Bot API and to Device Preferences only |
| 4 | [Solution strategy](04-solution-strategy.md) | Capacitor around React, Telegram storage, sql.js index, AES-GCM settings |
| 5 | [Building block view](05-building-block-view.md) | Android Shell, Web App and the services layer, with source paths |
| 6 | [Runtime view](06-runtime-view.md) | Scenarios: app start, upload, preview of a split file, delete |
| 7 | [Deployment view](07-deployment-view.md) | Built on a developer machine, installed as an APK, no hosting |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Token and encryption, validation, errors, persistence, routing, security settings |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The six ADRs, linked to their records |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and ten measured scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Token in URLs, index loss, orphan messages, no tests, historical secret |
| 12 | [Glossary](12-glossary.md) | Terms such as chunk, file index, Preferences and thumbnail |

## Quick tour

For a 10-minute overview, read section 1 (goals), section 3 (context) and section 4 (strategy), then the
[C4 Level 2 container diagram](../03-c4-model/02-container.md). Section 5 lists the source paths.

## Related pages

- [Requirements traceability matrix](../05-rtm/README.md)
- [Architecture decision records](../04-adr/README.md)
- [C4 model](../03-c4-model/README.md)
