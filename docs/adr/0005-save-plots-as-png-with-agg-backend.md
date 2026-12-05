# ADR-0005: Save plots as PNG files with the Agg backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Learners run plot scripts from a terminal, and the session may have no display. `Plotting/plot.py` and `Test Folder/main.py` call `matplotlib.use('Agg')` before they import pyplot. They save plot.png and print a message. `Test Folder/plot_demo.py` saves two PNG files and wraps `plt.show()` in a try block. It does not set the Agg backend.

## Decision
Plot scripts write their output to PNG files in the current folder. Scripts that must run without a display set the Agg backend.

## Alternatives Considered
### Alternative 1: Open an interactive window only
- **Pros**: The plot appears at once.
- **Cons**: Fails or blocks when no display exists.
- **Why not**: (inferred) The scripts must run in a plain terminal.

### Alternative 2: Show plots inline in Jupyter
- **Pros**: Plots appear under the code.
- **Cons**: Needs Jupyter. The README lists Jupyter as optional.
- **Why not**: (inferred) The lessons are plain Python scripts.

## Consequences
### Positive
- Plots are saved as files that learners can open or compare.
- The plot scripts run in a terminal.

### Negative
- `Test Folder/plot_demo.py` does not set the Agg backend. Its behaviour depends on the machine.
- The import lines are repeated in two files. `import sys` in those files is not used.

### Risks
- PNG files are created in the working folder. Generated files can be committed by mistake. See [section 11](../architecture/11-risks-and-technical-debt.md), R-08 and R-09.
