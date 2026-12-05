---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The root `ARCHITECTURE.md` and the short notes beside it
describe the layout but not the reasons for it. How should decisions be recorded so they stay
next to the code and are easy to review?

## Decision Drivers

* Decisions must stay in the repository, next to the code they describe
* Reviewers must see the options and trade-offs, not only the result
* The format must be plain text that any editor and GitHub render

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, changes in the same commit (or pull request) as the code, and has a well-known
structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change that alters the architecture adds a new ADR in the same commit (or pull request) as the
code change. The [ADR index](README.md) lists every record. Reviewers check this with the
checklist in the [Docs as Code guide](../01-docs-as-code/README.md#review-checklist-for-every-pull-request).

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short (Context, Decision, Consequences).
* Bad, because it has no standard place for the options that were rejected (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit for non-developers.
* Bad, because it drifts from the code and is not reviewed with code changes (inferred).

### No written records

* Good, because nothing extra to write.
* Bad, because the reasons behind the storage and encryption choices stay lost, which matters
  for the risks in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md) (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the first
commit with ADRs, `8a49e5d` (2026-12-05), and `Unlimitade Storage/package.json`, which shows the
project has no decision log of its own. This record replaces the 2026-12-05 Nygard-format record
`0001-record-architecture-decisions.md`, which had the same decision and was renamed when the
docs moved to this layout. The decision is the record format itself, so no earlier date exists.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

The MADR format: https://adr.github.io/madr/
