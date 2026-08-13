# FreeCAD PartDesign Python Recipes

This reference contains canonical Python patterns for creating
parametric mechanical parts in FreeCAD.

IMPORTANT:

Do NOT invent FreeCAD API calls.
Use the patterns in this file when possible.

When to use this file vs. the cookbook:
- **Default to the cookbook.** `references/prelude.md` builds any polygonal or
  rectangular profile with any number of holes, fully constrained and driven by
  the `Parameters` spreadsheet, without you writing a single constraint call.
  Start there for every part.
- Use THIS file only for what the prelude does not cover — fillets, chamfers,
  arcs, revolutions, features driven off a face, and failure recovery. It is
  raw API reference, so treat every snippet as something to verify live before
  trusting it, and prefer adding a verified helper to the prelude over pasting
  constraint calls into a part script (see "Adding a new helper" there).

Preferred architecture:

    PartDesign::Body
        |
        +-- Sketcher::SketchObject
        |
        +-- PartDesign::Pad / other additive feature
        |
        +-- Sketcher::SketchObject
        |
        +-- PartDesign::Pocket / other subtractive feature


============================================================
1. IMPORTS
============================================================

For PartDesign + Sketcher scripting:

```python
import FreeCAD as App
import Part
import Sketcher
```

Use FreeCADGui only when GUI interaction is explicitly required.


============================================================
2. CREATE DOCUMENT
============================================================

New document:

```python
doc = App.newDocument("HolderParametric")
```

Existing document:

```python
doc = App.getDocument("HolderParametric")
```

Verify an existing document when necessary:

```python
doc = App.getDocument("HolderParametric")

if doc is None:
    raise RuntimeError("Document HolderParametric does not exist")
```


============================================================
3. CREATE PARTDESIGN BODY
============================================================

Correct:

```python
body = doc.addObject(
    "PartDesign::Body",
    "Body"
)

body.Label = "Main Body"

doc.recompute()
```

A Body is already a FreeCAD document object.

DO NOT use:

```python
body.Obj
```

DO NOT use:

```python
body.Obj.Placement
```

If placement must be changed:

```python
body.Placement = App.Placement(
    App.Vector(0, 0, 0),
    App.Rotation()
)
```


============================================================
4. CREATE SKETCH INSIDE BODY
============================================================

Preferred:

```python
sketch = body.newObject(
    "Sketcher::SketchObject",
    "BaseSketch"
)
```

This puts the sketch directly into the Body.

DO NOT use:

```python
doc.addObject(
    "PartDesign::Sketch",
    "Sketch"
)
```

DO NOT create another Body merely because sketch creation fails.


============================================================
5. BODY ORIGIN
============================================================

Inspect Body Origin when necessary:

```python
for obj in body.Origin.OriginFeatures:
    print(
        obj.Name,
        obj.Role,
        obj.TypeId
    )
```

Typical planes:

```text
XY_Plane
XZ_Plane
YZ_Plane
```

Do NOT create a fake GroundPlane:

```python
doc.addObject(
    "PartDesign::GroundPlane",
    "GroundPlane"
)
```


============================================================
6. FIND XY PLANE
============================================================

Robust approach:

```python
xy_plane = None

for obj in body.Origin.OriginFeatures:
    if obj.Role == "XY_Plane":
        xy_plane = obj
        break

if xy_plane is None:
    raise RuntimeError("Body XY plane not found")
```

For XZ:

```python
xz_plane = None

for obj in body.Origin.OriginFeatures:
    if obj.Role == "XZ_Plane":
        xz_plane = obj
        break
```

For YZ:

```python
yz_plane = None

for obj in body.Origin.OriginFeatures:
    if obj.Role == "YZ_Plane":
        yz_plane = obj
        break
```


============================================================
7. ATTACH SKETCH TO XY PLANE
============================================================

Use:

```python
sketch.AttachmentSupport = (
    xy_plane,
    [""]
)

sketch.MapMode = "FlatFace"

doc.recompute()
```

DO NOT use:

```python
sketch.Map = ...
```

Property name note (verified FreeCAD 1.1): the attachment property is
`AttachmentSupport`, NOT `Support`. `Support` was the FreeCAD 0.21 name and
raises `AttributeError: 'Sketcher.SketchObject' object has no attribute 'Support'`
on 1.0+. The value form `(plane, [""])` is accepted.

Inspect when debugging:

```python
print("AttachmentSupport:", sketch.AttachmentSupport)
print("MapMode:", sketch.MapMode)
```


============================================================
8. CENTERED RECTANGLE
============================================================

For a plate centered around the global origin:

```text
width  = 100
height = 60

X = -50 ... +50
Y = -30 ... +30
```

Use:

```python
width = 100.0
height = 60.0

x1 = -width / 2
x2 =  width / 2
y1 = -height / 2
y2 =  height / 2
```

Create geometry:

```python
geometry = [
    Part.LineSegment(
        App.Vector(x1, y1, 0),
        App.Vector(x2, y1, 0)
    ),
    Part.LineSegment(
        App.Vector(x2, y1, 0),
        App.Vector(x2, y2, 0)
    ),
    Part.LineSegment(
        App.Vector(x2, y2, 0),
        App.Vector(x1, y2, 0)
    ),
    Part.LineSegment(
        App.Vector(x1, y2, 0),
        App.Vector(x1, y1, 0)
    )
]

for line in geometry:
    sketch.addGeometry(
        line,
        False
    )
```

Initial coordinates are not a substitute for constraints.


============================================================
9. BASIC GEOMETRIC CONSTRAINTS
============================================================

Horizontal:

```python
sketch.addConstraint(
    Sketcher.Constraint("Horizontal", 0)
)
```

Vertical:

```python
sketch.addConstraint(
    Sketcher.Constraint("Vertical", 1)
)
```

Coincident endpoints:

```python
sketch.addConstraint(
    Sketcher.Constraint(
        "Coincident",
        0, 2,
        1, 1
    )
)
```

Typical rectangle connectivity:

```python
sketch.addConstraint(
    Sketcher.Constraint("Coincident", 0, 2, 1, 1)
)

sketch.addConstraint(
    Sketcher.Constraint("Coincident", 1, 2, 2, 1)
)

sketch.addConstraint(
    Sketcher.Constraint("Coincident", 2, 2, 3, 1)
)

sketch.addConstraint(
    Sketcher.Constraint("Coincident", 3, 2, 0, 1)
)
```


============================================================
10. DIMENSIONAL CONSTRAINTS
============================================================

Examples:

```python
Sketcher.Constraint(
    "DistanceX",
    geometry_index,
    point_index,
    value
)
```

```python
Sketcher.Constraint(
    "DistanceY",
    geometry_index,
    point_index,
    value
)
```

```python
Sketcher.Constraint(
    "Radius",
    circle_index,
    radius
)
```

```python
Sketcher.Constraint(
    "Diameter",
    circle_index,
    diameter
)
```

Track geometry and constraint indexes explicitly.

Do not guess indexes.


============================================================
11. NAMED CONSTRAINTS
============================================================

Example:

```python
width_constraint = sketch.addConstraint(
    Sketcher.Constraint(
        "Distance",
        0,
        width
    )
)

sketch.renameConstraint(
    width_constraint,
    "PlateWidth"
)
```

Named constraints make design intent easier to inspect and reference.


============================================================
12. CIRCLES FOR HOLES
============================================================

Create a circle:

```python
circle = Part.Circle(
    App.Vector(x, y, 0),
    App.Vector(0, 0, 1),
    diameter / 2
)

circle_index = sketch.addGeometry(
    circle,
    False
)
```

Add diameter constraint:

```python
sketch.addConstraint(
    Sketcher.Constraint(
        "Diameter",
        circle_index,
        diameter
    )
)
```

For two holes with a centered plate:

```python
left_x = -width / 2 + edge_offset
right_x = width / 2 - edge_offset

left_circle = sketch.addGeometry(
    Part.Circle(
        App.Vector(left_x, 0, 0),
        App.Vector(0, 0, 1),
        hole_diameter / 2
    ),
    False
)

right_circle = sketch.addGeometry(
    Part.Circle(
        App.Vector(right_x, 0, 0),
        App.Vector(0, 0, 1),
        hole_diameter / 2
    ),
    False
)

sketch.addConstraint(
    Sketcher.Constraint(
        "Diameter",
        left_circle,
        hole_diameter
    )
)

sketch.addConstraint(
    Sketcher.Constraint(
        "Diameter",
        right_circle,
        hole_diameter
    )
)
```

For true parametric design, the relationship between Width, EdgeOffset and
hole positions should preferably be represented using Sketch constraints
or FreeCAD expressions, not only initial Python coordinates.


============================================================
13. RECOMPUTE AND INSPECT SKETCH
============================================================

Always:

```python
doc.recompute()
```

Inspect:

```python
print("Sketch:", sketch.Name)
print("Type:", sketch.TypeId)
print("Geometry count:", sketch.GeometryCount)
print("Constraint count:", len(sketch.Constraints))
print("State:", sketch.State)
```


============================================================
14. CREATE PAD
============================================================

Use the native PartDesign Pad:

```python
pad = body.newObject(
    "PartDesign::Pad",
    "Pad"
)

pad.Profile = sketch
pad.Length = thickness
pad.Midplane = False
pad.Reversed = False

doc.recompute()
```

Do NOT create a generic feature and assign Shape manually when a real Pad
is required.

DO NOT:

```python
feature = body.newObject(
    "PartDesign::Feature",
    "Pad"
)

feature.Shape = ...
```

Use:

```python
body.newObject(
    "PartDesign::Pad",
    "Pad"
)
```


============================================================
15. VALIDATE PAD
============================================================

```python
print("Pad Type:", pad.TypeId)
print("Pad State:", pad.State)
print("Pad Valid:", pad.Shape.isValid())
print("Pad Volume:", pad.Shape.Volume)
```

Do not continue if the Pad has an error.


============================================================
16. CREATE SECOND SKETCH
============================================================

Create it in the SAME Body:

```python
hole_sketch = body.newObject(
    "Sketcher::SketchObject",
    "HoleSketch"
)
```

Correct:

```text
Body
 ├── BaseSketch
 ├── Pad
 └── HoleSketch
```

Incorrect:

```text
Body
Body001
 └── HoleSketch
```


============================================================
17. ATTACH HOLE SKETCH
============================================================

Prefer robust references.

If the holes are defined from the original coordinate system:

```python
hole_sketch.AttachmentSupport = (
    xy_plane,
    [""]
)

hole_sketch.MapMode = "FlatFace"
```

If the holes must be attached to a Pad face, use the actual Pad face
support.

Do not invent face references or attachment properties.


============================================================
18. CREATE POCKET
============================================================

Create the native Pocket:

```python
pocket = body.newObject(
    "PartDesign::Pocket",
    "Pocket"
)

pocket.Profile = hole_sketch

doc.recompute()
```

For a through-all cut, inspect the available Type enumeration first:

```python
print(
    pocket.getEnumerationsOfProperty("Type")
)
```

Then select the enumeration corresponding to Through all for the running
FreeCAD version.

Do NOT blindly assume an enumeration value if the current FreeCAD version
exposes different values.

Set the type, and — when the hole sketch sits on a base plane below the solid —
the cut direction:

```python
pocket.Type = "ThroughAll"      # verified value on FreeCAD 1.1
pocket.Reversed = True          # see the direction note below
doc.recompute()
```

Direction gotcha (verified FreeCAD 1.1): a Pocket cuts along the sketch normal.
If the hole sketch is on the base Origin plane and the Pad rises on the +Z side,
the DEFAULT direction removes NO material — the Pocket is `isValid()` but the
volume does not drop. `pocket.Reversed = True` aims the cut into the solid.
Always confirm the volume actually decreased instead of trusting validity:

```python
if pocket.Shape.Volume >= pad.Shape.Volume:
    raise RuntimeError("Pocket removed no material - toggle pocket.Reversed")
```


============================================================
19. VALIDATE POCKET
============================================================

```python
print("Pocket Type:", pocket.TypeId)
print("Pocket State:", pocket.State)
print("Pocket Valid:", pocket.Shape.isValid())
print("Pocket Volume:", pocket.Shape.Volume)
```

The final Pocket must have:

```text
State = no error
Shape.isValid() = True
Shape.Volume > 0
```


============================================================
20. FINAL BODY TIP
============================================================

Set the final feature as Body Tip:

```python
body.Tip = pocket

doc.recompute()
```

Inspect:

```python
print(
    "Final Tip:",
    body.Tip.Name if body.Tip else None
)
```

Expected:

```text
Pocket
```


============================================================
21. INSPECT BODY FEATURE TREE
============================================================

```python
print("Body:", body.Name)

for obj in body.Group:
    print(
        obj.Name,
        obj.TypeId,
        obj.State
    )

print(
    "Tip:",
    body.Tip.Name if body.Tip else None
)
```

Expected holder structure:

```text
Body
BaseSketch
Pad
HoleSketch
Pocket
```

The important dependency chain is:

```text
BaseSketch
    ↓
Pad
    ↓
HoleSketch
    ↓
Pocket
```


============================================================
22. INSPECT SKETCH SUPPORT
============================================================

```python
print("Sketch:", sketch.Name)
print("AttachmentSupport:", sketch.AttachmentSupport)
print("MapMode:", sketch.MapMode)
print("State:", sketch.State)
```

If Support is invalid, repair the Sketch before creating Pad/Pocket.


============================================================
23. INSPECT SKETCH CONSTRAINTS
============================================================

```python
print(
    "Geometry:",
    sketch.GeometryCount
)

print(
    "Constraints:",
    len(sketch.Constraints)
)

for index, constraint in enumerate(
    sketch.Constraints
):
    print(index, constraint)
```


============================================================
24. PARAMETRIC DEPENDENCIES
============================================================

When dimensions are related, preserve the relationship.

Example:

```text
Width = 100
EdgeOffset = 10

LeftHoleX  = -Width / 2 + EdgeOffset
RightHoleX =  Width / 2 - EdgeOffset
```

Do NOT treat:

```text
LeftHoleX = -40
RightHoleX = +40
```

as the permanent design definition if Width is expected to change.

When Width changes from 100 to 120:

```text
LeftHoleX  = -50
RightHoleX = +50
```

The model must update through its dependency graph.


============================================================
25. EXPRESSIONS
============================================================

For larger parametric models, FreeCAD expressions can connect properties
and dimensions.

Example:

```python
pad.setExpression(
    "Length",
    "Parameters.Thickness"
)
```

For sketch constraints, use named constraints and expressions where
supported by the running FreeCAD version.

Do not rebuild the final Shape manually when a driving parameter changes.


============================================================
26. OPTIONAL PARAMETER SPREADSHEET
============================================================

For larger models, a Spreadsheet can hold driving parameters. Use a
get-or-create guard so re-running does not spawn `Parameters001` (verified
FreeCAD 1.1: `doc.getObject(name)` is `None` when absent; re-setting a cell
value/alias is safe):

```python
sheet = doc.getObject("Parameters")
if sheet is None or sheet.TypeId != "Spreadsheet::Sheet":
    sheet = doc.addObject("Spreadsheet::Sheet", "Parameters")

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
```

Then expressions can reference:

```text
Parameters.Width
Parameters.Height
Parameters.Thickness
Parameters.HoleDiameter
Parameters.EdgeOffset
```

For simple models, named Sketch constraints may be sufficient and a
Spreadsheet is not necessary.


============================================================
27. PARAMETRIC MODIFICATION TEST
============================================================

When the user expects future editing, test at least one driving parameter.

Example:

Initial:

```text
Width = 100 mm
```

Modify:

```text
Width = 120 mm
```

Then recompute:

```python
doc.recompute()
```

Validate:

```text
Width = 120
Height = 60
Thickness = 8
HoleDiameter = 8

LeftHoleX  = -50
RightHoleX = +50
```

Do NOT manually reconstruct the final Shape merely because a driving
dimension changed.


============================================================
28. FAILED API ATTEMPT RECOVERY
============================================================

If an API call fails:

1. Read the exact exception.
2. Identify the incorrect API call.
3. Compare it with this reference.
4. Remove failed temporary objects.
5. Fix the API call.
6. Recompute.
7. Retry.

DO NOT respond to failure by creating another Body.

Bad recovery:

```text
Body
Body001
Body002
Body003
Body004
```

Good recovery:

```text
Body
  ↓
failed Sketch
  ↓
remove failed Sketch
  ↓
correct Sketch
  ↓
continue
```


============================================================
29. CLEAN A FAILED NEW MODEL
============================================================

If the model is being created from scratch and the document has become
polluted by failed attempts, start clean.

Example:

```python
App.closeDocument("HolderParametric")

doc = App.newDocument(
    "HolderParametric"
)
```

Only do this when it is safe to discard the current model.

Never close or delete a user's existing model without explicit permission.


============================================================
30. COMPLETE SIMPLE PART EXAMPLE
============================================================

The following is the preferred high-level sequence:

```python
import FreeCAD as App
import Part
import Sketcher

doc = App.newDocument("HolderParametric")

width = 100.0
height = 60.0
thickness = 8.0
hole_diameter = 8.0
edge_offset = 10.0

body = doc.addObject(
    "PartDesign::Body",
    "Body"
)

# Base sketch
sketch = body.newObject(
    "Sketcher::SketchObject",
    "BaseSketch"
)

# Find XY plane
xy_plane = None

for obj in body.Origin.OriginFeatures:
    if obj.Role == "XY_Plane":
        xy_plane = obj
        break

if xy_plane is None:
    raise RuntimeError("XY plane not found")

sketch.AttachmentSupport = (
    xy_plane,
    [""]
)

sketch.MapMode = "FlatFace"

# Rectangle
x1 = -width / 2
x2 = width / 2
y1 = -height / 2
y2 = height / 2

lines = [
    Part.LineSegment(
        App.Vector(x1, y1, 0),
        App.Vector(x2, y1, 0)
    ),
    Part.LineSegment(
        App.Vector(x2, y1, 0),
        App.Vector(x2, y2, 0)
    ),
    Part.LineSegment(
        App.Vector(x2, y2, 0),
        App.Vector(x1, y2, 0)
    ),
    Part.LineSegment(
        App.Vector(x1, y2, 0),
        App.Vector(x1, y1, 0)
    )
]

for line in lines:
    sketch.addGeometry(
        line,
        False
    )

doc.recompute()

# Pad
pad = body.newObject(
    "PartDesign::Pad",
    "Pad"
)

pad.Profile = sketch
pad.Length = thickness
pad.Midplane = False
pad.Reversed = False

doc.recompute()

if not pad.Shape.isValid():
    raise RuntimeError(
        f"Pad is invalid: {pad.State}"
    )

# Hole sketch
hole_sketch = body.newObject(
    "Sketcher::SketchObject",
    "HoleSketch"
)

hole_sketch.AttachmentSupport = (
    xy_plane,
    [""]
)

hole_sketch.MapMode = "FlatFace"

left_x = -width / 2 + edge_offset
right_x = width / 2 - edge_offset

for x in (left_x, right_x):
    circle = Part.Circle(
        App.Vector(x, 0, 0),
        App.Vector(0, 0, 1),
        hole_diameter / 2
    )

    index = hole_sketch.addGeometry(
        circle,
        False
    )

    hole_sketch.addConstraint(
        Sketcher.Constraint(
            "Diameter",
            index,
            hole_diameter
        )
    )

doc.recompute()

# Pocket
pocket = body.newObject(
    "PartDesign::Pocket",
    "Pocket"
)

pocket.Profile = hole_sketch

# Inspect available values, then set Through all (do not assume the string)
print(
    "Pocket Type values:",
    pocket.getEnumerationsOfProperty("Type")
)

pocket.Type = "ThroughAll"

# Hole sketch is on the base plane; the Pad rises on +Z, so the default cut
# direction removes nothing. Reversed = True aims the cut into the solid.
pocket.Reversed = True

doc.recompute()

# Verify the cut actually removed material (valid != cut something)
if pocket.Shape.Volume >= pad.Shape.Volume:
    raise RuntimeError(
        "Pocket removed no material - toggle pocket.Reversed"
    )

# Final feature
body.Tip = pocket

doc.recompute()

print("Final tree:")

for obj in body.Group:
    print(
        obj.Name,
        obj.TypeId,
        obj.State
    )

print(
    "Final Tip:",
    body.Tip.Name
)

print(
    "Final valid:",
    body.Tip.Shape.isValid()
)

print(
    "Final volume:",
    body.Tip.Shape.Volume
)
```

IMPORTANT:

The example demonstrates the canonical structure. If a property or enum
differs in the installed FreeCAD version, inspect the actual property
enumerations instead of inventing an API call.


============================================================
31. DEFINITION OF DONE
============================================================

A parametric PartDesign model is complete only when:

[ ] One intended PartDesign Body exists for the single part.
[ ] Base sketch exists inside the Body.
[ ] Base sketch has intended geometry.
[ ] Base sketch has appropriate constraints.
[ ] Pad or other primary feature exists.
[ ] Secondary sketch exists inside the SAME Body.
[ ] Pocket or other secondary feature exists.
[ ] Body Tip is the final feature.
[ ] Recompute succeeds.
[ ] Final Shape.isValid() is True.
[ ] Final Shape.Volume is greater than zero.
[ ] Expected solid count is present.
[ ] Requested dimensions are correct.
[ ] Design relationships are preserved.
[ ] Driving dimensions can be changed.
[ ] Dependent geometry follows driving dimensions.
[ ] No failed recovery Bodies remain.
[ ] No accidental Body001/Body002/etc. remain.
[ ] No flattened Part::Feature is used as a silent fallback.
