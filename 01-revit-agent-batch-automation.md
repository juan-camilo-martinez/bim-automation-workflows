# 01 · Revit API add-ins for model QA/QC, massing studies and IFC exports, run in batch by an AI agent

## Context

A homeowners' committee is rebuilding a 232-family residential complex that an earthquake left uninhabitable. The project architect draws the scheme in Revit and uploads a new model every few days. The team needed numbers from each model, comparisons between versions, landscaping on top of the design, and clean views for the owners' assembly.

I wanted an AI coding agent (Claude Code) to do that work in Revit 2027 with nobody clicking through the interface, and with the architect's file untouched.

## Workflow

```mermaid
flowchart LR
  A["New .rvt uploaded"] --> B["Copy the model, record its md5"]
  B --> C["Agent writes a job JSON in the mailbox"]
  C --> D["Agent launches Revit 2027"]
  D --> E["C# add-in waits for Idling, opens the copy headless"]
  E --> F["Read, build or export in a Transaction"]
  F --> G["JSON, PNG, FBX, IFC and a run log"]
  G --> H["Job renamed to .hecho, Revit exits"]
  H --> I["Agent reads the log before the next step"]
  I --> J["FBX to Blender renders"]
```

There is no live connection or MCP server. Revit runs in batch through a file mailbox. I wrote three add-ins in C# for .NET 10:

| Add-in | What it does |
|---|---|
| Reader | Levels, counts and sums by category and type, rooms, areas, views, schedules. Never saves. |
| Builder | Creates or deletes slabs and towers for a scenario, exports PNG views, FBX and IFC4. |
| Landscaping | Adds floors, DirectShape solids and trees to a copy. Fingerprints every element before and after, and refuses to save if any architect element changed. |

A pyRevit startup extension in the presentation repository exports line views the same way.

The shared core, trimmed:

```csharp
static void OnIdling(object sender, IdlingEventArgs e)
{
    var uiapp = (UIApplication)sender;
    uiapp.Idling -= OnIdling;                   // run once
    try
    {
        var job = JsonSerializer.Deserialize<Dictionary<string, string>>(File.ReadAllText(Job));
        File.Move(Job, Job + ".running", true);
        var doc = uiapp.Application.OpenDocumentFile(job["model"]);   // no UI
        // ... apply the order inside a Transaction, write results ...
        doc.SaveAs(job["save_as"], new SaveAsOptions { OverwriteExistingFile = true });
        doc.Close(false);
    }
    catch (Exception ex) { /* written to the run log */ }
    finally
    {
        File.Move(Job + ".running", Job + ".hecho", true);
        uiapp.PostCommand(RevitCommandId.LookupPostableCommandId(PostableCommand.ExitRevit));
    }
}
```

## Key decisions and why

- **Batch over live control.** Every run leaves its order, outputs and log on disk, so it can be inspected and replayed.
- **Work in `Idling`.** Revit cannot open documents during `OnStartup`.
- **Never save over the input.** Results go to `SaveAs` with a new name, or the model closes unsaved.
- **The marker and `ExitRevit` live in `finally`.** The launcher learns the run ended even when it failed.
- **The spreadsheet rules.** When a model and the team's area spreadsheet disagree, the model is normalized to the spreadsheet.

## Numbers (verified)

- First reading, 2026-10-19: model opened headless, 45 view images exported, closed unsaved, about 5 minutes.
- Version comparison, 2026-11-02: 1,744 elements present in two uploads were identical within 2 mm in box, outline, area, volume, level and type. Only one pavilion changed.
- Landscaping, 2026-11-17: 425 elements added (179 floors, 233 solids, 13 trees). 4,122 architect elements checked one by one and found identical.
- Reused on my own proposal in December 2026: 870 and 921 new elements on two sites, 0 changed, 0 lost.
- Launcher: polls every 5 seconds, gives up after 40 minutes, exits 0, 1 or 2.

## What broke and what I changed

- **Exit code 0 lied.** It only says Revit closed. The rule now is to read the run log and result file after every run.
- **"wrong EndCap condition"** when replacing a duplicated floor type's compound structure. I kept the structure and changed width and material on one layer.
- **Revit stuck on its Home screen** after finishing. The launcher closes that window a minute after the marker appears.
- **Lost source.** The installed Builder DLL had FBX export, but its source file was gone. The setup guide now gives the recipe to rewrite it.
- **Unsigned add-in prompt.** A person answers it. The agent never does.
- **Blender wiped my Bonsai (IFC) extension libraries** during a background render. Background runs now use their own user folder and a GPU lock.

## Tools

Revit 2027 API, C# on .NET 10, pyRevit, Git Bash, Python with shapely, Blender 4.5, Claude Code.

## Status and dates

Pilot. Readings from 2026-10-19, landscaping on 2026-11-17, setup guide revised 2026-11-19, reused in December 2026 (workflow 04). One Revit instance at a time is a limit of the mailbox design.
