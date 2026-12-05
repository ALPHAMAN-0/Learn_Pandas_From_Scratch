---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Save plots as PNG files with the Agg backend

## Context and Problem Statement

Learners run the plot scripts from a terminal, and the session may have no display. `Plotting/plot.py` and `Test Folder/main.py` (identical copies) call `matplotlib.use('Agg')` before they import `pyplot`, save `plot.png` and print a message. `Test Folder/plot_demo.py` saves two PNG files and wraps `plt.show()` in a `try` block, but it does not set the Agg backend. How should the plot scripts show their output?

## Decision Drivers

* Plot scripts must run in a plain terminal, with no display.
* Learners must be able to open or compare the plots afterwards.

## Considered Options

* Save plots as PNG files in the current folder, with the Agg backend (chosen)
* Open an interactive window only
* Show plots inline in Jupyter

## Decision Outcome

Chosen option: "Save plots as PNG files in the current folder, with the Agg backend", because the scripts must run in a plain terminal and the saved files can be opened or compared. Scripts that must run without a display set the Agg backend.

### Consequences

* Good, because plots are saved as files that learners can open or compare.
* Good, because the plot scripts run in a terminal.
* Bad, because `Test Folder/plot_demo.py` does not set the Agg backend, so its behaviour depends on the machine (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-08).
* Bad, because the import lines are repeated in two files, and `import sys` in those files is not used.

### Confirmation

`grep -n "matplotlib.use" *` on the plot scripts shows the Agg call before the `pyplot` import. Adding a plot script without it needs a reason in its comments.

## Pros and Cons of the Options

### Open an interactive window only

* Good, because the plot appears at once.
* Bad, because it fails or blocks when no display exists (inferred).

### Show plots inline in Jupyter

* Good, because plots appear under the code.
* Bad, because it needs Jupyter, which the README lists only as optional.
* Bad, because the lessons are plain Python scripts (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `Plotting/plot.py` (first added on 2026-05-25, commit `abbb545`, which also introduced the Agg call), `Test Folder/main.py`, `Test Folder/plot_demo.py`. Files that the plot scripts write are listed in [arc42 section 7](../02-arc42/07-deployment-view.md). The original reasoning was not recorded; points marked (inferred) are reconstructed.
