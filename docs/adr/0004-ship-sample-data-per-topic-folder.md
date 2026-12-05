# ADR-0004: Ship sample data in each topic folder

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The scripts open data.csv by a relative path, from the folder the learner runs them in. Six topic folders each hold a data.csv. Some copies are shorter, and the one in `Clean Data/` has gaps and wrong values that the cleaning scripts expect (inferred from the scripts). The README suggests a data/ folder for learners' own datasets. No shared data folder exists.

## Decision
Each topic folder carries its own data.csv. Scripts read it by relative path and must be run from their own folder.

## Alternatives Considered
### Alternative 1: One shared data folder at the root
- **Pros**: No copies.
- **Cons**: Every script needs a different path. The lesson becomes harder to read alone.
- **Why not**: (inferred) Keeps each lesson self-contained.

### Alternative 2: Download the data when the script runs
- **Pros**: No files to keep in step.
- **Cons**: Needs a network connection. Breaks if the link changes.
- **Why not**: (inferred) Learners may work offline. No script does this.

## Consequences
### Positive
- Every lesson runs after a clone and a pandas install.
- The cleaning lesson can use data with known faults.

### Negative
- Several copies of similar data sit in the repo.
- Running a script from the repo root fails for most scripts.

### Risks
- A copy changes in one folder and not in another. The output of a lesson then changes without notice.
