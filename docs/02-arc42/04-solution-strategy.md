# 4. Solution strategy

This section explains the main technology choices and how they meet the quality goals in [section 1](01-introduction-and-goals.md). The strategy is to keep each lesson small, runnable on its own and written in plain Python with pandas.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Teach pandas to beginners with no server | Python 3 scripts that run locally, with pandas (and matplotlib for plots) | [ADR-0002](../04-adr/0002-use-python-and-pandas.md) |
| Keep each lesson readable alone | One topic folder per lesson, with standalone scripts that do not import each other. The practice problems stay in one Markdown file. | [ADR-0003](../04-adr/0003-one-folder-per-topic-with-standalone-scripts.md) |
| Lessons run without a download (quality goal 2) | A `data.csv` in each topic folder, read by relative path | [ADR-0004](../04-adr/0004-ship-sample-data-per-topic-folder.md) |
| Plots work in a plain terminal | PNG files written by matplotlib, with the Agg backend in the scripts that set it | [ADR-0005](../04-adr/0005-save-plots-as-png-with-agg-backend.md) |
| Keep the reasons for the design next to the code | Numbered ADRs in MADR 4.0 format in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Docs that match the repository (quality goal 4) | Docs in Markdown with Mermaid diagrams, kept in the same commit (or pull request) as the code change | [Docs as Code guide](../01-docs-as-code/README.md) |

**Top-level decomposition:** a set of independent lessons, not a layered application. There is no shared module, package or service.

**Deployment approach:** no deployment. Learners clone the repository and run the scripts on their own computer ([section 7](07-deployment-view.md)).

**Evidence:** `ARCHITECTURE.md` (sections 2 and 6), the decision records in [section 9](09-architecture-decisions.md).
