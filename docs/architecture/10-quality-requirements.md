# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> U["Usability for learners"]
    Q --> M["Maintainability"]
    Q --> C["Correctness of lesson content"]
    U --> U1["Runs after a short setup"]
    U --> U2["Plain comments and output"]
    M --> M1["Docs match the folder layout"]
    M --> M2["Dependencies are declared"]
    C --> C1["Lesson output is checked by tests"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Status |
|----|---------|----------|---------|--------|
| QS-01 | Usability | A learner installs pandas in a new virtual environment, changes into `Clean Data/`, and runs EmptyCells.py. The script prints tables without any edit. | Setup and run succeed with the README steps. | Unverified: not run in this review. |
| QS-02 | Usability | A learner runs a plot script in a terminal with no display. | The script saves a PNG and exits. | Partly met: `Plotting/plot.py` does this. `Test Folder/plot_demo.py` does not set the Agg backend. |
| QS-03 | Maintainability | A maintainer adds a topic folder. | The README and ARCHITECTURE notes describe where the new folder goes. | Not met: the README describes folders that do not exist. |
| QS-04 | Maintainability | A learner installs the dependencies from the repository. | A dependency file lists pandas and matplotlib with versions. | Not met: no dependency file exists. |
| QS-05 | Correctness | A maintainer changes a script. | An automated test fails if the printed results change. | Not met: no automated test exists. |
