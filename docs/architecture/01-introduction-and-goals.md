# 1. Introduction and goals

## Purpose

The repository teaches beginners how to load, clean, summarise and plot tabular data with pandas in Python. It holds:

- short Markdown notes and a README with a learning path,
- small runnable Python scripts, grouped by topic,
- sample CSV files used by those scripts,
- 15 LeetCode-style practice problems with solutions and explanations (problem numbers 2877 to 2891).

The README also describes notes/, examples/, exercises/ and mini-projects/ folders. These folders are not in the repository. See [section 11](11-risks-and-technical-debt.md).

## Key features

- Load a CSV file into a DataFrame and print it.
- Clean data: missing values, duplicate rows, wrong date formats and out-of-range values.
- Measure correlation between numeric columns, with plain-language labels.
- Plot data and save the plot as a PNG file.
- Practice pandas functions with 15 LeetCode-style problems.

## Quality goals

| Priority | Goal | What it means in this repository |
|----------|------|-----------------------------------|
| 1 | Beginner clarity | Scripts and notes use simple words and short comments. |
| 2 | Self-contained lessons | Each topic folder has its own sample data, so no download is needed. |
| 3 | Topic coverage | Lessons cover loading, cleaning, correlation, plotting and practice. |
| 4 | Docs that match the repo | The README and the folder layout agree. (Not met today, see section 10.) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Beginners, students and developers (named in the README as the audience) | Clear lessons that run on their own computer. |
| Repository maintainers | Easy to add a topic folder and keep the docs in step with it. |
| Reviewers of pull requests | Small, readable scripts with predictable output. |
