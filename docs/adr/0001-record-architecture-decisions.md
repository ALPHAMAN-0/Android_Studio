# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown; the date above is the date this record was created.

## Context
The app has several structural choices that are not written down in the repository. The root
`ARCHITECTURE.md` and the short notes beside it describe the layout, but they do not explain why
choices were made or what they cost. A future change to storage, encryption or the platform
would need that reasoning.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`, numbered in order,
using the Nygard format from adr.github.io. Accepted ADRs are not rewritten. A change of
decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in code comments and the root notes
- **Pros**: No extra files. The notes already exist.
- **Cons**: The notes describe structure but not reasons. Comments are scattered and easy to lose.
- **Why not**: The reasons for the storage and encryption choices matter for the risks in
  arc42 section 11.

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit for non-developers.
- **Cons**: Drifts from the code. Not reviewed in pull requests.
- **Why not**: (inferred) The team works in the repository. The brief for this set asks for docs
  that change with the code.

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code they affect.
- New contributors can see why the storage design looks the way it does.

### Negative
- Each significant change needs a short extra document.

### Risks
- ADRs can go stale if authors skip them. The docs index says to add one for each new decision.
