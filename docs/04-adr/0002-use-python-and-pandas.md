---
status: accepted
date: 2026-05-24
decision-makers: project maintainers
---

# Use Python 3 and pandas for the lessons

## Context and Problem Statement

The repository teaches data analysis with pandas to beginners. Every script imports pandas, and the plot scripts also import matplotlib. The README asks learners to install Python 3 and run `pip install pandas`. The lessons must run on a plain local machine with no server. Which language and library should the lessons use?

## Decision Drivers

* The lessons must run on a plain local machine with no server.
* The learning goal is pandas itself (inferred).
* One library should cover loading, cleaning, correlation and plotting.

## Considered Options

* Python 3 with pandas
* R with the tidyverse
* Polars
* Spreadsheets only

## Decision Outcome

Chosen option: "Python 3 with pandas", because the repository is about pandas, the README setup is for Python, and one library covers loading, cleaning, correlation and plotting.

### Consequences

* Good, because one library covers loading, cleaning, correlation and plotting.
* Good, because the practice matches a widely used data skill (inferred).
* Bad, because the setup needs a Python install and a virtual environment.
* Bad, because some code needs a recent pandas. For example, `pd.to_datetime` is called with `format="mixed"` in `Clean Data/WrongFormat.py` (inferred).

### Confirmation

Every script in the topic folders imports pandas, and the README setup installs it with `pip install pandas`. A new lesson in another language would break this decision and needs a new ADR.

## Pros and Cons of the Options

### R with the tidyverse

* Good, because it is strong for statistics and common in some courses.
* Bad, because it is a different language from the README setup and needs a separate install.
* Bad, because the repository is about pandas, not R (inferred).

### Polars

* Good, because it is fast and has a modern API.
* Bad, because it has fewer beginner tutorials (inferred).
* Bad, because its API differs from the pandas practice file.

### Spreadsheets only

* Good, because no code is needed.
* Bad, because the steps are not saved as scripts and are hard to repeat.
* Bad, because the repository is a programming course (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (pandas install step, first added on 2026-05-24), `Introduction/Load CSV file/check.py`, `Clean Data/WrongFormat.py`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
