# 5. Building block view

## Level 1: whole repository

The repository has five script folders, one practice file and one overview README. The Markdown files named after each topic at the root (for example `Clean_Data.md`) are short component notes. They are not used by the scripts.

```mermaid
flowchart TD
    README["README.md: overview, learning path and setup"]
    Intro["Introduction folder: CSV loading scripts"]
    Clean["Clean Data folder: cleaning scripts"]
    Corr["Correlations folder: correlation script"]
    Plot["Plotting folder: plot script"]
    Scratch["Test Folder: plot scripts and sample JSON"]
    Practice["PANDAS_LEETCODE_PRACTICE.md: 15 practice problems"]
    README --> Intro
    README --> Clean
    README --> Corr
    README --> Plot
    README --> Scratch
    README --> Practice
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Overview and setup | Learning path, setup steps, suggested structure | `README.md` |
| Introduction, load CSV | Read a CSV and print it in full | `Introduction/Load CSV file/check.py` |
| Introduction, DataFrame display | Read a CSV, print it, change the display row limit | `Introduction/Red CSV and DataFrame/main.py` |
| Clean data, missing values | Drop or fill missing Calories values (constant, mean, median, mode) | `Clean Data/EmptyCells.py` |
| Clean data, wrong format | Convert Date to datetime and drop rows that fail | `Clean Data/WrongFormat.py` |
| Clean data, duplicates | Find and remove duplicate rows | `Clean Data/RevovingDuplicates.py` |
| Clean data, wrong values | Replace, cap or remove Duration values above 120 | `Clean Data/WrongData.py` |
| Correlations | Correlation table, strength labels, pair explanations | `Correlations/correlation.py` |
| Plotting | Plot the whole CSV and save plot.png | `Plotting/plot.py` |
| Test Folder (scratch) | Scatter and line plots. Not an automated test suite. | `Test Folder/main.py`, `Test Folder/plot_demo.py` |
| Sample JSON | Sample file in the scratch folder. No script reads it. | `Test Folder/data.json` |
| Practice problems | Problem list, solution code and explanation for 2877 to 2891 | `PANDAS_LEETCODE_PRACTICE.md` |

## Level 2

Not applicable: no block has internal layers. Each script runs from top to bottom. The largest script, `Clean Data/WrongData.py`, has three numbered examples. The practice file has one section per problem.
