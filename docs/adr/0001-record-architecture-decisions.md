# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository has several structural choices, such as topic folders, sample data per folder and the plotting backend. The reasons for them are not written down. The root `ARCHITECTURE.md` lists the layout but not the reasons. Contributors need a place to see why things are the way they are.

## Decision
We record architecture decisions as numbered ADRs in `docs/adr/`, using the Nygard format from adr.github.io.

## Alternatives Considered
### Alternative 1: Keep the reasons in the README
- **Pros**: One file. Readers already open it.
- **Cons**: The README is for learners. Decisions would mix with setup steps. No history of changes.
- **Why not**: (inferred) The README is a learning guide, not a decision log.

### Alternative 2: Use a team wiki
- **Pros**: Easy to edit in a browser.
- **Cons**: Not in the repository. Not reviewed in pull requests. Can drift from the code.
- **Why not**: (inferred) The repo keeps its docs next to the code.

## Consequences
### Positive
- Decisions are reviewed in the same pull request as the code.
- New contributors can see the reasons for the layout.

### Negative
- Each decision needs a small amount of writing.

### Risks
- ADRs can go stale if nobody updates them. Superseding them is the fix.
