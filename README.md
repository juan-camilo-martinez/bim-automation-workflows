# BIM automation workflows

These are BIM automation workflows for AEC (architecture, engineering and construction) that I designed and built in 2026, for contractors, architecture firms, real estate developers and project managers. They cover Revit API add-in development, model QA/QC, openBIM (IFC) quantity takeoff, PDF-to-CAD drawing digitization, post-earthquake rapid damage assessment, automated feasibility studies, cost estimating and project controls.

Each file is a write-up: the context, a diagram of the workflow, the decisions I made and why, the numbers I verified, and what broke along the way. A few short code excerpts are my own. There are no client models, drawings or data in this repository.

Not every workflow here uses AI. Where the steps are fixed, it runs as a plain automation; an AI model or agent comes in only where a document or model has to be read or judged.

I'm Juan Camilo Martínez, a freelance automation engineer in Colombia. I work with Revit, IFC, CAD and the spreadsheets that construction projects actually run on.

## Workflows

| # | Service (AEC term) | What it automates | Automation and AI | Tools | Key verified number | Write-up |
|---|---|---|---|---|---|---|
| 01 | Revit API add-in development: model QA/QC, massing studies, landscape modeling | Reading models, comparing versions, building massing and landscaping, exporting IFC, FBX and views, with the architect's model untouched | Three C# add-ins run in batch by an AI agent through a file mailbox | Revit 2027 API, C# (.NET 10), pyRevit, Blender | 425 elements added and 4,122 architect elements verified unchanged in one run | [01](01-revit-agent-batch-automation.md) |
| 02 | PDF-to-CAD drawing digitization (as-built documentation) | Vector and scanned PDF drawings to layered DWG and DXF in real metres | Scale calibrated automatically from the drawing's own dimensions | Python, PyMuPDF, ezdxf, ODA File Converter | 364 of 376 dimensions (97%) within 3 cm, median error 0.37 cm | [02](02-pdf-to-cad-converter.md) |
| 03 | Post-earthquake rapid damage assessment (building safety evaluation) | The national rapid assessment form, offline, with the official PDF generated on the phone | AI voice dictation, always reviewed by the inspector | React, TypeScript, IndexedDB, FastAPI, PostgreSQL | 815 unit tests and 49 of 49 field scenarios; 500 concurrent evaluators in 27.9 s | [03](03-field-damage-assessment-pwa.md) |
| 04 | Feasibility studies: zoning capacity analysis and development pro forma | Sourced parameters to Excel scenarios, Word reports, a deck, Revit massing and Blender architectural visualization | Evidence gate and generated documents; no figure typed by hand | Python, openpyxl, shapely, Revit 2027, Blender 4.5 | Pro forma reproduces the reference spreadsheet's five totals to the peso; 295 tests passing | [04](04-reconstruction-proposal-pipeline.md) |
| 05 | openBIM (IFC) data extraction and model-based quantity takeoff | Model readings turned into citable text; area schedules compared with the cost model | IFC readings available to the team's AI assistants | ifcopenshell, Revit API, n8n, Docker | 4 IFC commands; inbox classifier at 97% area accuracy on 71 documents | [05](05-ifc-and-models-in-ai-agents.md) |
| 06 | Cost estimating: bill of quantities (BoQ) reconciliation | Unit inspection sheets and the general repair budget made to total the same, for an insurance claim | Automated audit of every formula in the workbooks | Python, openpyxl, Excel COM, Tarjan's algorithm | 17,307 formulas scanned; 219 orphan quantities connected | [06](06-repair-budget-reconciliation.md) |
| 07 | Project controls: WBS, cost estimate, schedule and S-curve (4D/5D) | A generated construction workbook and a tested WBS core | Templates generated and audited field by field | Python, openpyxl, SQLite, mutation testing | 312 template fields audited, 244 with a source; 114 of 114 mutants killed | [07](07-wbs-budget-schedule-templates.md) |

Workflows 01, 05 and 07 come from a homeowners' committee rebuilding a 232-family residential complex after an earthquake. Workflow 04 is my own project for two residential complexes damaged by the same earthquake. Workflows 02 and 06 were commissions from architects.

## Who this is for

- **Architects** who receive PDFs instead of CAD, or who need numbers out of a Revit model without opening it by hand.
- **BIM coordinators** who want model versions compared element by element, and a rule that says which source wins when the model and the spreadsheet disagree.
- **Construction project managers** who need budgets that reconcile, a WBS that can't break its own structure, and evidence behind every figure in a proposal.
- **Real estate developers** who need a feasibility study (zoning capacity, pro forma, massing) where every figure has a source.
- **Developers and AEC software teams** looking at how an AI agent can operate Revit safely in batch, and how IFC fits into an assistant.

## How I work

- I start from the real file. Before I write code I audit the PDF, the workbook or the model and write down what it contains.
- I measure instead of trusting labels. The scale on a title block, an exit code, or a green test run each get checked against the data.
- Nothing touches the original. Models, drawings and workbooks are copied and fingerprinted first.
- Every figure has a source. If a value is unknown, it stays marked unknown, with the question that would settle it.
- I use Claude Code as my coding agent, with specs, tests and mutation testing as gates. Each project keeps a log of what changed and what was verified, with numbers. The write-ups here come from those logs.

## Contact

Open an issue in this repository, or reach me through my GitHub profile.
