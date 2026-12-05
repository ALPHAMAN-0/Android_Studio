# Unlimitade Storage: documentation

Unlimitade Storage is an Android file storage app (Capacitor 7 around a React 19 web app). It stores
files as messages in the user's own private Telegram channel and keeps the file index on the device.
The app's code is in the `Unlimitade Storage/` folder.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or building it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |
| Concerned about security | [arc42 §11 Risks and technical debt](02-arc42/11-risks-and-technical-debt.md) |

## Other documentation

Not applicable: this folder holds only the five pillars. The repository's other notes are outside
this folder (see below).

## Related files outside this folder

- `README.md` (repository root): a short architecture diagram.
- `ARCHITECTURE.md`, `CLAUDE.md`, `Instruction.md` and the short notes at the root (`Pages.md`,
  `Services.md`, `Hooks.md` and others): notes that predate this folder. The folders they name
  (`AppShell`, `Services`) are not the real folders. The arc42 and C4 pages are the source of truth
  (see [arc42 §11](02-arc42/11-risks-and-technical-debt.md), R-16).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `8a49e5d` | Whole repository, all five pillars. Migrated from the 2026-12-05 layout. Source read as of this commit |
