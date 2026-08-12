# FreeCAD Parametric Spreadsheet

For mechanical models with multiple driving dimensions, prefer a
Spreadsheet as the central parameter source.

## Parameter table

Create:

    Spreadsheet::Sheet
        Name = Parameters

Recommended structure:

| Cell | Parameter | Example |
|---|---|---|
| A1 | Width | |
| B1 | 100 mm | |
| A2 | Height | |
| B2 | 60 mm | |
| A3 | Thickness | |
| B3 | 8 mm | |
| A4 | HoleDiameter | |
| B4 | 8 mm | |
| A5 | EdgeOffset | |
| B5 | 10 mm | |

Use aliases:

    Width
    Height
    Thickness
    HoleDiameter
    EdgeOffset

## Create spreadsheet

Use a get-or-create guard so re-running the script reuses the existing sheet
instead of creating `Parameters001`, `Parameters002`, ... (verified FreeCAD 1.1:
`doc.getObject(name)` returns `None` when it does not exist; re-setting a value or
alias on an existing cell is safe).

```python
# get-or-create: reuse the Parameters sheet if it already exists
sheet = doc.getObject("Parameters")
if sheet is None or sheet.TypeId != "Spreadsheet::Sheet":
    sheet = doc.addObject("Spreadsheet::Sheet", "Parameters")

sheet.Label = "Parameters"

sheet.set("A1", "Width")
sheet.set("B1", "100 mm")

sheet.set("A2", "Height")
sheet.set("B2", "60 mm")

sheet.set("A3", "Thickness")
sheet.set("B3", "8 mm")

sheet.set("A4", "HoleDiameter")
sheet.set("B4", "8 mm")

sheet.set("A5", "EdgeOffset")
sheet.set("B5", "10 mm")

sheet.setAlias("B1", "Width")
sheet.setAlias("B2", "Height")
sheet.setAlias("B3", "Thickness")
sheet.setAlias("B4", "HoleDiameter")
sheet.setAlias("B5", "EdgeOffset")

doc.recompute()