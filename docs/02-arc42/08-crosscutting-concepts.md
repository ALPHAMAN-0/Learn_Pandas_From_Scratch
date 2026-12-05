# 8. Crosscutting concepts

This section describes the concepts that appear in several scripts: data access, error handling, output, style and testing.

## Authentication and authorisation

Not applicable: the scripts run locally and have no users, accounts or network access.

## Persistence

- Input: CSV files in each topic folder. The scripts only read them (`pd.read_csv`).
- Output: PNG files, written to the folder the script is run from. No database is used.
- `Test Folder/data.json` is not read by any script.

## Error handling

| Script | What happens on error |
|--------|-----------------------|
| Whole-CSV plot script (`Plotting/plot.py`) and scratch plot script (`Test Folder/main.py`) | No handling. A missing `data.csv` stops the script with an error. |
| Scatter and line plot script (`Test Folder/plot_demo.py`) | A missing `data.csv` stops the script with a readable message. Date values that cannot be read become missing (NaT). |
| Correlation script (`Correlations/correlation.py`) | A missing `data.csv` switches to a built-in demo table. |
| Date format script (`Clean Data/WrongFormat.py`) | Bad dates become missing (NaT), then the rows are dropped. |
| Missing values script (`Clean Data/EmptyCells.py`) | No handling. Missing values are handled on purpose as lesson content. |

## Validation

- There is no input validation beyond the coercion above.
- `Clean Data/WrongData.py` checks Duration values against a rule (above 120) as a lesson example.

## Logging and output

- Scripts use `print()` only. There is no logging library.
- Several scripts print a copy of the table before and after each step, so the learner can compare.

## Configuration

- `Introduction/Red CSV and DataFrame/main.py` changes the pandas display limit (`max_rows`) as a demo.
- No configuration file exists, and the code reads no environment variables.

## Code style

- Comments are written in plain language for beginners.
- Indentation is mixed: `Correlations/correlation.py` uses tabs, and the other scripts use spaces.
- Two files are identical copies: `Plotting/plot.py` and `Test Folder/main.py`.
- The plot scripts that run without a display set `matplotlib.use('Agg')` before importing `pyplot` ([ADR-0005](../04-adr/0005-save-plots-as-png-with-agg-backend.md)).

## Internationalisation

Not applicable: all text is in English.

## Testing

No automated test exists. Output is checked by reading it. The `Test Folder/` folder is a scratch folder, not a test suite. See [section 10](10-quality-requirements.md) and [the traceability matrix](../05-rtm/README.md).

**Evidence:** `Clean Data/EmptyCells.py`, `Clean Data/WrongFormat.py`, `Clean Data/WrongData.py`, `Correlations/correlation.py`, `Plotting/plot.py`, `Test Folder/main.py`, `Test Folder/plot_demo.py`, `Introduction/Red CSV and DataFrame/main.py`.
