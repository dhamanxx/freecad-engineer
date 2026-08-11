# Task 1 Brief: Create `freecad-recipes.md` (the cookbook)

## Global Constraints (bind this task)
- Target: FreeCAD 1.1+ with `neka-nat/freecad-mcp` connected to Pi Agent.
- Audience is a SMALL local LLM (7–14B): prefer short, imperative instructions; every code recipe MUST be minimal, deterministic, and carry an explicit "how to verify it worked" check.
- All new FreeCAD Python and MCP call shapes are marked **candidate** until confirmed by a live run. Never present unverified API as confirmed. Put a candidate warning at the top of the file. (This candidate status is INTENDED by the plan — it is not a defect.)
- YAGNI hard boundary: no CAM, no assemblies, no FEM, no machine/material/tool profiles.
- Skill content language: English.
- Format each recipe as: **What it does / Code / How to verify**.

## File to create
`C:\work\freecad\freecad-engineer\references\freecad-recipes.md`

## Recipe IDs this file MUST define (exact IDs — referenced by other files)
`recipe:new-document-body`, `recipe:sketch-on-plane`, `recipe:pad`, `recipe:parameter-spreadsheet`, `recipe:pocket-hole`, `recipe:inspect`, `recipe:recompute-check`, `recipe:export`.

## Required content per recipe (representative code is CANDIDATE — verify against installed FreeCAD; keep names consistent)

### new-document-body
Minimal Part Design setup.
```python
import FreeCAD as App
doc = App.newDocument("Part1")
body = doc.addObject("PartDesign::Body", "Body")
doc.recompute()
```
Verify: `doc` exists, `body` in `doc.Objects`, `doc.recompute()` returns without raising.

### sketch-on-plane
Create a sketch attached to the XY origin plane and add geometry + constraints.
```python
sk = body.newObject("Sketcher::SketchObject", "BaseSketch")
sk.AttachmentSupport = [(doc.XY_Plane, "")]
sk.MapMode = "FlatFace"
# add lines / rectangle, then dimensional + geometric constraints
doc.recompute()
```
Verify: `sk.MapMode == "FlatFace"`, no error state after recompute. Note: prefer symmetry / coincident-to-origin constraints so the profile is centered.

### pad
```python
pad = body.newObject("PartDesign::Pad", "BasePad")
pad.Profile = sk
pad.Length = 10.0
doc.recompute()
```
Verify: `pad.isValid()` and `body.Shape.Volume > 0`.

### parameter-spreadsheet
Centralize dimensions in a Spreadsheet and reference by expression.
```python
sheet = doc.addObject("Spreadsheet::Sheet", "Parameters")
sheet.set("A1", "length"); sheet.set("B1", "80")
sheet.setAlias("B1", "length")
doc.recompute()
pad.setExpression("Length", "Parameters.length")
```
Verify: editing `Parameters.length` and recomputing changes geometry.

### pocket-hole
Cut a through hole via a Pocket from a circle sketch. Include the "cut must intersect the solid" note and prefer `Type = "ThroughAll"`.
```python
holeSk = body.newObject("Sketcher::SketchObject", "HoleSketch")
# attach to top face or a datum; draw a centered circle Ø20
pocket = body.newObject("PartDesign::Pocket", "Hole")
pocket.Profile = holeSk
pocket.Type = "ThroughAll"
doc.recompute()
```
Verify: `pocket.isValid()`, volume decreased by the expected amount.

### inspect
How to read model state through MCP / Python.
```python
shape = body.Shape
print(shape.Volume, shape.BoundBox)
print([o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()])
```
Verify: volume and bounding box match expectations; the invalid-objects list is empty.

### recompute-check
The mandatory loop after any feature: recompute, then check for touched/error objects. Include how to detect a failed recompute (e.g. objects left in error / `doc.recompute()` return count, and checking `obj.State` / `obj.isValid()`).

### export
Export the target body to STEP and STL, then confirm the file exists on disk.
```python
body.Shape.exportStep("/path/out.step")
import os; assert os.path.exists("/path/out.step")
```
Verify: file exists; report its absolute path. (Also show an STL export line.)

## Steps
1. Write the file header + candidate warning.
2–9. Write each recipe above in What/Code/Verify format.
10. Self-check: every recipe has What/Code/Verify; no TODO/placeholder; every recipe ID present; candidate warning at top.
11. Save the file.

## Definition of done
File exists at the path above, contains all 8 recipe IDs in What/Code/Verify format, candidate warning at top, no placeholders, English.
