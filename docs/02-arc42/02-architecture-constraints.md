# 2. Architecture constraints

This section lists the technical, organisational and convention constraints that shape the repository.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3 is required. Setup uses `python3`. No minimum minor version is stated. | `README.md` (Setup) |
| The pandas library is required by every script. | `README.md` (Setup), every Python file in the repository |
| The matplotlib library is used by the plot scripts. The README lists it as optional, but the plot scripts import it. | `Plotting/plot.py`, `Test Folder/main.py`, `Test Folder/plot_demo.py` |
| No dependency file and no pinned versions. Some code needs a recent pandas: `pd.to_datetime` is called with `format="mixed"`. | No `requirements.txt`, `pyproject.toml` or lock file in the repository. `Clean Data/WrongFormat.py` (inferred from the call) |
| Scripts open `data.csv` by a relative path, so they expect to run from their own folder. | Python files in the repository |
| Scripts run on a local machine. There is no server, database or network call in the code. | Python files in the repository (no `import` of an HTTP or database library) |

## Organisational constraints

Not applicable: none stated in the repository. No team, budget or release process is written in it.

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| Topic folders use Title Case names with spaces, for example `Clean Data/` and `Test Folder/`. The README suggests lowercase names instead, and the repository does not follow that suggestion. | `ARCHITECTURE.md`, [ADR-0003](../04-adr/0003-one-folder-per-topic-with-standalone-scripts.md) |
| Each topic folder has its own `data.csv`. | [ADR-0004](../04-adr/0004-ship-sample-data-per-topic-folder.md) |
| Notes and practice problems are Markdown files. | Root `*.md` files, `PANDAS_LEETCODE_PRACTICE.md` |
| The README names a `.venv` folder as the virtual environment. `.gitignore` lists only `node_modules`, so `.venv` is not ignored (inferred from the file content). | `README.md` (Setup), `.gitignore` |
| Comments are written in plain language for beginners. | Python files, for example `Correlations/correlation.py` |
| Indentation is mixed: `Correlations/correlation.py` uses tabs, and the other scripts use spaces. | Python files |

## Licence

Not applicable as a constraint: no licence file was found at the repository root. See [section 11](11-risks-and-technical-debt.md), R-11.

**Evidence:** `README.md`, `ARCHITECTURE.md` (sections 1 and 6), `.gitignore`, the Python files listed in [section 5](05-building-block-view.md).
