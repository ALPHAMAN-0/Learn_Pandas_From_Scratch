# 10. Quality requirements

This section turns the quality goals of [section 1](01-introduction-and-goals.md) into scenarios that can be checked. The NFR IDs link to the [RTM](../05-rtm/README.md#non-functional-requirements).

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> U["Usability for learners"]
    Q --> M["Maintainability"]
    Q --> C["Correctness of lesson content"]
    U --> NFR01["NFR-01 Plain comments and output"]
    U --> QS01["QS-01 Runs after a short setup"]
    U --> QS02["QS-02 Plots save without a display"]
    M --> QS03["QS-03 Docs match the folder layout"]
    M --> QS04["QS-04 Dependencies are declared"]
    C --> QS05["QS-05 Output is checked by tests"]
```

## Quality scenarios

Each scenario is written as source, stimulus and response. Where the repository states no measure, the measure is `Target not defined`.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Usability | A learner creates a virtual environment, installs pandas, changes into `Clean Data/` and runs `EmptyCells.py`. The script prints tables without any edit. | The README setup and the verify command finish, and the script prints its tables. Not run in this review. | [FR-14](../05-rtm/README.md#functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Usability | A learner runs a plot script in a terminal with no display. | The script saves a PNG and exits. Met by `Plotting/plot.py`; not set in `Test Folder/plot_demo.py`. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Maintainability | A maintainer adds a topic folder. | The README and the architecture notes describe where the new folder goes. Not met: the README describes folders that do not exist. | None in the RTM (see R-01) |
| QS-04 | Maintainability | A learner installs the dependencies from the repository. | A dependency file lists pandas and matplotlib with versions. Not met: no dependency file exists. | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Correctness | A maintainer changes a script. | Target not defined. An automated test would fail if the printed results change. Not met: no automated test exists. | None in the RTM (see R-04) |

**Evidence:** `README.md` (Setup), `Plotting/plot.py`, `Test Folder/plot_demo.py`, `ARCHITECTURE.md` (section 6, conventions), `docs/05-rtm/README.md`.
