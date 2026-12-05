# Requirements traceability matrix

Last reviewed: 2026-12-05.

## Sources and legend

Requirements come from two places. The README describes the learning path, setup and planned folders. The rest are inferred from the scripts and the practice file. Each row names its source.

Status values:

- **Implemented**: the code or content exists and matches the requirement.
- **Partial**: some of the requirement exists.
- **Not implemented**: the README or docs describe it, but the repo does not contain it.
- **Unverified**: cannot be decided by reading the code.

Design links point to the arc42 sections and ADRs in this docs folder. Implementation paths are repo-relative. No automated test exists in the repository, so every verification cell says None.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Provide notes on core pandas concepts (Series, DataFrame, groupby, merge) | README.md (Learning Path, section 1) | [§5](../architecture/05-building-block-view.md) | Not implemented: no notes folder. Partial overlap in `PANDAS_LEETCODE_PRACTICE.md` | None (no automated test) | Not implemented |
| FR-02 | Provide runnable examples in an examples folder | README.md (Learning Path, section 2) | [§5](../architecture/05-building-block-view.md) | Not implemented: no examples folder. Topic scripts serve a similar purpose, for example `Introduction/Red CSV and DataFrame/main.py` | None (no automated test) | Not implemented |
| FR-03 | Read a CSV file into a DataFrame and print it | README.md (Learning Path, "Reading/writing files") | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-use-python-and-pandas.md) | `Introduction/Load CSV file/check.py`, `Introduction/Red CSV and DataFrame/main.py` | None (no automated test) | Partial: CSV reading is present. Excel and JSON reading and all writing are not. |
| FR-04 | Handle missing values with dropna and fillna (constant, mean, median, mode) | README.md (Learning Path, "Handling missing values") | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-one-folder-per-topic-with-standalone-scripts.md) | `Clean Data/EmptyCells.py` | None (no automated test) | Implemented |
| FR-05 | Find and remove duplicate rows | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Clean Data/RevovingDuplicates.py` | None (no automated test) | Implemented |
| FR-06 | Convert wrong date text to datetime and drop rows that cannot be read | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Clean Data/WrongFormat.py` | None (no automated test) | Implemented |
| FR-07 | Fix out-of-range values by replacing, capping or removing rows | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Clean Data/WrongData.py` | None (no automated test) | Implemented |
| FR-08 | Show correlation between numeric columns with plain-language strength labels | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Correlations/correlation.py` | None (no automated test) | Implemented |
| FR-09 | Plot the CSV data and save the plot as a PNG file | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-save-plots-as-png-with-agg-backend.md) | `Plotting/plot.py`, `Test Folder/main.py` | None (no automated test) | Implemented |
| FR-10 | Draw a scatter plot and a time-series line plot and save both as PNG files | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `Test Folder/plot_demo.py` | None (no automated test) | Implemented |
| FR-11 | Provide 15 LeetCode-style practice problems with solution and explanation | README.md (LeetCode Practice) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-one-folder-per-topic-with-standalone-scripts.md) | `PANDAS_LEETCODE_PRACTICE.md` | None (no automated test) | Implemented |
| FR-12 | Provide guided exercises with expected outputs | README.md (Learning Path, section 3) | [§5](../architecture/05-building-block-view.md) | Not implemented: no exercises folder. The five tasks are listed in README.md with no expected outputs | None (no automated test) | Not implemented |
| FR-13 | Provide four mini projects (sales, student scores, Netflix trends, weather) | README.md (Learning Path, section 4) | [§5](../architecture/05-building-block-view.md) | Not implemented: no mini-projects folder | None (no automated test) | Not implemented |
| FR-14 | Document how to create a virtual environment and install pandas | README.md (Setup) | [§7](../architecture/07-deployment-view.md) | `README.md` | None (no automated test) | Implemented |
| NFR-01 | Explanations in code comments and notes are simple enough for beginners | README.md (Who is this for) | [§10](../architecture/10-quality-requirements.md) | `Correlations/correlation.py`, `Clean Data/WrongData.py` | None (no automated test) | Unverified: judged by reading, not by a test |
| NFR-02 | Each topic folder runs with its own sample data and no download | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-ship-sample-data-per-topic-folder.md) | `Clean Data/data.csv`, `Correlations/data.csv`, `Plotting/data.csv`, `Test Folder/data.csv`, `Introduction/Load CSV file/data.csv`, `Introduction/Red CSV and DataFrame/data.csv` | None (no automated test) | Implemented |
| NFR-03 | Plot scripts save images without a display | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-save-plots-as-png-with-agg-backend.md) | `Plotting/plot.py`, `Test Folder/main.py`. `Test Folder/plot_demo.py` does not set the Agg backend | None (no automated test) | Partial |
| NFR-04 | Declare dependencies with versions so the setup is repeatable | README.md (Setup) | [§7](../architecture/07-deployment-view.md), [§10](../architecture/10-quality-requirements.md) | Not implemented: no dependency file. README.md installs pandas only, though matplotlib is also used | None (no automated test) | Not implemented |

## Coverage summary

- Requirements: 14 functional (FR) and 4 non-functional (NFR), 18 in total.
- Requirements with automated tests: 0 of 18.
- Implemented: 9 FR (FR-04 to FR-11 and FR-14) and 1 NFR (NFR-02).
- Partial: 1 FR (FR-03) and 1 NFR (NFR-03).
- Not implemented: 4 FR (FR-01, FR-02, FR-12, FR-13) and 1 NFR (NFR-04).
- Unverified: 1 NFR (NFR-01).

## Gaps

Requirements without tests: all 18. Nothing in the repository checks the printed output of any script.

Documented features missing from the code:

- The notes folder and its topic notes (FR-01).
- The examples folder (FR-02).
- Excel and JSON reading, and writing of any file (FR-03).
- The exercises folder with expected outputs (FR-12).
- The mini-projects folder (FR-13).
- A dependency file with versions (NFR-04).
