# Requirements Traceability Matrix

Requirements come from two places: the README, which describes the learning path, setup and planned folders, and the code, which implements some behaviour the README does not name. Each row names its source. The matrix was traced against commit `7a41441` (the repository HEAD on 2026-12-06). Its requirement IDs were first assigned on 2026-12-05 and are never renumbered.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Provide notes on core pandas concepts (Series, DataFrame, groupby, merge) | `README.md` (Learning Path, section 1) | [§5](../02-arc42/05-building-block-view.md) | Not implemented: no notes folder. Partial overlap in `PANDAS_LEETCODE_PRACTICE.md` | None (no automated test) | Not implemented |
| FR-02 | Provide runnable examples in an examples folder | `README.md` (Learning Path, section 2) | [§5](../02-arc42/05-building-block-view.md) | Not implemented: no examples folder. Topic scripts serve a similar purpose, for example `Introduction/Red CSV and DataFrame/main.py` | None (no automated test) | Not implemented |
| FR-03 | Read a CSV file into a DataFrame and print it | `README.md` (Learning Path, "Reading/writing files") | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-use-python-and-pandas.md) | `Introduction/Load CSV file/check.py`, `Introduction/Red CSV and DataFrame/main.py` | None (no automated test) | Partial |
| FR-04 | Handle missing values with dropna and fillna (constant, mean, median, mode) | `README.md` (Learning Path, "Handling missing values") | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-one-folder-per-topic-with-standalone-scripts.md) | `Clean Data/EmptyCells.py` | None (no automated test) | Implemented |
| FR-05 | Find and remove duplicate rows | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Clean Data/RevovingDuplicates.py` | None (no automated test) | Implemented |
| FR-06 | Convert wrong date text to datetime and drop rows that cannot be read | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Clean Data/WrongFormat.py` | None (no automated test) | Implemented |
| FR-07 | Fix out-of-range values by replacing, capping or removing rows | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `Clean Data/WrongData.py` | None (no automated test) | Implemented |
| FR-08 | Show correlation between numeric columns with plain-language strength labels | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Correlations/correlation.py` | None (no automated test) | Implemented |
| FR-09 | Plot the CSV data and save the plot as a PNG file | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-save-plots-as-png-with-agg-backend.md) | `Plotting/plot.py`, `Test Folder/main.py` | None (no automated test) | Implemented |
| FR-10 | Draw a scatter plot and a time-series line plot and save both as PNG files | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Test Folder/plot_demo.py` | None (no automated test) | Implemented |
| FR-11 | Provide 15 LeetCode-style practice problems with solution and explanation | `README.md` (LeetCode Practice) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-one-folder-per-topic-with-standalone-scripts.md) | `PANDAS_LEETCODE_PRACTICE.md` | None (no automated test) | Implemented |
| FR-12 | Provide guided exercises with expected outputs | `README.md` (Learning Path, section 3) | [§5](../02-arc42/05-building-block-view.md) | Not implemented: no exercises folder. The five tasks are listed in `README.md` with no expected outputs | None (no automated test) | Not implemented |
| FR-13 | Provide four mini projects (sales, student scores, Netflix trends, weather) | `README.md` (Learning Path, section 4) | [§5](../02-arc42/05-building-block-view.md) | Not implemented: no mini-projects folder | None (no automated test) | Not implemented |
| FR-14 | Document how to create a virtual environment and install pandas | `README.md` (Setup) | [§7](../02-arc42/07-deployment-view.md) | `README.md` | None (no automated test) | Implemented |
| FR-15 | Show a DataFrame in full and change the pandas display row limit | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `Introduction/Red CSV and DataFrame/main.py` | None (no automated test) | Implemented |
| FR-16 | The correlation script runs with built-in demo data when `data.csv` is missing | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `Correlations/correlation.py` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Explanations in code comments and notes are simple enough for beginners | `README.md` (Who is this for) | [§10](../02-arc42/10-quality-requirements.md) | `Correlations/correlation.py`, `Clean Data/WrongData.py` | None (no automated test) | Unverified |
| NFR-02 | Each topic folder runs with its own sample data and no download | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-ship-sample-data-per-topic-folder.md) | `Clean Data/data.csv`, `Correlations/data.csv`, `Plotting/data.csv`, `Test Folder/data.csv`, `Introduction/Load CSV file/data.csv`, `Introduction/Red CSV and DataFrame/data.csv` | None (no automated test) | Implemented |
| NFR-03 | Plot scripts save images without a display | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0005](../04-adr/0005-save-plots-as-png-with-agg-backend.md) | `Plotting/plot.py`, `Test Folder/main.py`. `Test Folder/plot_demo.py` does not set the Agg backend | None (no automated test) | Partial |
| NFR-04 | Declare dependencies with versions so the setup is repeatable | `README.md` (Setup) | [§7](../02-arc42/07-deployment-view.md), [§10](../02-arc42/10-quality-requirements.md) | Not implemented: no dependency file. `README.md` installs pandas only, though matplotlib is also used | None (no automated test) | Not implemented |
| NFR-05 | A script that needs `data.csv` and cannot find it stops with a message that says what to do | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `Test Folder/plot_demo.py` prints a message. `Plotting/plot.py`, `Test Folder/main.py` and the `Clean Data/` scripts stop with a Python error | None (no automated test) | Partial |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 21 (16 FR, 5 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 12 / 3 / 5 / 1 / 0 |

## Gaps

- **No automated test:** all 21 requirements. Nothing in the repository checks the printed output of any script.
- **Stated but not implemented:** FR-01 (notes folder), FR-02 (examples folder), FR-12 (exercises with expected outputs), FR-13 (mini projects folder), NFR-04 (dependency file with versions).
- **Partial:** FR-03 (CSV reading is present; Excel and JSON reading and all writing are missing), NFR-03 (`Test Folder/plot_demo.py` does not set the Agg backend), NFR-05 (only one script prints a readable message).
- **Unverified:** NFR-01 (judged by reading only, not by a test).
- **Added on 2026-12-06:** FR-15 and FR-16 (behaviour the code shows but the previous matrix did not list), NFR-05 (error behaviour when `data.csv` is missing).
