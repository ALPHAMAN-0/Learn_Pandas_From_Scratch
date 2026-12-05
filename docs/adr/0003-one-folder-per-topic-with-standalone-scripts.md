# ADR-0003: One folder per topic with standalone scripts

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Each lesson is small and does not depend on the others. The README suggests a layout of notes/, examples/, exercises/ and mini-projects/. The repository does not use that layout. It uses topic folders with Title Case names, such as `Clean Data/` and `Correlations/`. Each folder holds one to four scripts. No shared module exists. The 15 practice problems are in one Markdown file.

## Decision
We organise lessons as one folder per topic. Each script runs directly with `python3` and does not import the others. Practice problems stay in one file, `PANDAS_LEETCODE_PRACTICE.md`.

## Alternatives Considered
### Alternative 1: The layout suggested in the README
- **Pros**: Matches the learning path in the README.
- **Cons**: Concepts and their practice would sit in different folders.
- **Why not**: (inferred) The repo was built by topic. The README suggestion was not followed.

### Alternative 2: A shared Python package with helper modules
- **Pros**: Code reuse.
- **Cons**: More setup. Learners must understand imports before they start.
- **Why not**: (inferred) Lessons are meant to be read on their own.

### Alternative 3: One Markdown file per practice problem
- **Pros**: Each problem has its own link.
- **Cons**: 15 small files to keep in step.
- **Why not**: (inferred) A single file keeps the whole list in one place.

## Consequences
### Positive
- Each folder is self-contained. A new topic is one new folder.

### Negative
- The README layout and the real layout differ. See [section 11](../architecture/11-risks-and-technical-debt.md), R-01.
- Some code is duplicated. `Plotting/plot.py` and `Test Folder/main.py` are identical.

### Risks
- Docs drift from the folders as new topics are added. Keep the README and the arc42 building block view in step.
