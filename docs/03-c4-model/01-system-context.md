# C4 Level 1: System context, Pandas Lessons

This diagram shows Pandas Lessons as one box, the two kinds of people who use it, and the external libraries and website it relies on. It is for everyone.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Reads the notes, runs the scripts and solves the practice problems"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Writes the lessons, sample data and docs"])
    lessons["<b>Pandas Lessons</b><br/>[Software System]<br/>Teaches beginners to load, clean, summarise and plot tabular data with pandas"]
    pandas["<b>pandas library</b><br/>[External System]<br/>Reads CSV files and works with tables"]
    mpl["<b>matplotlib library</b><br/>[External System]<br/>Draws plots and saves them as PNG files"]
    leetcode["<b>LeetCode website</b><br/>[External System]<br/>Hosts the practice problem statements"]

    learner -->|"Runs scripts and reads notes using<br/>[Python 3 in a terminal]"| lessons
    maintainer -->|"Updates lessons, data and docs using<br/>[Git]"| lessons
    lessons -->|"Imports table functions from<br/>[Python import]"| pandas
    lessons -->|"Imports plot functions from<br/>[Python import]"| mpl
    lessons -.->|"Links to problem pages, no runtime call<br/>[HTTPS link]"| leetcode

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class lessons c4system
    class pandas,mpl,leetcode c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Terminal and a text editor | Runs the scripts, reads the notes and solves the practice problems. |
| Maintainer | Person | Git | Writes and updates the lessons, sample data and docs. |
| Pandas Lessons | Software system | Python 3 scripts and Markdown files | The whole repository: lessons, sample data, notes and practice file. |
| pandas library | External system | Python package | Table functions that every script uses. Installed with `pip` during setup. |
| matplotlib library | External system | Python package | Plot functions used by the plot scripts. The README lists it as optional, but the plot scripts need it. |
| LeetCode website | External system | Web | Source of the problem statements. The practice file links to each problem. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Pandas Lessons | Runs scripts and reads notes | Python 3 in a terminal |
| Maintainer | Pandas Lessons | Updates lessons, data and docs | Git |
| Pandas Lessons | pandas library | Imports table functions | Python import |
| Pandas Lessons | matplotlib library | Imports plot functions | Python import |
| Pandas Lessons | LeetCode website | Links to problem pages. The code makes no call to it. | HTTPS link (dotted arrow) |

Out of scope: running the lessons in a hosted environment, and any user accounts, data uploads or stored results. The repository has no server, so no request from a user reaches it.

**Evidence:** `README.md` (Setup and LeetCode Practice), `PANDAS_LEETCODE_PRACTICE.md`, `Clean Data/EmptyCells.py` (the `pandas` import), `Plotting/plot.py` (the `matplotlib` import).
