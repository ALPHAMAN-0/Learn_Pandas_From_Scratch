# 3. Context and scope

## Business context

| Partner | What they give or receive |
|---------|---------------------------|
| Learner | Runs the scripts, reads the notes and solves the practice problems. |
| Repository maintainer | Writes and updates the lessons, sample data and docs. |
| LeetCode website | Source of the problem statements. The practice file links to each problem. The code makes no call to it. |

## Technical context

| Interface | Direction | Detail |
|-----------|-----------|--------|
| Local CSV files | In | Each script reads data.csv from the current folder. |
| Local PNG files | Out | Plot scripts write plot.png, plot_duration_vs_calories.png or plot_duration_over_time.png to the current folder. |
| Terminal | Out | Scripts print tables and messages with `print()`. |
| Python packages (pandas, matplotlib) | In, at install time | Installed with `pip` from the Python package index, from the README setup steps. |
| LeetCode problem pages | Link only | Hyperlinks in `PANDAS_LEETCODE_PRACTICE.md`. No runtime interface. |

```mermaid
flowchart LR
    Learner["Learner"] -->|"runs scripts"| Scripts["Python scripts in topic folders"]
    Scripts -->|"reads"| CSV["data.csv in the same folder"]
    Scripts -->|"writes"| PNG["PNG plot files"]
    Scripts -->|"prints"| Terminal["Terminal output"]
    Scripts -->|"uses"| Libs["pandas and matplotlib"]
    Learner -->|"reads"| Notes["README and practice notes"]
    Notes -->|"links to"| LeetCode["LeetCode problem pages"]
```

## Scope

In scope: the scripts, sample data, notes and practice file in this repository.

Out of scope: running the lessons in a hosted environment, and any user accounts, data uploads or stored results.
