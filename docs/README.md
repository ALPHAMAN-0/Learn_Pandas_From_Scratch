# Docs: Learn_Pandas_From_Scratch

These docs describe the repository as a collection of beginner pandas lessons. The lessons are small Python scripts, sample CSV files and Markdown notes. Last reviewed: 2026-12-05.

## What is in this folder

| Folder or file | Holds |
|----------------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records, with the template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: design, code and tests per requirement |

Related files outside this folder:

- [../README.md](../README.md): project overview, learning path and setup steps.
- [../ARCHITECTURE.md](../ARCHITECTURE.md): earlier architecture notes that were already in the repo. This docs set does not replace them. They are not changed.

## Docs as code

- The docs live in the repository, next to the code they describe.
- They are Markdown files. Diagrams are Mermaid, so they render on GitHub.
- A change to the code that changes behaviour, layout or setup also changes the matching doc in the same pull request.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). Never rewrite an accepted ADR. Supersede it with a new one and mark the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- Paths in backticks must be real repo-relative paths.
