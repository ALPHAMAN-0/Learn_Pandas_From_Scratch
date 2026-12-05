# 6. Runtime view

Three scenarios show how the scripts run. Each one starts with the learner running a script from its own folder, because the scripts open data.csv by a relative path.

## Scenario 1: fill missing values (Clean Data/EmptyCells.py)

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant S as "EmptyCells.py"
    participant F as "data.csv"
    L->>S: python3 EmptyCells.py
    S->>F: read_csv data.csv
    F-->>S: DataFrame with gaps
    S->>S: print original table
    S->>S: dropna returns a new table
    S->>S: fillna with 130, then mean, median and mode of Calories
    S-->>L: print each result table
```

## Scenario 2: scatter and line plots (Test Folder/plot_demo.py)

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant S as "plot_demo.py"
    participant F as "data.csv"
    participant P as "PNG files"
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

## Scenario 3: correlation table (Correlations/correlation.py)

```mermaid
sequenceDiagram
    participant L as "Learner"
    participant S as "correlation.py"
    participant F as "data.csv"
    L->>S: python3 correlation.py
    S->>F: read_csv data.csv
    alt file missing
        S->>S: use built-in demo DataFrame
    end
    S->>S: corr with numeric_only set to True
    S->>S: label pairs Duration with Calories and Duration with Maxpulse
    S-->>L: print preview, correlation table and explanation
```

Note: the `Correlations/` script is the only one that falls back to demo data. The other scripts stop with an error if data.csv is missing.
