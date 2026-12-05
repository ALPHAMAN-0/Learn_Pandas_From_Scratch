# 5. Building block view

This section shows the repository as a set of building blocks: the topic folders with their scripts, the sample data, the notes and the practice file.

## Level 1: whole repository

The repository holds five topic folders with scripts, one practice file and the overview README. The Markdown files named after each topic at the root (for example `Clean_Data.md`) are short component notes. The scripts do not use them. Diagram: [C4 Level 2: Containers](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Lesson Scripts | Ten standalone scripts in five topic folders. Each one loads, cleans, correlates or plots a CSV file and prints the results. | `Introduction/`, `Clean Data/`, `Correlations/`, `Plotting/`, `Test Folder/` |
| Sample Data Files | One `data.csv` per topic folder that needs one. The scripts only read them. | `Clean Data/data.csv`, `Correlations/data.csv`, `Plotting/data.csv`, `Test Folder/data.csv`, `Introduction/Load CSV file/data.csv`, `Introduction/Red CSV and DataFrame/data.csv` |
| Plot Image Files | PNG files written by the plot scripts. Two are committed under the scratch folder. | `Test Folder/plot.png`, `Test Folder/plot_duration_vs_calories.png` |
| Lesson Notes | Overview and setup, and short notes per topic. | `README.md`, `Clean_Data.md`, `Correlations.md`, `Introduction.md`, `Plotting.md`, `Test_Folder.md`, `Leetcode_Practice.md` |
| Practice problems | Problem list, solution code and explanation for problems 2877 to 2891. | `PANDAS_LEETCODE_PRACTICE.md` |
| Architecture notes | Earlier architecture notes, kept as they were. Not used by the scripts. | `ARCHITECTURE.md` |

## Level 2: inside the Lesson Scripts block

Diagram and element table: [C4 Level 3: Components](../03-c4-model/03-component.md). Each script below is one component. The table gives its responsibility and its source path.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Load CSV script | Reads the CSV and prints the whole table. | `Introduction/Load CSV file/check.py` |
| DataFrame display script | Reads a CSV, prints it, and changes the display row limit (`max_rows`). | `Introduction/Red CSV and DataFrame/main.py` |
| Missing values script | Drops or fills missing Calories values with a constant, the mean, the median or the mode. | `Clean Data/EmptyCells.py` |
| Duplicates script | Finds and removes duplicate rows. | `Clean Data/RevovingDuplicates.py` |
| Date format script | Converts Date to datetime and drops rows that cannot be read. | `Clean Data/WrongFormat.py` |
| Out-of-range values script | Replaces, caps or removes Duration values above 120. | `Clean Data/WrongData.py` |
| Correlation script | Prints the correlation table, strength labels and two pair explanations. | `Correlations/correlation.py` |
| Whole-CSV plot script | Plots the whole CSV and saves `plot.png`. | `Plotting/plot.py` |
| Scatter and line plot script | Saves a scatter plot and a time-series plot. Scratch code, not an automated test suite. | `Test Folder/plot_demo.py` |
| Scratch plot script | Identical copy of the whole-CSV plot script. | `Test Folder/main.py` |

Interfaces between blocks: none. No script imports another script, and no shared module exists ([ADR-0003](../04-adr/0003-one-folder-per-topic-with-standalone-scripts.md)). The only shared dependencies are the pandas and matplotlib packages.

**Evidence:** `git ls-files` (folder layout), the ten script files in the table, `ARCHITECTURE.md` (section 2, directory map).
