# BIM automation workflows

These are BIM and construction automation workflows I designed and built in 2026. They cover batch Revit automation, PDF to CAD conversion, IFC reading inside AI assistants, field damage assessment after an earthquake, a reconstruction proposal pipeline, repair budget reconciliation, and WBS templates for a construction project.

Each file is a write-up: the context, a diagram of the workflow, the decisions I made and why, the numbers I verified, and what broke along the way. A few short code excerpts are my own. There are no client models, drawings or data in this repository.

Not every workflow here uses AI. Where the steps are fixed, it runs as a plain automation; an AI model or agent comes in only where a document or model has to be read or judged.

I'm Juan Camilo Martínez, a freelance automation engineer in Colombia. I work with Revit, IFC, CAD and the spreadsheets that construction projects actually run on.

## Workflows

| # | Workflow | What it automates | Tools | Key verified number | Write-up |
|---|---|---|---|---|---|
| 01 | Revit batch automation driven by an AI agent | Reading models, comparing versions, building massing and landscaping, exporting FBX, IFC and views, with the architect's file untouched | Revit 2027 API, C# (.NET 10), pyRevit, Blender | 425 elements added and 4,122 architect elements verified identical in one run | [01](01-revit-agent-batch-automation.md) |
| 02 | PDF to CAD converter | Vector and scanned PDF plans to layered DXF and DWG in real metres | Python, PyMuPDF, ezdxf, ODA File Converter | 364 of 376 dimensions (97%) within 3 cm, median error 0.37 cm | [02](02-pdf-to-cad-converter.md) |
| 03 | Field damage assessment PWA | The national rapid building-damage form, offline, with voice dictation and the official PDF on the phone | React, TypeScript, IndexedDB, FastAPI, PostgreSQL | 815 unit tests and 49 of 49 field scenarios; 500 concurrent evaluators in 27.9 s | [03](03-field-damage-assessment-pwa.md) |
| 04 | Reconstruction proposal pipeline | Sourced parameters through an evidence gate to a financial engine and a zoning capacity calculator, then Excel, Word, deck, Revit massing and Blender renders | Python, openpyxl, shapely, Revit 2027, Blender 4.5 | Engine reproduces the reference spreadsheet's five totals to the peso; 295 tests passing | [04](04-reconstruction-proposal-pipeline.md) |
| 05 | Revit and IFC models in AI agents | Model readings turned into citable text; an IFC skill that compares areas with the financial spreadsheet | ifcopenshell, Revit API, n8n, Docker | 4 IFC commands; inbox classifier at 97% area accuracy on 71 documents | [05](05-ifc-and-models-in-ai-agents.md) |
| 06 | Repair budget reconciliation | Unit inspection sheets and the general budget made to total the same, for an insurance claim | Python, openpyxl, Excel COM, Tarjan's algorithm | 17,307 formulas scanned; 219 orphan quantities connected | [06](06-repair-budget-reconciliation.md) |
| 07 | WBS, budget, schedule and S-curve templates | A generated construction workbook and a tested WBS core | Python, openpyxl, SQLite, mutation testing | 312 template fields audited, 244 with a source; 114 of 114 mutants killed | [07](07-wbs-budget-schedule-templates.md) |

Workflows 01, 05 and 07 come from a homeowners' committee rebuilding a 232-family residential complex after an earthquake. Workflow 04 is my own project for two residential complexes damaged by the same earthquake. Workflows 02 and 06 were commissions from architects.

## Who this is for

- **Architects** who receive PDFs instead of CAD, or who need numbers out of a Revit model without opening it by hand.
- **BIM coordinators** who want model versions compared element by element, and a rule that says which source wins when the model and the spreadsheet disagree.
- **Construction project managers** who need budgets that reconcile, a WBS that can't break its own structure, and evidence behind every figure in a proposal.
- **Developers and AEC software teams** looking at how an AI agent can operate Revit safely in batch, and how IFC fits into an assistant.

## How I work

- I start from the real file. Before I write code I audit the PDF, the workbook or the model and write down what it contains.
- I measure instead of trusting labels. The scale on a title block, an exit code, or a green test run each get checked against the data.
- Nothing touches the original. Models, drawings and workbooks are copied and fingerprinted first.
- Every figure has a source. If a value is unknown, it stays marked unknown, with the question that would settle it.
- I use Claude Code as my coding agent, with specs, tests and mutation testing as gates. Each project keeps a log of what changed and what was verified, with numbers. The write-ups here come from those logs.

## Contact

Open an issue in this repository, or reach me through my GitHub profile.
