# Architecture (arc42)

This folder holds the architecture of the `Unlimitade Storage` Android app, in the 12 arc42 sections
(https://arc42.org). The app is a Capacitor shell around a React 19 web app. It stores files as
messages in a private Telegram channel through the user's own bot, and keeps the file index in a
local sql.js database saved to Capacitor Preferences. There is no server of the project's own.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decisions are in [../adr/README.md](../adr/README.md). Requirements are in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
