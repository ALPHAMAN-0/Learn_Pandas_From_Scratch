---
status: accepted
date: 2026-09-06
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this repository were not written down. `ARCHITECTURE.md` lists the folder layout but not the reasons for it, so the reasons behind the current design are hard to recover. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Decisions must stay in the repository, next to the code they describe.
* A reader must be able to see the options and trade-offs, not only the result.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed in the same commit (or pull request) as the code change, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture includes a new ADR in the same commit (or pull request), and the [ADR index](README.md) lists every record.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `ARCHITECTURE.md` (first added on 2026-09-06). This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which is no longer in this folder. The original reasoning was not recorded; points marked (inferred) are reconstructed.

MADR: https://adr.github.io/madr/
