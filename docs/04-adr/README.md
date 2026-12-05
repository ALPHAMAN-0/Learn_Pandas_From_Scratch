# Architecture Decision Records

This folder records the significant technical decisions of Learn_Pandas_From_Scratch in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-09-06 |
| [0002](0002-use-python-and-pandas.md) | Use Python 3 and pandas for the lessons | accepted | 2026-05-24 |
| [0003](0003-one-folder-per-topic-with-standalone-scripts.md) | One folder per topic with standalone scripts | accepted | 2026-05-25 |
| [0004](0004-ship-sample-data-per-topic-folder.md) | Ship sample data in each topic folder | accepted | 2026-05-25 |
| [0005](0005-save-plots-as-png-with-agg-backend.md) | Save plots as PNG files with the Agg backend | accepted | 2026-05-25 |

The dates are the first git evidence of each decision. ADRs 0002 to 0005 were backfilled from the code, and their reasons are marked (inferred) where the repository does not state them.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` in that same commit (or pull request) once the change lands on `main`, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
