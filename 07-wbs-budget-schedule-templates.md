# 07 · Project controls templates: WBS, cost estimate, schedule and S-curve (4D/5D)

## Context

The homeowners' committee rebuilding the 232-family complex needed a work breakdown structure (WBS) before it could talk seriously about budget and schedule. In a team meeting on 2026-11-10, a member with construction management experience walked us through the formats he had used on earlier projects: a WBS with versions and a work-package dictionary, and a building workbook with WBS, budget, schedule and S-curve.

I turned those formats into a generator, so the team gets a clean, formula-driven workbook sized to this project. Later I built a small WBS core in my own project-management tool, with the rules a WBS must keep, and tested the templates against real project sources.

## Workflow

```mermaid
flowchart TD
  M["Meeting: formats shown on screen, minute and transcript"] --> S["Generator script with openpyxl"]
  S --> W1["01 WBS and 02 WBS diagram"]
  S --> W2["03 Versions"]
  S --> W3["04 Budget and schedule"]
  W3 --> W4["05 S-curve: planned value"]
  W3 --> W5["06 Tracking: planned vs executed"]
  S --> W6["07 Data dictionary and 08 Work package sheet"]
  W1 --> F["Template filled only from the project's sources"]
  F --> A["Audit: field has a source, partial, or not in the sources"]
  A --> C["WBS core: levels, computed codes, undo log, cycle guard"]
```

## Key decisions and why

- **Generate the workbook.** A script builds the sheets, formulas, validations and charts every time. The size is a parameter: 60 months and 150 activities by default, 60 WBS rows, 60 dictionary packages.
- **Linked sheets with drop-downs.** Budget lines and dictionary entries pick their WBS code from a list fed by the WBS sheet. Dependencies use a closed list (finish-to-start, start-to-start, finish-to-finish, start-to-finish). Progress shows as quarter icons.
- **Dates as text without `TEXT()`.** Excel's `TEXT()` format codes change with the language of the installation. The generator builds dates from `DAY`, `MONTH` and `YEAR`, so the same file reads correctly on a Spanish or English Excel.
- **A worked example inside.** One sheet rebuilds the S-curve of a real building the member had managed, so the team sees what a filled curve looks like.
- **Every field needs a source.** When I tested the templates, each field could only be filled from the committee's knowledge base. Anything missing was written as "not in the sources" instead of estimated.
- **The WBS rules live in code.** In the project tool, a WBS state is valid at construction: ranked levels, codes computed from position, atomic changes that return the full list of errors, an undoable change log, and a guard against cycles.

## Numbers (verified)

| Check | Result |
|---|---|
| Generator | 685 lines of Python, 10 sheets including a readme and the worked example |
| Templates tested on a real project (2026-12-03) | 8 templates, 312 fields: 244 with a source, 10 partial, 58 not in the sources |
| Citations spot-checked | the cited minutes exist, and one verbatim quote matched |
| WBS core, mutation testing | 114 of 114 mutants killed |
| WBS core, malformed inputs | 2,521 inputs; the earlier code failed or hung on 137, the new code on 0 |
| Concurrent writes tested | 240 states, from the AI session and the desktop window at once |
| Review rounds before merge | 8 |

## What broke and what I changed

- **A WBS node could be its own parent**, and downgrading a database migration on populated data broke it silently. I added CHECK constraints and made schema changes transactional, so a failing migration rolls back whole.
- **Some changes could not be undone.** A "before" image with the wrong type made undo impossible, and undo did not check that the current node matched the "after" image when the log came from the database. The work stopped after four rounds. A design reviewer proposed moving validity into the constructors of the state and the log entry. With that change the core passed, and the last rounds only closed test gaps that mutation testing exposed.
- **The schedule part was deferred.** The template test covered the WBS only, at my request. Schedule fields stay for a later round.

## Tools

Python, openpyxl (formulas, data validation, conditional formatting, line charts), SQLite, SQLAlchemy, Alembic, pytest, mutation testing, Claude Code.

## Status and dates

The workbook is a draft template, generated on 2026-11-10 for the committee. The WBS core was merged into my local project tool on 2026-12-04. Neither has run a real construction schedule yet.
