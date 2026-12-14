# 04 · Automated feasibility studies: zoning capacity analysis, development pro forma and reconstruction proposals

## Context

Two residential complexes were damaged by an earthquake. This is my own project: a first-stage reconstruction proposal for each site, for the families and a project team to review. Each site needed a financial model with scenarios, a capacity study against the zoning sheet, a proposal document, a sketch massing model in Revit with renders, and a presentation.

The risk in this work is a number nobody can trace. So I built the proposal as a small factory. Every figure in every output opens back to its source, and no figure is typed by hand.

## Workflow

```mermaid
flowchart TD
  S1["City GIS portal: 38 layers x 4 lots"] --> V["Knowledge vault with cited sources"]
  S2["Zoning sheet, laws, damage layer"] --> V
  S3["Reference spreadsheet, listing prices"] --> V
  V --> T["Parameter tables with source and firmness"]
  T --> G["Evidence gate: quote must exist in the source"]
  G --> C["Capacity calculator: lot + zoning + program"]
  G --> M["Financial engine with trace"]
  C --> M
  M --> X["Excel per site and figures YAML"]
  X --> D["Proposal in Word and deck in HTML"]
  C --> R["Revit add-ins build the massing"]
  R --> F["FBX to Blender renders"]
  R --> L["Revit read back, compared with the profile"]
```

## Key decisions and why

- **One evidence gate for all data.** Manual entries, portal downloads and AI-extracted rows go through the same writer. An `observed` parameter is rejected if its quote is missing from its source text. A site cannot inherit a local value from the other site.
- **Firmness on every parameter.** `observed`, `reported`, `derived`, `decided`, `assumed`, `unknown`. Unknowns stay unknown and are listed at the end of the document, each with its open question.
- **A pure engine with a trace.** `evaluar(site, scenario)` returns each metric with its formula, inputs and their sources. Excel export is a separate adapter.
- **The capacity calculator names the binding rule:** occupancy, height, basic index, additional index, or the program itself. The index check, from my code:

```python
    if vivienda + programa.area_extra_m2 > tope:
        excedidas.append('indice_adicional' if norma.aua > 0 else 'indice_basico')
        factor = max(tope - programa.area_extra_m2, 0) / vivienda
        aptos = {t.nombre: math.floor(t.aptos * factor) for t in programa.tipologias}
```

- **Massing from the profile.** A script turns the profile into orders for the Revit add-ins from workflow 01. Public space pieces carry a role comment that travels through FBX, so Blender knows which material to apply.
- **Revit is checked against the spreadsheet.** The reader add-in reports towers, levels and areas, and a test compares them with the profile.

## Numbers (verified)

- Golden test: the engine reproduces the reference project's spreadsheet totals to the peso, all five.
- GIS: 152 read-only queries. The road-axis field reproduced the setbacks in the reference project's report.
- Revit read back: housing area within 0.4 m² of the profile on about 28,900 m²; lot areas equal to the cadastre.
- Landscaping add-in: 870 and 921 new elements on the two sites, 0 existing elements changed or lost.
- Blender: Cycles at 64 samples, A4 sheets at 300 ppi.
- Tests: 251 test functions in 30 files. Last recorded run: 295 passed, 2 skipped (live API calls).
- About 8,300 lines of Python, 82 commits.

## What broke and what I changed

- **The budget left out parking.** Adding the city's rule of one space per apartment, costed in a basement, flipped one site's insured scenario from a small profit to a loss. A mutation test hard-codes a wrong parking count, and the output tests go red.
- **A slide header became false** after that. Document and deck sentences now come from one function that picks them by condition.
- **The suite slowed from 10 s to 180 s** because the gate re-read large OCR texts. A cache keyed by path and modification time brought it to about 6 s.
- **Neighbour buildings rendered black** from coplanar roofs and self-intersecting cadastre footprints. Height sort and re-orientation fixed it, checked by eye only.
- **FBX arrived in feet.** Floor stripes are now measured in world metres.
- **One site was drawn with 13 floors** when its apartments needed 14. A Revit read-back test now fails on 13.
- **Plans were attributed to a person not on the project.** A test now fails if the deck names anyone.

## Tools

Python 3.12, openpyxl, python-docx, shapely, pyproj, pytest, Revit 2027, Blender 4.5, Playwright legibility gate (WCAG AA), Obsidian, Claude Code.

## Status and dates

Working prototype, built on 2026-12-03 and 2026-12-04. Stage one is complete except the community documents. The outputs are a proposal for review: prices are asking prices without an appraisal, and the legal route is a draft without legal advice.
