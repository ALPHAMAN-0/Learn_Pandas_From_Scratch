# C4 Level 2: Containers, Pandas Lessons

This diagram zooms into the Pandas Lessons box. It shows the four parts of the repository that run or store something, the people who use them, and the external libraries they import. It is for technical readers.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    pandas["<b>pandas library</b><br/>[External System]"]
    mpl["<b>matplotlib library</b><br/>[External System]"]
    leetcode["<b>LeetCode website</b><br/>[External System]"]

    subgraph boundary ["Pandas Lessons [Software System]"]
        scripts["<b>Lesson Scripts</b><br/>[Container: Python 3 scripts]<br/>Load, clean, correlate and plot the sample data, and print the results"]
        data[("<b>Sample Data Files</b><br/>[Container: CSV files]<br/>Input tables, one data.csv per topic folder")]
        notes["<b>Lesson Notes</b><br/>[Container: Markdown files]<br/>Topic notes, the README learning path and 15 practice problems"]
        images[("<b>Plot Image Files</b><br/>[Container: PNG files]<br/>Plots saved by the plot scripts in the folder they run from")]
    end

    learner -->|"Runs scripts in a terminal using<br/>[Python 3]"| scripts
    learner -->|"Reads<br/>[Markdown]"| notes
    maintainer -->|"Edits lessons and data using<br/>[Git]"| scripts
    maintainer -->|"Edits notes using<br/>[Git]"| notes
    scripts -->|"Reads data.csv from the same folder using<br/>[pandas read_csv]"| data
    scripts -->|"Writes PNG files using<br/>[matplotlib savefig]"| images
    scripts -->|"Imports table functions from<br/>[Python import]"| pandas
    scripts -->|"Imports plot functions from<br/>[Python import]"| mpl
    notes -.->|"Links to problem pages, no runtime call<br/>[HTTPS link]"| leetcode

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner,maintainer c4person
    class scripts,data,notes,images c4container
    class pandas,mpl,leetcode c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Lesson Scripts | Container | Python 3 with pandas and matplotlib | Ten standalone scripts in the topic folders. Each one runs from top to bottom and prints its results. Details in [Level 3](03-component.md). |
| Sample Data Files | Data store | CSV files | Six `data.csv` files, one in each topic folder that has a script reading it. The scripts only read them. `Test Folder/data.json` is also here, but no script reads it. |
| Lesson Notes | Container | Markdown | The README learning path, the root notes such as `Clean_Data.md`, and `PANDAS_LEETCODE_PRACTICE.md` with 15 practice problems (2877 to 2891). The scripts do not use them. |
| Plot Image Files | Data store | PNG files | Files written by the plot scripts into the folder they run from: `plot.png`, `plot_duration_vs_calories.png` and `plot_duration_over_time.png`. Two of them are already committed under `Test Folder/`. |
| Learner | Person | Terminal | Runs the scripts and reads the notes. |
| Maintainer | Person | Git | Changes the scripts, data, notes and docs. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Lesson Scripts | Runs a script from its topic folder | Python 3 in a terminal |
| Learner | Lesson Notes | Reads the notes | Markdown |
| Maintainer | Lesson Scripts | Edits the scripts | Git |
| Maintainer | Lesson Notes | Edits the notes | Git |
| Lesson Scripts | Sample Data Files | Reads `data.csv` by a relative path | pandas `read_csv` |
| Lesson Scripts | Plot Image Files | Writes PNG files | matplotlib `savefig` |
| Lesson Scripts | pandas library | Imports table functions | Python import |
| Lesson Scripts | matplotlib library | Imports plot functions (the plot scripts only) | Python import |
| Lesson Notes | LeetCode website | Links to each problem page. No runtime call. | HTTPS link |

The scripts do not talk to each other, to a server or to a database. Each one is started by hand.

**Evidence:** `git ls-files` (folder layout), `Clean Data/EmptyCells.py`, `Clean Data/RevovingDuplicates.py`, `Clean Data/WrongData.py`, `Clean Data/WrongFormat.py`, `Correlations/correlation.py`, `Plotting/plot.py`, `Test Folder/main.py`, `Test Folder/plot_demo.py`, `Introduction/Load CSV file/check.py`, `Introduction/Red CSV and DataFrame/main.py`, `PANDAS_LEETCODE_PRACTICE.md`, `README.md`.
