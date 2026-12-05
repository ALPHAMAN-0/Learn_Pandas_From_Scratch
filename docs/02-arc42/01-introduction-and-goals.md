# 1. Introduction and goals

This section says what the repository is for, which features it has, and which quality goals matter most.

## Purpose

Pandas Lessons teaches beginners to load, clean, summarise and plot tabular data with pandas in Python. The repository holds:

- a README with a learning path and setup steps, plus short topic notes at the root,
- ten small runnable Python scripts, grouped in topic folders,
- six sample `data.csv` files, one in each topic folder that needs one,
- `PANDAS_LEETCODE_PRACTICE.md`, with 15 LeetCode-style practice problems (numbers 2877 to 2891), each with a solution and an explanation.

The README also describes `notes/`, `examples/`, `exercises/` and `mini-projects/` folders. These folders are not in the repository. See [section 11](11-risks-and-technical-debt.md), R-01.

## Requirements overview

The full list, with IDs, sources and status, is in the [RTM](../05-rtm/README.md). The key features are:

- Load a CSV file into a DataFrame and print it ([FR-03](../05-rtm/README.md#functional-requirements)).
- Clean data: missing values, duplicate rows, wrong date formats and out-of-range values ([FR-04](../05-rtm/README.md#functional-requirements) to FR-07).
- Measure correlation between numeric columns, with plain-language labels ([FR-08](../05-rtm/README.md#functional-requirements)).
- Plot data and save the plot as a PNG file ([FR-09](../05-rtm/README.md#functional-requirements), FR-10).
- Practice pandas functions with 15 LeetCode-style problems ([FR-11](../05-rtm/README.md#functional-requirements)).

## Quality goals

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability for learners: plain comments, simple words and output that a beginner can read | The README names beginners as the audience. Scripts use short comments and print every step ([NFR-01](../05-rtm/README.md#non-functional-requirements)). |
| 2 | Self-contained lessons: each topic folder has its own sample data, so no download is needed | Each lesson runs after a clone and a pandas install ([NFR-02](../05-rtm/README.md#non-functional-requirements), [ADR-0004](../04-adr/0004-ship-sample-data-per-topic-folder.md)). |
| 3 | Topic coverage: lessons cover loading, cleaning, correlation, plotting and practice | Stated by the README learning path and met by the topic folders ([FR-03](../05-rtm/README.md#functional-requirements) to FR-11). |
| 4 | Docs that match the repository: the README and the folder layout agree | Not met today. The README describes folders that do not exist (see [section 11](11-risks-and-technical-debt.md), R-01). |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner (beginners, students and developers, named in the README as the audience) | Clear lessons that run on their own computer. |
| Maintainer | Easy to add a topic folder and keep the docs in step with it. |
| Reviewer of a change | Small, readable scripts with predictable output. |

**Evidence:** `README.md` (Who is this for, Learning Path), `PANDAS_LEETCODE_PRACTICE.md`, `ARCHITECTURE.md` (section 7), the topic folders listed in [section 5](05-building-block-view.md).
