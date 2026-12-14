# 05 · openBIM data extraction: model-based quantity takeoff from IFC inside a team's AI assistants

## Context

The homeowners' committee from workflow 01 works out of a shared drive. Minutes, financial spreadsheets, legal texts and the project architect's Revit models all land there. I built the team a knowledge base that an automation fills from that drive, and later a personal AI assistant for each of the five team members that reads the knowledge base and answers with citations.

Models were the hard part. A 45 MB `.rvt` says nothing to a text pipeline, and a Linux container cannot open Revit. I needed model numbers to be citable like any other source, and the assistants to compare a model with the financial spreadsheet on request.

## Workflow

```mermaid
flowchart LR
  U["Team drops a file in the drive inbox"] --> K["Classifier: design files go to the design folder by extension"]
  K --> RVT{"File type"}
  RVT -->|".rvt"| L["Reader add-in on my PC opens it headless"]
  L --> J["modelo.json, schedules and view PNGs"]
  J --> T["Converter writes citable text and wiki images"]
  RVT -->|".ifc"| A["Assistant skill with ifcopenshell"]
  T --> W["Knowledge base page with sources"]
  A --> C["Summary, spaces, quantities, floors"]
  C --> X["Compare with the current financial spreadsheet"]
  X --> R["Report: how much, where, what to adjust in Revit"]
```

## Key decisions and why

- **Revit stays on the PC, IFC goes to the server.** The assistants run in a Docker container on Linux. The skill tells the user how to export IFC from Revit with base quantities and rooms, and reads that. The `.rvt` is read on my PC by the batch reader from workflow 01.
- **Model readings become text.** A converter turns the reader's JSON into a text file in the knowledge base, next to the transcripts and minutes. A model's slab area can then be cited the same way as a sentence in a meeting minute.
- **The spreadsheet rules.** The team agreed that when the model and the area spreadsheet disagree, the spreadsheet wins and the model gets adjusted. The skill states the difference, where it is, and what would have to change in Revit.
- **Tell the user what the file lacks.** If an IFC has no `IfcSpace` or no quantity sets, the script says so and explains which export option to tick, instead of returning zeros.

This is the core of the IFC reader I wrote for the assistant skill (130 lines in total, four commands):

```python
def cantidades(el):
    q = {}
    for nombre, props in ue.get_psets(el, qtos_only=True).items():
        for k, v in props.items():
            if isinstance(v, (int, float)) and k != 'id':
                q[k] = v
    return q


def cmd_cantidades(m, tipo):
    por = defaultdict(lambda: Counter())
    n = Counter()
    for e in m.by_type(tipo):
        q = cantidades(e)
        piso = piso_de(e)        # storey name from the spatial container
        n[piso] += 1
        for k, v in q.items():
            if 'Area' in k or 'Volume' in k or 'Length' in k:
                por[piso][k] += v
    if not n:
        print('No hay elementos %s.' % tipo)
        return
    for piso in sorted(n):
        detalle = ', '.join('%s %.2f' % (k, v) for k, v in sorted(por[piso].items()))
        print('- %s: %d elementos · %s' % (piso, n[piso], detalle or 'sin cantidades exportadas'))
```

## Numbers (verified)

- First model reading into the knowledge base: 2026-10-19, 45 view images, about 5 minutes, model closed without saving.
- IFC skill: 4 commands, 130 lines of Python.
- Three IFC exports of the architect's model sit in the presentation project, produced by the batch jobs.
- Assistants: 5 member profiles in one container, deployed on 2026-11-24 and 2026-11-25.
- Inbox classifier measured on 71 documents with labels hidden: area 97%, subfolder 92%, type 99%.

## What broke and what I changed

- **Revit files bloated the knowledge base repository.** It reached 569 MB, and each new model version added about 43 MB. From 2026-11-27, new `.rvt`, audio and video stay in the drive. The text reading and the drive id stay in the manifest, so citations still resolve.
- **An automatic wiki entry misread a financial model.** It took hand-typed legacy columns as results. The entry was rewritten against the spreadsheets, and the writer's prompt now says a formula-calculated figure wins over a hand-typed one.
- **Image-only presentations entered almost empty.** I added an OCR fallback when a page has fewer than 25 characters, and rewrote the affected entries.

## Tools

ifcopenshell, Python, Revit 2027 API (C#), FastAPI, n8n, Docker, Obsidian with git, Claude models through an agent framework, Claude Code.

## Status and dates

Pilot. Model readings from 2026-10-19, assistants deployed in late November 2026. I have no record yet of a team member sending the assistant an IFC to analyse, so the IFC skill is built and installed but untested by its users.
