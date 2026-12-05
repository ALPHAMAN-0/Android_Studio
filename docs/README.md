# Android_Studio documentation

This folder documents the `Unlimitade Storage` app in this repository. The repository holds one
Android app (a Capacitor shell around a React web app). It is not a collection of exercises.

Status of the documentation: written on 2026-12-05 by reading the source. Some statements are
marked `(inferred)`.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, 12 sections, one file per section |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirements, design, code, tests and status |

## Docs as code

These rules apply to every change in this repository.

- The docs live in the repository next to the code. They are Markdown files, and diagrams use Mermaid.
- Change the docs in the same pull request as the code they describe.
- Each new architectural decision gets a new ADR in `docs/adr/`. Never rewrite an accepted ADR.
  To change a decision, write a new ADR that supersedes the old one and update the old status.
- Each new requirement gets a row in `docs/requirements/traceability-matrix.md`.
- Repository paths in backticks must exist. Check them before you merge.
- Do not put secrets, tokens, keys or personal data in the docs. Name environment variables only.

## Related files outside this folder

The repository root also has `README.md`, `ARCHITECTURE.md`, `CLAUDE.md` and short notes
(`Pages.md`, `Hooks.md` and others). These files predate this folder. They are not the source of truth
for the architecture. The arc42 files in `docs/architecture/` are.
