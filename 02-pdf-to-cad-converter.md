# 02 · PDF-to-CAD drawing digitization: layered, to-scale DWG and DXF for as-built documentation

## Context

Architects kept sending me plans as PDF when what they needed was CAD. AutoCAD's PDF import brings every letter in as dozens of segments on top of the real text, and trusts the scale on the title block.

Between September and October 2026 I built a Python toolchain for three kinds of input I met on real commissions:

1. A vector PDF exported from a CAD program, with two floor plans on one sheet.
2. A 25-year-old blueprint scanned at 200 dpi, with no vectors and no text.
3. A structural sheet with several scales on one page.

## Workflow

```mermaid
flowchart TD
  P["PDF from the client"] --> A["Census: layers, strokes, text, raster or vector"]
  A -->|"vector"| V["Optional content groups read as CAD layers"]
  V --> T["Letter strokes dropped, real text kept"]
  T --> S["Scale derived from the plan's own dimensions"]
  S --> D["DXF in metres with a metric dimension style"]
  A -->|"scanned"| R["Red channel and Sauvola threshold"]
  R --> G["Scale from the axis bubbles"]
  G --> B["Tracing base: image at real scale, axes, 5 m witness"]
  D --> C["Verifier checks every dimension"]
  B --> W["DWG through ODA File Converter"]
  C --> W
  W --> X["DWG read back and audited again"]
```

## Key decisions and why

- **Read the layers.** The vector PDF wraps every drawing operation in an optional content block named after its CAD layer: 805 blocks, 22 layer names. Separating by layer needs no heuristics.
- **Text comes in twice.** The PDF had 735 real text strings and also drew each letter as strokes: 4,466 polylines, 24% of the file. I drop the strokes and keep editable text. A stroke only counts as a letter when it sits on the same layer as the character, or door and furniture lines get thrown away.
- **Measure the scale.** The title block said 1:75. The PDF had been replotted to letter size, and the measured scale was 1:257.6. I seed with the 25 longest dimensions, keep segments within 15% of the expected length, and fit a Theil-Sen regression on the 360 pairs left.
- **Use bias as the proof.** Dimension lines run about 10 cm past their value because of the arrowhead. A scale error grows with length, a drawing overshoot stays constant. Short and long dimensions showed the same overshoot within 0.02 cm.
- **DWG without AutoCAD.** No free Python package writes DWG. The ODA File Converter does. Every DWG is converted back to DXF and audited again.
- **Scans get a tracing base.** At 200 dpi several dimensions are ambiguous (3/5/6/8), and auto-tracing returns the outline of each line, which nobody can draw on. I deliver the cleaned image at real scale, the measured axes and a 5.000 m witness line the architect can check in 30 seconds.
- **Several scales on one sheet.** Calibration gave five candidate scales I could not tell apart. I converted in paper millimetres at 1:1, and each view is rescaled by the factor the sheet declares.

## Numbers (verified)

| Check | Result |
|---|---|
| Vector plan | 23,295 paths, 66,055 segments, 22 layers, 735 texts |
| Dimensions within 3 cm in the finished DXF | 364 of 376 (97%), median error 0.37 cm |
| Fitted scale | 1 m = 11.0049 PDF points, typical error 0.21% |
| DWG read back | 16,455 lines, 2,374 polylines, 735 texts, 22 layers, identical to the DXF |
| Scan scale from six axis bubbles | 0.28% from the nominal 1:75 |
| Spread between axis bays on the scan | 7.6 cm, from paper deformation |
| Structural sheet | 65,503 strokes, 29 layers |

## What broke and what I changed

- **Right drawing, wrong new dimensions.** An architect dimensioned a 1.03 m wall and got 103. `ezdxf.new(setup=True)` creates dimension styles with `DIMLFAC=100` and leaves one active. I now define a `METROS` style with `DIMLFAC=1` and set the header variable too. The verifier checks every style and exits 1 if any would multiply. I ran it on the broken file to confirm it fails.
- **ezdxf could not find the ODA converter** installed by winget, because the folder name carries the version. The bridge finds it by pattern.
- **Grey conversion lost blue ink** on the blueprint. The red channel gave better contrast.

## Tools

Python, PyMuPDF, ezdxf, NumPy, Pillow, ODA File Converter, Claude Code.

## Status and dates

Delivered: vector plan on 2026-09-03, scanned base on 2026-09-04, structural sheet on 2026-10-22. Limits I state to clients: no blocks, no associative dimensions, flattened arcs, walls as lines. A PDF does not carry that information.
