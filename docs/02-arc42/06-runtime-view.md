# 6. Runtime view

This section shows three scenarios from start to finish. Each one starts with the learner running a script from its own folder, because the scripts open `data.csv` by a relative path. The participant names match [C4 Level 3](../03-c4-model/03-component.md).

## Scenario 1: fill missing values (Missing Values Script)

The learner runs the missing-values lesson, and the script prints each way of filling the Calories gaps.

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant S as "Missing Values Script"
    participant F as "Sample Data Files"
    L->>S: python3 EmptyCells.py
    S->>F: read_csv data.csv
    F-->>S: DataFrame with gaps
    S->>S: print original table
    S->>S: dropna returns a new table
    S->>S: fillna with 130, then mean, median and mode of Calories
    S-->>L: print each result table
```

Notable points:

- `dropna()` and each `fillna()` work on a copy (`df.copy()`), so the original table is printed unchanged (`Clean Data/EmptyCells.py`).
- No error handling. A missing `data.csv` stops the script with an error. Missing values are part of the lesson (`Clean Data/EmptyCells.py`).

## Scenario 2: scatter and line plots (Scatter and Line Plot Script)

The learner runs the plot demo, and the script saves up to two PNG files in the folder it runs from.

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant S as "Scatter and Line Plot Script"
    participant F as "Sample Data Files"
    participant P as "Plot Image Files"
    L->>S: python3 plot_demo.py
    S->>F: read_csv data.csv
    alt file missing
        S-->>L: exit with a message
    else file found
        S->>S: convert Date with errors set to coerce
        S->>P: save plot_duration_vs_calories.png
        S->>P: save plot_duration_over_time.png when Date has values
        S-->>L: print Saved messages and Done
    end
```

Notable points:

- A missing `data.csv` ends the script with the message "data.csv not found in the same folder" (`Test Folder/plot_demo.py`).
- Date values that cannot be read become missing (NaT), and the line plot is drawn only when some dates remain (`Test Folder/plot_demo.py`).
- The script does not set the Agg backend, so `plt.show()` can open a window. The `plt.show()` call is inside a `try` block (`Test Folder/plot_demo.py`, see [ADR-0005](../04-adr/0005-save-plots-as-png-with-agg-backend.md)).

## Scenario 3: correlation table (Correlation Script)

The learner runs the correlation lesson and reads the table and the labels.

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant S as "Correlation Script"
    participant F as "Sample Data Files"
    L->>S: python3 correlation.py
    S->>F: read_csv data.csv
    alt file missing
        S->>S: use built-in demo DataFrame
    end
    S->>S: corr with numeric_only set to True
    S->>S: label pairs Duration with Calories and Duration with Maxpulse
    S-->>L: print preview, correlation table and explanation
```

Notable points:

- This is the only script that falls back to demo data when `data.csv` is missing (`Correlations/correlation.py`).
- Labels: a value of 1 in absolute size is "perfect", 0.6 or more is "good", 0.3 or more is "okay", and anything less is "weak" (`Correlations/correlation.py`).
- Text columns such as Date are ignored, because `corr(numeric_only=True)` keeps only numeric columns.

**Evidence:** `Clean Data/EmptyCells.py`, `Test Folder/plot_demo.py`, `Correlations/correlation.py`.
