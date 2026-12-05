# 3. Context and scope

This section shows who uses the repository, which external systems it touches, and where its boundary lies.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner | Runs the scripts, reads the notes and solves the practice problems. | Printed tables, saved PNG plots and the lesson text. |
| Maintainer | Writes and updates the lessons, sample data and docs. | The repository, which the learner clones. |
| LeetCode website | Source of the problem statements. The practice file links to each problem. | Nothing. The code makes no call to it. |

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Local CSV files | CSV, read by `pd.read_csv` | Each script reads `data.csv` from the folder it is run from. |
| Local PNG files | PNG, written by `savefig` | The plot scripts write `plot.png`, `plot_duration_vs_calories.png` or `plot_duration_over_time.png` to the current folder. |
| Terminal | Plain text | Scripts print tables and messages with `print()`. |
| Python packages (pandas, matplotlib) | Python import | Installed with `pip` from the Python Package Index during setup, as the README describes. |
| LeetCode problem pages | HTTPS link | Hyperlinks in `PANDAS_LEETCODE_PRACTICE.md`. No runtime interface. |

Diagram: [C4 Level 1: System context](../03-c4-model/01-system-context.md).

## Scope

In scope: the scripts, sample data, notes and practice file in this repository.

Out of scope: running the lessons in a hosted environment, and any user accounts, data uploads or stored results.

**Evidence:** `README.md` (Setup), `PANDAS_LEETCODE_PRACTICE.md`, the plot and data-reading scripts in the topic folders.
