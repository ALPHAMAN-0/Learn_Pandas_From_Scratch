# C4 Deployment: how the lessons run on a learner computer

The repository is not deployed. Learners clone it, create a virtual environment and run the scripts on their own computer. This diagram shows that setup. It is a supplementary view, and it does not show a server.

```mermaid
flowchart TB
    subgraph learnerpc ["Learner computer [Deployment node: laptop or desktop with a terminal]"]
        venv["<b>Python 3 virtual environment</b><br/>[Deployment node: .venv folder]<br/>Holds the pandas and matplotlib packages"]
        scripts["<b>Lesson Scripts</b><br/>[Container: Python 3 scripts]<br/>Run one at a time from their topic folder"]
        files[("<b>Sample Data Files and Plot Image Files</b><br/>[Container: CSV and PNG files]<br/>Next to the scripts in the cloned repository")]
    end
    pypi["<b>Python Package Index</b><br/>[External System]<br/>Hosts the pandas and matplotlib packages"]

    pypi -->|"Downloads packages during setup using<br/>[pip over HTTPS]"| venv
    venv -->|"Provides the imports for<br/>[Python 3]"| scripts
    scripts -->|"Reads data.csv and writes PNG files in the same folder using<br/>[pandas, matplotlib]"| files

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class scripts,files c4container
    class pypi c4external
    style learnerpc fill:none,stroke:#444444
    style venv fill:none,stroke:#444444,stroke-dasharray:3 3
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner computer | Deployment node | Any desktop or laptop with a terminal and Python 3 | Runs the whole lesson set. The README does not name an operating system; it gives macOS, Linux and Windows (PowerShell) activation commands. |
| Python 3 virtual environment | Deployment node | `.venv` folder created by `python3 -m venv .venv` | Holds the packages the scripts import. |
| Lesson Scripts | Container | Python 3 scripts | The same scripts as [Level 2](02-container.md). |
| Sample Data Files and Plot Image Files | Container | CSV and PNG files | Files in the cloned repository and files the plot scripts create in the folder they run from. |
| Python Package Index | External system | pip | Source of the pandas and matplotlib packages during setup. |

## Setup steps

Setup follows the README: check Python, create the virtual environment, activate it, upgrade pip, then run `pip install pandas`. The README lists `pip install jupyter matplotlib seaborn` as optional. The plot scripts need matplotlib, so the diagram shows it as installed with the packages above.

Production hosting: none. The repository has no Dockerfile, no compose file, no hosting configuration and no CI workflow (`.github/` is absent). No environment variable is read by the code, so there is no configuration to deploy.

**Evidence:** `README.md` (Setup), `ARCHITECTURE.md` (section 5, Prod line), `git ls-files` (no Dockerfile, no CI folder).
