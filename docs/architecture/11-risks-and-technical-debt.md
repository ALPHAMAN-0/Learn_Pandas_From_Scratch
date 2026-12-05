# 11. Risks and technical debt

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | README describes folders that do not exist. | README.md lists notes/, examples/, exercises/ and mini-projects/. None of them is in the repo. | Update the README to the real layout, or add the folders with their content. |
| R-02 | No dependency file and no pinned versions. | Setup installs pandas only. The plot scripts also need matplotlib. `Clean Data/WrongFormat.py` uses a `format` option of `to_datetime` that needs a recent pandas (inferred). | Add a dependency file that lists pandas and matplotlib with versions. |
| R-03 | Relative paths make the scripts depend on the current folder. | Scripts open data.csv without a folder path. Running from the repo root fails for most scripts. | Build paths from the script location, for example with the standard `pathlib` module. |
| R-04 | No automated tests. | No test file, test runner or CI workflow in the repo. `Test Folder/` is a scratch folder, not a test suite. | Add tests that check the printed results of each script. |
| R-05 | Practice solutions are not checked. | The 15 solutions in `PANDAS_LEETCODE_PRACTICE.md` have never been run by a test. | Run each solution against its sample input in a test. |
| R-06 | Duplicate script. | `Plotting/plot.py` and `Test Folder/main.py` are identical. | Keep one copy and link to it from the other folder. |
| R-07 | Duplicate sample data. | Several data.csv files in the topic folders have the same content or nearly the same content. | Keep this on purpose if each lesson must stand alone (see ADR-0004), or move the shared copy to one folder. |
| R-08 | Plot behaviour depends on the environment. | `Test Folder/plot_demo.py` does not set the Agg backend. `plt.show()` can open a window or block. | Set the Agg backend in every plot script, or remove `plt.show()`. |
| R-09 | Git ignores only node_modules. | `.gitignore` lists only node_modules. The README setup creates .venv, and the scripts write PNG files. | Add .venv and generated PNG files to `.gitignore`. |
| R-10 | Naming typo in a script file. | `Clean Data/RevovingDuplicates.py` should probably be named RemovingDuplicates.py. | Rename the file and update any link to it. Links must be updated in the same change. |
| R-11 | Missing licence file. | No licence file was found at the repository root. | Add a licence file chosen by the maintainers. |
| R-12 | Unused sample file. | `Test Folder/data.json` is not read by any script. | Remove it, or add a script that uses it. |
