---
status: accepted
date: 2026-05-25
decision-makers: project maintainers
---

# One folder per topic with standalone scripts

## Context and Problem Statement

Each lesson is small and does not depend on the others. The README suggests a layout of `notes/`, `examples/`, `exercises/` and `mini-projects/`, but the repository does not use it. It uses one folder per topic with Title Case names, such as `Clean Data/` and `Correlations/`. Each folder holds one to four scripts, no shared module exists, and the 15 practice problems sit in one Markdown file. How should lessons be organised?

## Decision Drivers

* A learner must be able to read and run one lesson alone.
* A new topic should need only one new folder.

## Considered Options

* One folder per topic with standalone scripts (chosen)
* The layout suggested in the README
* A shared Python package with helper modules
* One Markdown file per practice problem

## Decision Outcome

Chosen option: "One folder per topic with standalone scripts", because each lesson can be read and run alone, and the repository was built by topic. Each script runs directly with `python3` and does not import the others. The practice problems stay in `PANDAS_LEETCODE_PRACTICE.md`.

### Consequences

* Good, because each folder is self-contained. A new topic is one new folder.
* Good, because a learner needs no knowledge of imports before starting.
* Bad, because the README layout and the real layout differ (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-01).
* Bad, because some code is duplicated: `Plotting/plot.py` and `Test Folder/main.py` are identical.

### Confirmation

No script in a topic folder imports a module from another topic folder. A review of a new topic checks that it follows this layout.

## Pros and Cons of the Options

### The layout suggested in the README

* Good, because it matches the learning path in the README.
* Bad, because concepts and their practice would sit in different folders (inferred).

### A shared Python package with helper modules

* Good, because code can be reused.
* Bad, because it needs more setup, and learners must understand imports before they start (inferred).

### One Markdown file per practice problem

* Good, because each problem has its own link.
* Bad, because 15 small files are harder to keep in step (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the topic folders, first added on 2026-05-25 (for example `Introduction/Load CSV file/check.py`, commit `1ab5f2c`), and `PANDAS_LEETCODE_PRACTICE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
