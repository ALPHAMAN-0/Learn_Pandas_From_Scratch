# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: the scripts run locally and have no users, accounts or network access.

## Persistence

- Input: CSV files in each topic folder. The scripts only read them.
- Output: PNG files, written to the folder the script is run from. No database is used.
- The `Test Folder/data.json` file is not read by any script.

## Error handling

| Script | What happens on error |
|--------|-----------------------|
| `Plotting/plot.py`, `Test Folder/main.py` | No handling. A missing data.csv stops the script with an error. |
| `Test Folder/plot_demo.py` | Missing data.csv stops the script with a readable message. Date values that cannot be read become missing (NaT). |
| `Correlations/correlation.py` | Missing data.csv switches to a built-in demo table. |
| `Clean Data/WrongFormat.py` | Bad dates become missing (NaT), then the rows are dropped. |
| `Clean Data/EmptyCells.py` | No handling. Missing values are handled on purpose as lesson content. |

## Validation

- There is no input validation beyond the coercion above.
- `Clean Data/WrongData.py` checks Duration values against a rule (above 120) as a lesson example.

## Logging and output

- Scripts use `print()` only. There is no logging library.
- Several scripts print a copy of the table before and after each step, so the learner can compare.

## Configuration

- `Introduction/Red CSV and DataFrame/main.py` changes the pandas display limit (`max_rows`) as a demo.
- No configuration file exists.

## Code style

- Comments are written in plain language for beginners.
- Indentation is mixed: `Correlations/correlation.py` uses tabs, and the other scripts use spaces.
- Two files are identical copies: `Plotting/plot.py` and `Test Folder/main.py`.

## Internationalisation

Not applicable: all text is in English.

## Testing

No automated test exists. Output is checked by reading it. See [section 10](10-quality-requirements.md) and [the traceability matrix](../requirements/traceability-matrix.md).
