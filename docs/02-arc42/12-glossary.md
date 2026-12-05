# 12. Glossary

This section defines the terms used in the repository and in these docs.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short numbered document about one significant decision, kept in [the ADR folder](../04-adr/README.md). |
| Agg backend | A matplotlib drawing mode that writes images without a display window. |
| arc42 | A standard 12-section template for describing a software architecture. These docs use it in [this folder](README.md). |
| C4 model | A way to draw an architecture at several zoom levels: context, containers, components and code. See [the C4 pages](../03-c4-model/README.md). |
| concat | Joins tables one after another. |
| corr | Computes the correlation between numeric columns. The default method is Pearson (inferred from pandas defaults). |
| Correlation | A number from -1 to 1 that shows how two columns move together. The scripts label values of 0.6 or more as good. |
| CSV | Comma-separated values. The text format of the sample data files. |
| DataFrame | pandas table with labelled rows and columns. |
| drop_duplicates | Removes repeated rows. |
| dropna | Removes rows or columns that contain missing values. |
| duplicated | Marks each row that repeats an earlier row. |
| fillna | Replaces missing values with a value you choose, such as a mean. |
| groupby | Splits rows into groups so that a function can run on each group. |
| LeetCode | Online coding practice site. The practice file uses its problem numbers and titles. |
| MADR | Markdown Architectural Decision Records, the format of the [ADR files](../04-adr/README.md). |
| melt | Reshapes a wide table into a long table. |
| NaN | Not a Number. pandas marks a missing numeric value this way. |
| NaT | Not a Time. pandas marks a missing or invalid date this way. |
| pivot | Reshapes a table so that values of one column become new columns. |
| PNG | Portable Network Graphics. The image format of the saved plots. |
| RTM | Requirements traceability matrix. The table in [the RTM](../05-rtm/README.md) that links each requirement to its design, code and tests. |
| Series | pandas column or one-dimensional list of values. |
| to_datetime | Converts text to date and time values. |
| Topic folder | A folder for one lesson, with its scripts and its `data.csv`. |
| Virtual environment | An isolated Python install for one project, created in the setup steps of the README. |

**Evidence:** `PANDAS_LEETCODE_PRACTICE.md`, `Clean Data/`, `Correlations/correlation.py`, `Plotting/plot.py`, `README.md` (Setup).
