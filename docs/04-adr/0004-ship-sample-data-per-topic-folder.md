---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# Ship sample data in each topic folder

## Context and Problem Statement

The scripts open `data.csv` by a relative path, from the folder the learner runs them in. Six topic folders each hold a `data.csv`. The copies are not the same: the `Clean Data/` copy has fewer rows and three rows with empty cells, which the missing-value and cleaning scripts use (inferred from the scripts). The README suggests a `data/` folder for the learner's own datasets, but no shared data folder exists. Where should the sample data live?

## Decision Drivers

* A learner must run each lesson after a clone and a pandas install, with no download.
* A lesson must be readable on its own.

## Considered Options

* Each topic folder carries its own `data.csv` (chosen)
* One shared data folder at the root
* Download the data when the script runs

## Decision Outcome

Chosen option: "Each topic folder carries its own `data.csv`", because every lesson then runs after a clone and a pandas install, and the cleaning lesson can use data with known faults. Scripts read the file by relative path and must be run from their own folder.

### Consequences

* Good, because every lesson runs after a clone and a pandas install.
* Good, because the cleaning lesson can use data with known faults.
* Bad, because several copies of similar data sit in the repository (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-07).
* Bad, because running a script from the repository root fails for most scripts (see R-03).

### Confirmation

Each topic folder that has a script that reads `data.csv` also has its own `data.csv`. `grep` for `read_csv` shows that each path is relative.

## Pros and Cons of the Options

### One shared data folder at the root

* Good, because there are no copies.
* Bad, because every script needs a different path, and the lesson is harder to read alone (inferred).

### Download the data when the script runs

* Good, because there are no files to keep in step.
* Bad, because it needs a network connection and breaks if the link changes (inferred).
* Bad, because learners may work offline (inferred). No script does this.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the `data.csv` files, first added on 2026-05-25 (for example `Introduction/Load CSV file/data.csv`, commit `1ab5f2c`), and the `pd.read_csv` calls in the scripts. The original reasoning was not recorded; points marked (inferred) are reconstructed.
