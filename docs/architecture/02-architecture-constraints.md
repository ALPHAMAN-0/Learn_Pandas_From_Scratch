# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Python 3 is required. Setup uses `python3`. | README.md (Setup) |
| The pandas library is required by every script. | README.md (Setup), Python files in the repo |
| The matplotlib library is used by the plot scripts. The README lists it as optional. | `Plotting/plot.py`, `Test Folder/main.py`, `Test Folder/plot_demo.py` |
| Scripts open data.csv by a relative path, so they expect to run from their own folder. | Python files in the repo |
| Scripts run on a local machine. There is no server, database or network call in the code. | Python files in the repo |

## Organisational constraints

Not applicable: no team, budget or release process is written in the repository.

## Conventions

- Topic folders use Title Case names with spaces, for example `Clean Data/` and `Test Folder/`. The README suggests lowercase names instead. The repo does not follow that suggestion. (Recorded in `ARCHITECTURE.md` and in [ADR-0003](../adr/0003-one-folder-per-topic-with-standalone-scripts.md).)
- Each topic folder has its own data.csv. See [ADR-0004](../adr/0004-ship-sample-data-per-topic-folder.md).
- Notes and practice problems are Markdown files.
- The README names a folder called .venv as the virtual environment. The `.gitignore` file only lists node_modules, so .venv is not ignored (inferred from the file content).

## Licence

Not applicable as a constraint: no licence file was found at the repository root.
