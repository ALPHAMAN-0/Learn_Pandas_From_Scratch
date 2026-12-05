# 7. Deployment view

This section describes how the lessons reach a learner and how they run. The repository is not deployed: learners clone it and run the scripts on their own computer.

- Infrastructure: none. There is no Dockerfile, compose file, hosting configuration or CI workflow in the repository. Diagram: [C4 Deployment](../03-c4-model/05-deployment.md).
- Environments: only the learner's local computer. No preview or production environment is visible.
- Build step: none. Scripts run directly with the Python interpreter.

## Setup steps (from README.md)

The README gives these steps. They are shown here for reference and were not run while writing this page.

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install pandas
pip install matplotlib
```

The README also lists `pip install jupyter matplotlib seaborn` as optional. No script imports Jupyter or seaborn. The plot scripts need matplotlib, so the list above installs it. On Windows, the README uses PowerShell to activate the environment.

To run a lesson, change into its folder first, then run the script:

```bash
cd "Clean Data"
python3 EmptyCells.py
```

## Configuration

Not applicable: the code reads no environment variables and no configuration file exists. [Section 8](08-crosscutting-concepts.md) lists the only setting in code, the pandas display limit in the DataFrame display script.

## Build artefacts

The plot scripts create PNG files in the folder they run from. Two PNG files are already in the repository under `Test Folder/`.

**Evidence:** `README.md` (Setup), `git ls-files` (no Dockerfile, no GitHub workflows folder), `Test Folder/plot.png`, `Test Folder/plot_duration_vs_calories.png`.
