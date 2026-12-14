# 06 · Cost estimating after an earthquake: bill of quantities reconciliation for an insurance claim

## Context

After the earthquake, an architect was preparing repair budgets for two damaged apartment buildings. One was for an insurance claim. Each building had a workbook with one inspection sheet per apartment or common area (37 sheets in the first, 36 in the second) and a general budget built from a catalogue of 188 items.

Her rule, in her words: she could not have two different values, because that is an error. The direct cost through the unit sheets and through the general budget had to match to the peso. In the first workbook the total showed zero. In the second, the general budget's quantity column was empty.

I took both as commissions in September 2026 and corrected the workbooks in place, keeping her template, signature and drawings.

## Workflow

```mermaid
flowchart TD
  I["Architect's workbook: unit sheets plus general budget"] --> G["Parse every formula into a dependency graph"]
  G --> Y["Find cycles with Tarjan's algorithm"]
  G --> O["Find quantities that never reach the general budget"]
  G --> D["Find double charges and wrong cell references"]
  Y --> P["Correction plan in JSON"]
  O --> P
  D --> P
  P --> W["Write only the touched cells"]
  W --> E["Open in Excel by COM: full recalculation"]
  E --> C["Check circular references and error cells"]
  C --> T["Both routes total the same, to the peso"]
```

## Key decisions and why

- **Same row, every sheet.** I placed each catalogue item on the same row in every unit sheet and in the general budget. The general budget then sums the same cell across all sheets. A new quantity in any sheet cannot be left out.
- **Edit in place.** openpyxl kept the signature image but dropped the text boxes on some sheets. For the first workbook I edited the sheet XML inside the file and re-serialized only the sheets I touched. For the second I inserted the new row and wrote the cells through Excel itself over COM, which updated the references across the workbook.
- **Excel is the judge.** openpyxl opened without complaint a file that Excel called damaged. Every delivery was opened in Excel by COM, fully recalculated, and checked for circular references and error cells.
- **Run the cycle check on the output too.** Connecting orphan quantities created new cycles, because two rows used the general budget's own quantity as their measurement.
- **Money questions get an explicit answer.** The overhead percentage, charging six general building items, and a new item written over another row were flagged and decided before I applied them.

## Numbers (verified)

| Check | First workbook | Second workbook |
|---|---|---|
| Unit sheets | 37 | 36 |
| Catalogue items | 188 | 188 |
| Formulas scanned | 17,307 | |
| Quantities that never reached the general budget | 219 | whole column empty |
| Cells corrected or written | 297 | 356 |
| File parts left byte-for-byte identical | 44 of 86 | |
| References updated by Excel when the new row went in | | about 7,000 across 44 sheets |

## What broke and what I changed

- **Total at zero.** Two cells in one sheet multiplied a range that included themselves. The circular reference stopped Excel's calculation chain and left zeros and `#REF!` across the totals. Tarjan's algorithm over the formula graph found them: they were the only two in the workbook.
- **A sheet named for façades was a copy of one apartment's sheet** with the tab renamed. Filling it would have charged that apartment twice.
- **Breakdown rows charged on top of their parent.** In 21 rows, sub-items such as a stove were charged under a parent that already carried the quantity. I removed the partial value and kept the quantity.
- **A "divide by two" trick charged half.** In the second workbook every sheet ended with a sum divided by two, which only works when every chapter has a subtotal. Two chapters had none, and three subtotal ranges stopped one row short. I added the missing subtotals and left the division, so it became exact in all 36 sheets.
- **One row had no cost formula**, the only one of 188, and 21 sheets multiplied a demolition item by a measurement two rows below.

## Tools

Python, openpyxl, direct XML editing of .xlsx, Excel automation over COM from PowerShell, Tarjan's strongly connected components, Claude Code.

## Status and dates

Delivered to the architect on 2026-09-13 and 2026-09-23. In the first building, ten apartments had only 11 to 13 of the 188 items measured at delivery, so the total was expected to rise once they were measured.
