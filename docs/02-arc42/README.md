# arc42 architecture

Pandas Lessons is a set of beginner pandas lessons. Each lesson is a small Python script in its own topic folder, with a sample `data.csv` next to it. There is no server, no database and no build step. Learners run the scripts with `python3` in a local virtual environment. Practice problems and notes are Markdown files at the repository root.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Teach beginners to load, clean, summarise and plot data with pandas, and the top quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python 3 and pandas, matplotlib for plots, relative paths, no server and no pinned versions. |
| 3 | [Context and scope](03-context-and-scope.md) | The learner and maintainer, local CSV and PNG files, the terminal, and the pandas and matplotlib packages. |
| 4 | [Solution strategy](04-solution-strategy.md) | Standalone scripts per topic, one data file per topic, PNG output, and plain Python with pandas. |
| 5 | [Building block view](05-building-block-view.md) | Ten scripts in five topic folders, the sample data, the notes and the practice file. |
| 6 | [Runtime view](06-runtime-view.md) | Three runs: filling missing values, plotting, and the correlation table. |
| 7 | [Deployment view](07-deployment-view.md) | No deployment: the learner clones the repository and runs the scripts locally. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Plain `print()` output, error handling per script, no configuration file, no tests. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Five ADRs: the MADR format, Python with pandas, topic folders, sample data per folder, PNG plots. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality scenarios for usability, maintainability and correctness. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | No tests, no dependency file, relative paths, no licence, and a README that describes missing folders. |
| 12 | [Glossary](12-glossary.md) | pandas, matplotlib and docs terms used in the repository. |

## Quick tour

For a ten-minute overview, read [section 1](01-introduction-and-goals.md), [section 3](03-context-and-scope.md), [section 4](04-solution-strategy.md) and [section 5](05-building-block-view.md). The C4 diagrams are in [the C4 folder](../03-c4-model/README.md). Decisions are in the [ADR folder](../04-adr/README.md). Requirements are in the [RTM](../05-rtm/README.md).
