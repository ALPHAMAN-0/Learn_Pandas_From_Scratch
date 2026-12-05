# C4 Level 3: Components, Lesson Scripts container

This diagram zooms into the Lesson Scripts container. Each lesson script is one component, grouped by its topic folder. It is for developers who change or add a lesson.

## Lesson Scripts (container)

```mermaid
flowchart TB
    data[("<b>Sample Data Files</b><br/>[Container: CSV files]")]
    images[("<b>Plot Image Files</b><br/>[Container: PNG files]")]

    subgraph intro ["Introduction [Topic folders]"]
        load["<b>Load CSV Script</b><br/>[Component: Python script]<br/>Reads the CSV and prints the whole table"]
        display["<b>DataFrame Display Script</b><br/>[Component: Python script]<br/>Prints the table and changes the display row limit"]
    end
    subgraph clean ["Clean Data [Topic folder]"]
        missing["<b>Missing Values Script</b><br/>[Component: Python script]<br/>dropna, then fillna with a constant, mean, median or mode"]
        dupes["<b>Duplicates Script</b><br/>[Component: Python script]<br/>Finds and removes duplicate rows"]
        dateformat["<b>Date Format Script</b><br/>[Component: Python script]<br/>Converts Date to datetime and drops rows that fail"]
        wrongvalues["<b>Out-of-range Values Script</b><br/>[Component: Python script]<br/>Sets, caps or removes Duration values above 120"]
    end
    subgraph corr ["Correlations [Topic folder]"]
        correlation["<b>Correlation Script</b><br/>[Component: Python script]<br/>Correlation table with plain-language strength labels"]
    end
    subgraph plotting ["Plotting and Test Folder [Topic folders]"]
        plot["<b>Whole-CSV Plot Script</b><br/>[Component: Python script]<br/>Plots the whole CSV and saves plot.png"]
        demo["<b>Scatter and Line Plot Script</b><br/>[Component: Python script]<br/>Saves a scatter plot and a time-series plot"]
        scratch["<b>Scratch Plot Script</b><br/>[Component: Python script]<br/>Same code as the whole-CSV plot script"]
    end

    load -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    display -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    missing -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    dupes -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    dateformat -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    wrongvalues -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    correlation -->|"Reads data.csv, or uses built-in demo data, using<br/>[pandas read_csv]"| data
    plot -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    demo -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    scratch -->|"Reads data.csv using<br/>[pandas read_csv]"| data
    plot -->|"Writes plot.png using<br/>[matplotlib savefig]"| images
    demo -->|"Writes two PNG files using<br/>[matplotlib savefig]"| images

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class data,images c4container
    class load,display,missing,dupes,dateformat,wrongvalues,correlation,plot,demo,scratch c4component
    style intro fill:none,stroke:#444444,stroke-dasharray:5 5
    style clean fill:none,stroke:#444444,stroke-dasharray:5 5
    style corr fill:none,stroke:#444444,stroke-dasharray:5 5
    style plotting fill:none,stroke:#444444,stroke-dasharray:5 5
```

Every arrow to `Sample Data Files` is a read. Every script is started by the learner from its own folder, so that relationship is shown in the table below, not in the diagram. The `Scratch Plot Script` and the `Whole-CSV Plot Script` are identical copies; both are shown because both exist in the repository.

## Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Load CSV Script | Component | Python, pandas | Reads the CSV and prints the whole table. | `Introduction/Load CSV file/check.py` |
| DataFrame Display Script | Component | Python, pandas | Prints the table, prints the current display row limit and changes it. | `Introduction/Red CSV and DataFrame/main.py` |
| Missing Values Script | Component | Python, pandas | Prints the table after `dropna()` and after `fillna()` with 130, the mean, the median and the mode of Calories. | `Clean Data/EmptyCells.py` |
| Duplicates Script | Component | Python, pandas | Shows `duplicated()` results and `drop_duplicates()`. If the file has no duplicate, it adds one demo row first. | `Clean Data/RevovingDuplicates.py` |
| Date Format Script | Component | Python, pandas | Converts Date with `to_datetime(format="mixed", errors="coerce")` and drops rows where Date is NaT. | `Clean Data/WrongFormat.py` |
| Out-of-range Values Script | Component | Python, pandas | Shows three ways to fix Duration above 120: replace one value, cap at 120, remove the rows. | `Clean Data/WrongData.py` |
| Correlation Script | Component | Python, pandas | Prints the correlation table for numeric columns and labels two pairs. Uses built-in demo data when `data.csv` is missing. | `Correlations/correlation.py` |
| Whole-CSV Plot Script | Component | Python, pandas, matplotlib | Sets the Agg backend, plots the whole CSV with `df.plot()` and saves `plot.png`. | `Plotting/plot.py` |
| Scatter and Line Plot Script | Component | Python, pandas, matplotlib | Saves a Duration vs Calories scatter plot and, when Date has values, a Duration over time line plot. Stops with a message if `data.csv` is missing. Does not set the Agg backend. | `Test Folder/plot_demo.py` |
| Scratch Plot Script | Component | Python, pandas, matplotlib | Same code as the Whole-CSV Plot Script. Kept in the scratch folder. | `Test Folder/main.py` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner (person, see [Level 2](02-container.md)) | each script | Runs the script from its own folder | Python 3 in a terminal |
| Each script that reads data | Sample Data Files | Reads `data.csv` by a relative path | pandas `read_csv` |
| Whole-CSV Plot Script, Scatter and Line Plot Script | Plot Image Files | Writes PNG files to the working folder | matplotlib `savefig` |

The scripts share no code. None imports another script, so each one can be read alone (see [ADR-0003](../04-adr/0003-one-folder-per-topic-with-standalone-scripts.md)).

**Evidence:** the ten script files listed in the Source path column, `ARCHITECTURE.md` (directory map), `Clean Data/data.csv`, `Correlations/data.csv`, `Test Folder/plot.png`, `Test Folder/plot_duration_vs_calories.png`.
