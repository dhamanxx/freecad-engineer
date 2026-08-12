# FreeCAD Recipes (Cookbook)

> **VERIFIED against FreeCAD 1.1 + `neka-nat/freecad-mcp` on 2026-08-11.**
> Every recipe below was exercised end to end in a live golden-path run (see
> `../workflows/golden-path-simple-part.md`): document/body creation, an XY-plane sketch, a pad,
> a spreadsheet-driven expression, a through-hole pocket, inspection, recompute-check, and STEP/STL
> export all succeeded, producing the expected 44 858.41 mm³ part. Property/method names here match
> FreeCAD 1.1. If you run against a different FreeCAD version and a call fails, inspect the real
> object's properties/methods before retrying — do not silently invent a replacement API.

This file is a reference cookbook, not a tutorial. Each recipe is a small, self-contained, deterministic step. Use recipes in sequence to build a Part Design model: `new-document-body` → `sketch-on-plane` → `pad` → (optional) `parameter-spreadsheet` → `pocket-hole` → `inspect` / `recompute-check` → `export`.

Object/variable names are kept consistent across recipes so they can be chained in one script:
- `doc` — the active document
- `body` — the `PartDesign::Body`
- `sk` — the base sketch (`BaseSketch`)
- `pad` — the base pad (`BasePad`)
- `sheet` — the parameter spreadsheet (`Parameters`)
- `holeSk` — the hole sketch (`HoleSketch`)
- `pocket` — the hole pocket (`Hole`)

Scope: this cookbook covers only Part Design solid modeling (document, sketch, pad, pocket, spreadsheet, inspection, recompute, export). It does not cover CAM, assemblies, FEM, or machine/material/tool profiles.

---

## `recipe:canonical-parametric-part`  ← START HERE for a simple parametric part

**What it does**
One self-contained script that builds a complete parametric plate with a centered through hole,
driven by a spreadsheet. **Copy the whole thing and change only the four numbers at the top.**
Do not compose your own version from the smaller recipes unless this one does not fit — the
smaller recipes below exist for building non-plate shapes, not for re-deriving this.

**Code** (verified end to end 2026-08-11, FreeCAD 1.1: for L=120,W=60,T=10,HOLE=20 → volume 68858.407, bbox 120×60×10)
```python
import FreeCAD as App, Part

# ---- PARAMETERS: change ONLY these numbers ----
DOC  = "Holder"
L    = 120.0   # length  (X)
W    = 60.0    # width   (Y)
T    = 10.0    # thickness (Z)
HOLE = 20.0    # hole diameter
# ------------------------------------------------

# start clean: if the document already exists, close it, then make a fresh one
if DOC in [d.Name for d in App.listDocuments().values()]:
    App.closeDocument(DOC)
doc = App.newDocument(DOC)

body = doc.addObject("PartDesign::Body", "Body")
doc.recompute()

# spreadsheet parameters (editable in the FreeCAD GUI)
sheet = doc.addObject("Spreadsheet::Sheet", "Parameters")
for cell,(alias,val) in {"B1":("length",L),"B2":("width",W),"B3":("thickness",T),"B4":("hole_d",HOLE)}.items():
    sheet.set(cell, str(val)); sheet.setAlias(cell, alias)
doc.recompute()

# base sketch on XY plane; rectangle centered on origin (coords computed from params)
sk = body.newObject("Sketcher::SketchObject", "BaseSketch")
sk.AttachmentSupport = [(doc.XY_Plane, "")]
sk.MapMode = "FlatFace"
hx, hy = L/2.0, W/2.0
sk.addGeometry(Part.LineSegment(App.Vector(-hx,-hy,0), App.Vector(hx,-hy,0)), False)
sk.addGeometry(Part.LineSegment(App.Vector(hx,-hy,0),  App.Vector(hx, hy,0)), False)
sk.addGeometry(Part.LineSegment(App.Vector(hx, hy,0),  App.Vector(-hx,hy,0)), False)
sk.addGeometry(Part.LineSegment(App.Vector(-hx,hy,0),  App.Vector(-hx,-hy,0)),False)
doc.recompute()

# pad; thickness driven live by the spreadsheet
pad = body.newObject("PartDesign::Pad", "BasePad")
pad.Profile = sk
pad.setExpression("Length", "Parameters.thickness")
doc.recompute()

# hole sketch on base plane; circle centered (radius from params)
hsk = body.newObject("Sketcher::SketchObject", "HoleSketch")
hsk.AttachmentSupport = [(doc.XY_Plane, "")]
hsk.MapMode = "FlatFace"
hsk.addGeometry(Part.Circle(App.Vector(0,0,0), App.Vector(0,0,1), HOLE/2.0), False)
doc.recompute()

# through-hole pocket; Reversed so the cut goes INTO the pad
pk = body.newObject("PartDesign::Pocket", "Hole")
pk.Profile = hsk
pk.Type = "ThroughAll"
pk.Reversed = True
doc.recompute()

# verify by printing real state (never assume from success)
print("errors :", [o.Name for o in doc.Objects if o.State and "Error" in o.State])
print("invalid:", [o.Name for o in doc.Objects if hasattr(o,"isValid") and not o.isValid()])
print("volume :", round(body.Shape.Volume,3))
bb = body.Shape.BoundBox
print("bbox   :", round(bb.XLength,2), round(bb.YLength,2), round(bb.ZLength,2))
```

**How to verify**
- `errors` and `invalid` both print as empty lists `[]`.
- `volume` ≈ `L*W*T - pi*(HOLE/2)**2*T`.
- `bbox` equals your `L W T`.

**Note**
Geometry is drawn at coordinates computed from the parameters in Python — this deliberately
avoids the sketch-constraint API (`addConstraint` with geometry indices), which is where small
models hallucinate. To change dimensions, edit the numbers and re-run the whole script. `pad`
thickness is additionally bound live to the spreadsheet as a demonstration of the expression
mechanism.

Need real sketch constraints, named/expression-driven dimensions, multiple or parametric hole
positions, or failure recovery? This template does not cover those — use
`partdesign-python.md` (the canonical, verified FreeCAD 1.1 patterns for constraint-driven work).

---

## `recipe:new-document-body`

**What it does**
Creates a new FreeCAD document and an empty `PartDesign::Body` inside it. This is the minimal starting point for any Part Design solid.

**Code**
```python
import FreeCAD as App

doc = App.newDocument("Part1")
body = doc.addObject("PartDesign::Body", "Body")
doc.recompute()
```

**How to verify**
- `doc` is not `None`.
- `body` is present in `doc.Objects`.
- `doc.recompute()` returns without raising an exception.

---

## `recipe:sketch-on-plane`

**What it does**
Creates a sketch attached to the XY origin plane inside `body`, then adds geometry and constraints. Use this pattern for any sketch that starts from a base origin plane (for sketches on a face or datum instead, change only the attachment).

**Code**
```python
sk = body.newObject("Sketcher::SketchObject", "BaseSketch")
sk.AttachmentSupport = [(doc.XY_Plane, "")]
sk.MapMode = "FlatFace"

# add lines / rectangle, then dimensional + geometric constraints
# example: a simple rectangle centered on the origin
import Part
sk.addGeometry(Part.LineSegment(App.Vector(-40, -30, 0), App.Vector(40, -30, 0)), False)
sk.addGeometry(Part.LineSegment(App.Vector(40, -30, 0), App.Vector(40, 30, 0)), False)
sk.addGeometry(Part.LineSegment(App.Vector(40, 30, 0), App.Vector(-40, 30, 0)), False)
sk.addGeometry(Part.LineSegment(App.Vector(-40, 30, 0), App.Vector(-40, -30, 0)), False)
# add coincident, horizontal/vertical, and symmetry constraints so the
# rectangle stays centered on the origin under edits

doc.recompute()
```

**How to verify**
- `sk.MapMode == "FlatFace"`.
- No error state after `doc.recompute()`.
- The sketch has no unresolved conflicting/redundant constraints.

**Note**
Prefer symmetry and coincident-to-origin constraints so the profile stays centered as dimensions change.

---

## `recipe:pad`

**What it does**
Extrudes `sk` into a solid using a `PartDesign::Pad`, producing the base solid of `body`.

**Code**
```python
pad = body.newObject("PartDesign::Pad", "BasePad")
pad.Profile = sk
pad.Length = 10.0
doc.recompute()
```

**How to verify**
- `pad.isValid()` is `True`.
- `body.Shape.Volume > 0`.

---

## `recipe:parameter-spreadsheet`

**What it does**
Centralizes a dimension in a `Spreadsheet::Sheet` object and references it from a feature property by expression, instead of hard-coding the number. Use this for any dimension that should be editable from one place.

**Code**
```python
# get-or-create: reuse the Parameters sheet if it exists, so re-running does
# not create Parameters001 (doc.getObject returns None when absent)
sheet = doc.getObject("Parameters")
if sheet is None or sheet.TypeId != "Spreadsheet::Sheet":
    sheet = doc.addObject("Spreadsheet::Sheet", "Parameters")
sheet.set("A1", "length")
sheet.set("B1", "80")
sheet.setAlias("B1", "length")
doc.recompute()

pad.setExpression("Length", "Parameters.length")
doc.recompute()
```

**Note**
This rebinds `pad.Length` from the fixed `10.0` set in `recipe:pad` to the `length` alias
(80) purely to demonstrate the expression mechanism. The `pad.Length` -> `Parameters.length`
binding shown here is illustrative only, not a rule to copy verbatim: in a real part, bind
each feature dimension to the parameter that actually controls it (e.g. a plate's Pad length
is driven by its thickness parameter, not by its length parameter).

**How to verify**
- Editing `Parameters.length` (e.g. `sheet.set("B1", "100")`) and calling `doc.recompute()` changes `pad.Length` and the resulting `body.Shape` geometry.
- `pad.Length` after recompute equals the current value of the `length` alias.

---

## `recipe:pocket-hole`

**What it does**
Cuts a through hole in `body` using a `PartDesign::Pocket` driven by a circular sketch. Use `Type = "ThroughAll"` so the cut is guaranteed to fully pierce the solid regardless of its thickness.

**Code** (verified 2026-08-11, FreeCAD 1.1)
```python
holeSk = body.newObject("Sketcher::SketchObject", "HoleSketch")
# Attach to the base datum plane (doc.XY_Plane), NOT to a face like "Face6":
# generated face numbering is not stable across edits, whereas the origin
# plane is a stable reference. Support must be set BEFORE MapMode, same
# order as recipe:sketch-on-plane.
holeSk.AttachmentSupport = [(doc.XY_Plane, "")]
holeSk.MapMode = "FlatFace"
import Part
holeSk.addGeometry(Part.Circle(App.Vector(0, 0, 0), App.Vector(0, 0, 1), 10.0), False)  # r=10 -> Ø20
doc.recompute()

pocket = body.newObject("PartDesign::Pocket", "Hole")
pocket.Profile = holeSk
pocket.Type = "ThroughAll"
# The sketch is on the base plane and the pad rises on the +Z side of it.
# A pocket cuts along the sketch normal; the DEFAULT direction here removes
# NO material (the cut points away from the solid). Reversed = True aims the
# cut into the pad. Verified: without this the volume stayed 48000; with it
# the volume became 44858.41. If your hole sketch sits on the solid's TOP
# face instead, Reversed is usually not needed — always check the volume delta.
pocket.Reversed = True
doc.recompute()
```

**How to verify**
- `pocket.isValid()` is `True`.
- `body.Shape.Volume` decreased by roughly the expected removed volume (hole area x wall thickness). If it did **not** decrease, the cut went the wrong way — toggle `pocket.Reversed` and recompute.

**Note**
The cut must intersect the solid. If `holeSk` is positioned/attached so the circle falls outside `body.Shape`, or the pocket direction points away from the material, the pocket produces no change — inspect `pocket.isValid()` **and** the volume delta before continuing; a valid pocket that removed nothing is the trap.

---

## `recipe:inspect`

**What it does**
Reads back model state (geometry and validity) through Python/MCP instead of trusting appearance alone. Run this after any significant construction step.

**Code**
```python
shape = body.Shape
print(shape.Volume, shape.BoundBox)

invalid = [o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()]
print(invalid)
```

**How to verify**
- `shape.Volume` and `shape.BoundBox` match the expected size/extent for the current design.
- `invalid` is an empty list.

---

## `recipe:recompute-check`

**What it does**
The mandatory check to run after any feature-creating or feature-editing operation: recompute the document, then confirm nothing is left broken. Never proceed to the next feature on top of a known failure.

**Code**
```python
n_recomputed = doc.recompute()  # count of objects recomputed, NOT a failure/error count

errors = [o.Name for o in doc.Objects if o.State and "Error" in o.State]
invalid = [o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()]

print("recomputed:", n_recomputed)
print("errors:", errors)
print("invalid:", invalid)
```

**How to verify**
- `errors` is an empty list (no object has `"Error"` in `obj.State`).
- `invalid` is an empty list (`obj.isValid()` is `True` for every solid-producing object).
- If either list is non-empty: stop, inspect the named object's properties and its upstream dependency (sketch/profile/reference), fix it, and re-run this recipe before creating any further feature.

---

## `recipe:export`

**What it does**
Exports the target body's shape to STEP and STL, then confirms each file actually exists on disk. Only export after `recipe:recompute-check` and `recipe:inspect` both pass clean.

**Code**
```python
import os

step_path = "/path/out.step"
stl_path = "/path/out.stl"

body.Shape.exportStep(step_path)
body.Shape.exportStl(stl_path)

assert os.path.exists(step_path)
assert os.path.exists(stl_path)
```

**How to verify**
- `os.path.exists(step_path)` is `True`.
- `os.path.exists(stl_path)` is `True`.
- Report the absolute path of each exported file back to the user.
