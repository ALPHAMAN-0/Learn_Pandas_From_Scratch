# ADR-0002: Use Python 3 and pandas for the lessons

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The repository teaches data analysis with pandas to beginners. Every script imports pandas. The README asks learners to install Python 3 and `pip install pandas`. Plot scripts also import matplotlib. The lessons must run on a plain local machine with no server.

## Decision
We use Python 3 and the pandas library for all lesson and practice code.

## Alternatives Considered
### Alternative 1: R with the tidyverse
- **Pros**: Strong for statistics. Common in some courses.
- **Cons**: A different language from the README setup. Needs a separate install.
- **Why not**: (inferred) The repository is about pandas, and the setup is for Python.

### Alternative 2: Polars
- **Pros**: Fast. Modern API.
- **Cons**: Fewer beginner tutorials. The API differs from the pandas practice file.
- **Why not**: (inferred) The learning goal is pandas itself.

### Alternative 3: Spreadsheets only
- **Pros**: No code needed.
- **Cons**: Steps are not saved as scripts. Hard to repeat.
- **Why not**: (inferred) The repository is a programming course.

## Consequences
### Positive
- One library covers loading, cleaning, correlation and plotting.
- Practice matches a widely used skill.

### Negative
- The setup needs a Python install and a virtual environment.
- Some code needs a recent pandas. For example, `to_datetime` is called with `format="mixed"` in `Clean Data/WrongFormat.py` (inferred).

### Risks
- No pinned pandas version. A new pandas release can change output. See [section 11](../architecture/11-risks-and-technical-debt.md), R-02.
