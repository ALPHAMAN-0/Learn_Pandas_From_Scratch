# 7. Deployment view

## How the repository is run

The repository is not deployed. Learners clone it and run the scripts on their own computer.

- No Dockerfile, compose file, hosting configuration or CI workflow was found in the repository.
- No build step exists. Scripts run directly with the Python interpreter.
- No environment variable is read by the code.

```mermaid
flowchart TD
    Clone["Clone of the repository on the learner machine"]
    Venv["Virtual environment with pandas and matplotlib"]
    Run["python3 run from a topic folder"]
    Out["Terminal output and PNG files in that folder"]
    Clone --> Venv
    Venv --> Run
    Run --> Out
```

## Setup steps (from README.md)

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install pandas
pip install matplotlib
```

The README lists `pip install jupyter matplotlib seaborn` as optional. No script in the repository imports Jupyter or seaborn. The plot scripts need matplotlib, so the setup above installs it.

To run a lesson, change into its folder first, then run the script:

```bash
cd "Clean Data"
python3 EmptyCells.py
```

## Environment variable names

None. The code does not read environment variables.

## Build artefacts

The plot scripts create PNG files in the folder they run from. Two PNG files are already in the repository under `Test Folder/`.
