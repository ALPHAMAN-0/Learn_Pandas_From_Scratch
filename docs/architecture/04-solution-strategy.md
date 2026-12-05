# 4. Solution strategy

The repository is a set of independent lessons. The strategy is to keep each lesson small, runnable on its own and written in plain Python with pandas.

| Area | Choice | Why (inferred unless stated) | Decision record |
|------|--------|------------------------------|-----------------|
| Language and library | Python 3 with pandas | The repo teaches pandas. The README asks for Python 3 and pandas only. | [ADR-0002](../adr/0002-use-python-and-pandas.md) |
| Structure | One topic folder per lesson, with standalone scripts | Each lesson can be read and run alone. | [ADR-0003](../adr/0003-one-folder-per-topic-with-standalone-scripts.md) |
| Practice problems | One Markdown file with all 15 problems | Keeps the problem list in one place. | [ADR-0003](../adr/0003-one-folder-per-topic-with-standalone-scripts.md) |
| Sample data | A data.csv in each topic folder, read by relative path | Lessons run without a download. | [ADR-0004](../adr/0004-ship-sample-data-per-topic-folder.md) |
| Plot output | PNG files written by matplotlib, with the Agg backend in some scripts | Plots can be saved without a display. | [ADR-0005](../adr/0005-save-plots-as-png-with-agg-backend.md) |
| Record of decisions | Numbered ADRs in the Nygard format | Keeps the reasons next to the code. | [ADR-0001](../adr/0001-record-architecture-decisions.md) |

Quality goals that shape these choices are in [section 1](01-introduction-and-goals.md) and [section 10](10-quality-requirements.md).
