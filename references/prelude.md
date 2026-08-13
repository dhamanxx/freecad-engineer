# The Prelude — the cookbook for constraint-driven parts

**This is the only place modelling code comes from.** There is no second set of snippets to
choose between: paste the prelude, compose the helpers, run `gate()`. Read this before building
any part.

## The rule that makes this work

**You never call `addGeometry`, `addConstraint`, `renameConstraint`, or geometry indices
yourself.** Those calls appear exactly once — inside the prelude below — and they are correct
only as whole blocks. Your job is to paste the prelude verbatim and then *compose*: call
`rect(...)`, `circle(...)`, `polyline(...)`, `pad(...)`, `pocket_through(...)`, `bind(...)`,
`gate(...)` with named values. Every helper returns the **names** of the constraints it created,
so you bind parameters by name and never by index.

If you catch yourself writing `Sketcher.Constraint('Coincident', 0, 2, 1, 1)` in your own script,
stop — you are re-deriving indices, which is where models hallucinate. Use a helper. If no helper
fits the shape, see "Adding a new helper" at the bottom; do not improvise inline.

## The prelude

Paste this at the top of every part script, unchanged. Verified end to end 2026-08-13 on
FreeCAD 1.1 via MCP against two different shapes (see "Verified against" below).

```python
# ============================ PRELUDE v1 (copy verbatim) ============================
import FreeCAD as App, Part, Sketcher

def sheet_params(doc, pairs, name="Parameters"):
    """Get-or-create the Parameters sheet and write alias/value rows.
    pairs = [("length", 100.0), ("width", 60.0), ...]"""
    sh = doc.getObject(name)
    if sh is None or sh.TypeId != "Spreadsheet::Sheet":
        sh = doc.addObject("Spreadsheet::Sheet", name)
    for r, (alias, val) in enumerate(pairs, 1):
        sh.set("A%d" % r, alias); sh.set("B%d" % r, str(val)); sh.setAlias("B%d" % r, alias)
    doc.recompute(); return sh

def new_sketch(body, name, plane):
    """Sketch attached to a stable origin plane (pass doc.XY_Plane, not a face)."""
    sk = body.newObject("Sketcher::SketchObject", name)
    sk.AttachmentSupport = [(plane, "")]; sk.MapMode = "FlatFace"; return sk

def rect(sk, length, width, prefix="plate"):
    """Rectangle centred on the origin, fully constrained.
    Returns {"length": <constraint name>, "width": <constraint name>}."""
    g = len(sk.Geometry); hx, hy = length / 2.0, width / 2.0
    sk.addGeometry(Part.LineSegment(App.Vector(-hx,-hy,0), App.Vector( hx,-hy,0)), False)
    sk.addGeometry(Part.LineSegment(App.Vector( hx,-hy,0), App.Vector( hx, hy,0)), False)
    sk.addGeometry(Part.LineSegment(App.Vector( hx, hy,0), App.Vector(-hx, hy,0)), False)
    sk.addGeometry(Part.LineSegment(App.Vector(-hx, hy,0), App.Vector(-hx,-hy,0)), False)
    for i in range(4):
        sk.addConstraint(Sketcher.Constraint('Coincident', g+i, 2, g+(i+1) % 4, 1))
    sk.addConstraint(Sketcher.Constraint('Horizontal', g+0))
    sk.addConstraint(Sketcher.Constraint('Horizontal', g+2))
    sk.addConstraint(Sketcher.Constraint('Vertical',   g+1))
    sk.addConstraint(Sketcher.Constraint('Vertical',   g+3))
    sk.addConstraint(Sketcher.Constraint('Symmetric', g+0,1, g+2,1, -1,1))
    il = sk.addConstraint(Sketcher.Constraint('DistanceX', g+0,1, g+0,2, length))
    sk.renameConstraint(il, u"%s_length" % prefix)
    iw = sk.addConstraint(Sketcher.Constraint('DistanceY', g+1,1, g+1,2, width))
    sk.renameConstraint(iw, u"%s_width" % prefix)
    return {"length": "%s_length" % prefix, "width": "%s_width" % prefix}

def rounded_rect(sk, length, width, radius, prefix="plate",
                 len_expr=None, wid_expr=None, rad_expr=None):
    """Rectangle centred on the origin with all four corners rounded, fully constrained.
    The corners are part of the PROFILE — never add them afterwards with PartDesign::Fillet
    (see common-pitfalls.md #15). Pass the three expressions to drive it from the spreadsheet."""
    import math
    g = len(sk.Geometry)
    hx, hy, r = length/2.0, width/2.0, radius
    ax, ay = hx - r, hy - r                       # arc centre offsets
    V = App.Vector; N = V(0,0,1)
    sk.addGeometry(Part.LineSegment(V(-ax,-hy,0), V( ax,-hy,0)), False)   # g+0 bottom
    sk.addGeometry(Part.LineSegment(V( hx,-ay,0), V( hx, ay,0)), False)   # g+1 right
    sk.addGeometry(Part.LineSegment(V( ax, hy,0), V(-ax, hy,0)), False)   # g+2 top
    sk.addGeometry(Part.LineSegment(V(-hx, ay,0), V(-hx,-ay,0)), False)   # g+3 left
    sk.addGeometry(Part.ArcOfCircle(Part.Circle(V( ax,-ay,0), N, r), -math.pi/2, 0), False)        # g+4 BR
    sk.addGeometry(Part.ArcOfCircle(Part.Circle(V( ax, ay,0), N, r), 0, math.pi/2), False)         # g+5 TR
    sk.addGeometry(Part.ArcOfCircle(Part.Circle(V(-ax, ay,0), N, r), math.pi/2, math.pi), False)   # g+6 TL
    sk.addGeometry(Part.ArcOfCircle(Part.Circle(V(-ax,-ay,0), N, r), math.pi, 1.5*math.pi), False) # g+7 BL
    for a, pa, b, pb in [(0,2,4,1), (4,2,1,1), (1,2,5,1), (5,2,2,1),
                         (2,2,6,1), (6,2,3,1), (3,2,7,1), (7,2,0,1)]:
        sk.addConstraint(Sketcher.Constraint('Tangent', g+a, pa, g+b, pb))   # implies coincidence
    for i in (4,5,6):
        sk.addConstraint(Sketcher.Constraint('Equal', g+i, g+i+1))
    names = {}
    for arc, sx, sy, tag in [(4,1,-1,"br"), (5,1,1,"tr"), (6,-1,1,"tl"), (7,-1,-1,"bl")]:
        ix = sk.addConstraint(Sketcher.Constraint('DistanceX', -1,1, g+arc,3, sx*ax))
        sk.renameConstraint(ix, u"%s_%s_x" % (prefix, tag)); names[tag+"_x"] = "%s_%s_x" % (prefix, tag)
        iy = sk.addConstraint(Sketcher.Constraint('DistanceY', -1,1, g+arc,3, sy*ay))
        sk.renameConstraint(iy, u"%s_%s_y" % (prefix, tag)); names[tag+"_y"] = "%s_%s_y" % (prefix, tag)
    ir = sk.addConstraint(Sketcher.Constraint('Radius', g+4, r))
    sk.renameConstraint(ir, u"%s_radius" % prefix); names["radius"] = "%s_radius" % prefix
    if len_expr and wid_expr and rad_expr:
        cx = "(%s / 2 - %s)" % (len_expr, rad_expr)
        cy = "(%s / 2 - %s)" % (wid_expr, rad_expr)
        for tag, sx, sy in [("br","","-"), ("tr","",""), ("tl","-",""), ("bl","-","-")]:
            sk.setExpression("Constraints.%s" % names[tag+"_x"], sx + cx)
            sk.setExpression("Constraints.%s" % names[tag+"_y"], sy + cy)
        sk.setExpression("Constraints.%s" % names["radius"], rad_expr)
    return names

def polyline(sk, pts, prefix="p"):
    """Closed polygon of ANY shape, fully constrained by per-vertex coordinates.
    pts = [(x0,y0), (x1,y1), ...] in order; the closing edge is added automatically.
    Returns {"x0": <name>, "y0": <name>, "x1": ...} — one bindable name per coordinate."""
    g = len(sk.Geometry); n = len(pts)
    for i in range(n):
        a, b = pts[i], pts[(i + 1) % n]
        sk.addGeometry(Part.LineSegment(App.Vector(a[0],a[1],0), App.Vector(b[0],b[1],0)), False)
    for i in range(n):
        sk.addConstraint(Sketcher.Constraint('Coincident', g+i, 2, g+(i+1) % n, 1))
    names = {}
    for i in range(n):
        ix = sk.addConstraint(Sketcher.Constraint('DistanceX', -1,1, g+i,1, pts[i][0]))
        sk.renameConstraint(ix, u"%s_x%d" % (prefix, i)); names["x%d" % i] = "%s_x%d" % (prefix, i)
        iy = sk.addConstraint(Sketcher.Constraint('DistanceY', -1,1, g+i,1, pts[i][1]))
        sk.renameConstraint(iy, u"%s_y%d" % (prefix, i)); names["y%d" % i] = "%s_y%d" % (prefix, i)
    return names

def circle(sk, x, y, r, prefix="h"):
    """Fully constrained circle. Returns {"x":…, "y":…, "r":…} constraint names."""
    sk.addGeometry(Part.Circle(App.Vector(x,y,0), App.Vector(0,0,1), r), False)
    g = len(sk.Geometry) - 1
    ix = sk.addConstraint(Sketcher.Constraint('DistanceX', -1,1, g,3, x)); sk.renameConstraint(ix, u"%s_x" % prefix)
    iy = sk.addConstraint(Sketcher.Constraint('DistanceY', -1,1, g,3, y)); sk.renameConstraint(iy, u"%s_y" % prefix)
    ir = sk.addConstraint(Sketcher.Constraint('Radius', g, r));            sk.renameConstraint(ir, u"%s_r" % prefix)
    return {"x": "%s_x" % prefix, "y": "%s_y" % prefix, "r": "%s_r" % prefix}

def bind(sk, cname, expr):
    """Drive a named constraint from the spreadsheet: bind(sk, n["r"], "Parameters.hole_d / 2")"""
    sk.setExpression("Constraints.%s" % cname, expr)

def pad(body, sk, name, expr):
    p = body.newObject("PartDesign::Pad", name); p.Profile = sk
    p.setExpression("Length", expr); body.Document.recompute(); return p

def pocket_through(body, sk, name):
    """Through-hole pocket. Reversed=True because the sketch sits on the base plane and the
    default cut direction points away from the solid (removes nothing) — see pitfall #8."""
    p = body.newObject("PartDesign::Pocket", name); p.Profile = sk
    p.Type = "ThroughAll"; p.Reversed = True; body.Document.recompute(); return p

def horizontal_edges(feature, outer_only=True, tol=1e-6):
    """Names of edges lying entirely in the solid's top or bottom face plane.
    outer_only drops the bore edges, keeping the outer perimeter. These are the ONLY
    edges that survive a parameter change — see common-pitfalls.md #15."""
    import math
    shp = feature.Shape
    zs = [v.Point.z for v in shp.Vertexes]
    zmin, zmax = min(zs), max(zs)
    cands = []
    for i, e in enumerate(shp.Edges, 1):
        ez = [v.Point.z for v in e.Vertexes]
        if not ez: continue
        if all(abs(z - zmin) < tol for z in ez) or all(abs(z - zmax) < tol for z in ez):
            m = e.valueAt((e.FirstParameter + e.LastParameter) / 2.0)
            cands.append(("Edge%d" % i, math.hypot(m.x, m.y)))
    if not outer_only:
        return [n for n, _ in cands]
    bb = shp.BoundBox
    cut = 0.25 * min(bb.XLength, bb.YLength)      # bore edges sit well inside this
    return [n for n, r in cands if r > cut]

def chamfer_edges(body, feature, edge_names, size_expr, name="Chamfer"):
    """Chamfer the given edges, size driven by the spreadsheet. Raises instead of leaving
    a silently broken feature behind. Pass horizontal_edges(feature) — never vertical ones."""
    if not edge_names: raise RuntimeError("chamfer_edges: no edges selected")
    ch = body.newObject("PartDesign::Chamfer", name)
    ch.Base = (feature, edge_names)
    ch.setExpression("Size", size_expr)
    body.Document.recompute()
    if not ch.isValid() or (ch.State and "Invalid" in ch.State):
        raise RuntimeError("chamfer failed: State=%s valid=%s" % (ch.State, ch.isValid()))
    return ch

def gate(doc, body, driver=None, expected_volume=None, tol=0.5):
    """Hard acceptance check. Returns [] on success, list of reasons on failure.
    driver = an alias in Parameters; the gate perturbs it, proves the shape follows, restores it."""
    fail = []
    sh = doc.getObject("Parameters")
    if sh is None: fail.append("Parameters sheet missing")
    for o in doc.Objects:
        if o.State and "Touched" in o.State: fail.append("not recomputed: " + o.Name)
        if hasattr(o, "isValid") and not o.isValid(): fail.append("invalid: " + o.Name)
        if o.TypeId == "Sketcher::SketchObject":
            if not o.FullyConstrained: fail.append("UNCONSTRAINED: " + o.Name)
            if not o.ExpressionEngine: fail.append("not bound to Parameters: " + o.Name)
    if expected_volume is not None and abs(body.Shape.Volume - expected_volume) > tol:
        fail.append("volume %.3f != expected %.3f" % (body.Shape.Volume, expected_volume))
    if sh is not None and driver:
        cell = sh.getCellFromAlias(driver)
        if not cell:
            fail.append("driver alias '%s' not in Parameters" % driver)
        else:
            def sig():
                bb = body.Shape.BoundBox
                return (round(body.Shape.Volume,4), round(bb.XLength,4),
                        round(bb.YLength,4), round(bb.ZLength,4))
            old = float(sh.get(driver)); s0 = sig()
            sh.set(cell, str(old + 5.0)); doc.recompute(); s1 = sig()
            sh.set(cell, str(old));       doc.recompute(); s2 = sig()
            if s1 == s0: fail.append("NOT PARAMETRIC: '%s' did not change the shape" % driver)
            if s2 != s0: fail.append("restore failed")
    return fail

def inspect_body(body, label=""):
    """Print the real state of a body. Never trust a tool's OK without this."""
    import os
    sh = body.Shape; bb = sh.BoundBox
    print("%-10s volume %12.3f | bbox %.2f x %.2f x %.2f | solids %d | valid %s"
          % (label, sh.Volume, bb.XLength, bb.YLength, bb.ZLength, len(sh.Solids), sh.isValid()))
    return {"volume": sh.Volume, "bbox": (bb.XLength, bb.YLength, bb.ZLength),
            "solids": len(sh.Solids), "valid": sh.isValid()}

def export_part(body, out_dir, basename, step=True, stl=True):
    """Export STEP/STL/FCStd and CONFIRM each file exists and is non-empty on disk.
    Only call after gate() returned []. Creates out_dir (including parents) if needed."""
    import os
    if not os.path.isdir(out_dir): os.makedirs(out_dir)
    written = {}
    if step:
        p = os.path.join(out_dir, basename + ".step"); body.Shape.exportStep(p); written["step"] = p
    if stl:
        p = os.path.join(out_dir, basename + ".stl");  body.Shape.exportStl(p);  written["stl"] = p
    p = os.path.join(out_dir, basename + ".FCStd"); body.Document.saveAs(p); written["FCStd"] = p
    missing = [k for k, v in written.items() if not (os.path.exists(v) and os.path.getsize(v) > 0)]
    if missing: raise RuntimeError("export produced no file for: %s" % ", ".join(missing))
    for k, v in sorted(written.items()):
        print("exported %-6s %s (%d bytes)" % (k, v, os.path.getsize(v)))
    return written
# ============================== END PRELUDE ==============================
```

## Cookbook: composing a part

Every part has the same five moves. Only the middle one changes.

1. `doc` + `sheet_params(...)` — declare every driving dimension as an alias
2. `body` + `new_sketch(...)` — sketch on `doc.XY_Plane`
3. **shape**: `rect(...)` / `polyline(...)` / `circle(...)`, then `bind(...)` each returned name
4. `pad(...)`, then a `new_sketch` + `circle` + `pocket_through(...)` per hole
5. `gate(...)` — and `PASS` or the job is not done

Then, and only after `gate()` returned `[]`: `inspect_body(body)` to report real numbers, and
`export_part(body, out_dir, basename)` to write STEP/STL/FCStd and confirm the files exist.

Starting a document is plain FreeCAD, no helper needed:

```python
import FreeCAD as App
DOC = "MyPart"
if DOC in [d.Name for d in App.listDocuments().values()]:
    App.closeDocument(DOC)          # start clean; do not build on a polluted document
doc = App.newDocument(DOC)
```

### Example A — plate with N holes

Verified: L=100, W=60, T=8, two Ø8 holes → `GATE: PASS`, volume 47195.752, bbox 100×60×8.
Change `HOLES` to four rows and nothing else needs touching.

```python
L, W, T, HOLE_D, EDGE = 100.0, 60.0, 8.0, 8.0, 10.0
HOLES = [(-40.0, 0.0), (40.0, 0.0)]          # add rows for more holes

pairs = [("length", L), ("width", W), ("thickness", T), ("hole_d", HOLE_D), ("edge_off", EDGE)]
for i, (x, y) in enumerate(HOLES, 1): pairs += [("h%d_x" % i, x), ("h%d_y" % i, y)]
sheet = sheet_params(doc, pairs)

body = doc.addObject("PartDesign::Body", "Body"); doc.recompute()

sk = new_sketch(body, "BaseSketch", doc.XY_Plane)
c = rect(sk, L, W, "plate")
bind(sk, c["length"], "Parameters.length")
bind(sk, c["width"],  "Parameters.width")
doc.recompute()
pad(body, sk, "BasePad", "Parameters.thickness")

for i, (hx, hy) in enumerate(HOLES, 1):
    hs = new_sketch(body, "HoleSketch%d" % i, doc.XY_Plane)
    n = circle(hs, hx, hy, HOLE_D/2.0, "h")
    bind(hs, n["x"], "Parameters.h%d_x" % i)
    bind(hs, n["y"], "Parameters.h%d_y" % i)
    bind(hs, n["r"], "Parameters.hole_d / 2")
    doc.recompute()
    pocket_through(body, hs, "Hole%d" % i)

import math
exp = L*W*T - len(HOLES)*math.pi*(HOLE_D/2.0)**2*T
f = gate(doc, body, driver="length", expected_volume=exp)
print("GATE:", ("FAIL: " + "; ".join(f)) if f else "PASS")
```

### Example B — any polygonal profile (here an L-bracket) with N holes

Same five moves; only step 3 swaps `rect` for `polyline`. Verified: 6-vertex L-profile,
4 holes Ø6, T=6 → volume 13721.416, all five sketches `FullyConstrained=True`.

```python
PTS   = [(0,0), (80,0), (80,20), (20,20), (20,60), (0,60)]   # any closed polygon
HOLES = [(10,10), (70,10), (10,50), (55,10)]
T     = 6.0

pairs = [("thickness", T), ("hole_d", 6.0)]
for i, (x, y) in enumerate(PTS,   0): pairs += [("px%d" % i, x), ("py%d" % i, y)]
for i, (x, y) in enumerate(HOLES, 1): pairs += [("h%d_x" % i, x), ("h%d_y" % i, y)]
sheet = sheet_params(doc, pairs)

body = doc.addObject("PartDesign::Body", "Body"); doc.recompute()

sk = new_sketch(body, "Profile", doc.XY_Plane)
n = polyline(sk, PTS, "p")
for i in range(len(PTS)):
    bind(sk, n["x%d" % i], "Parameters.px%d" % i)
    bind(sk, n["y%d" % i], "Parameters.py%d" % i)
doc.recompute()
pad(body, sk, "BasePad", "Parameters.thickness")
# ... holes exactly as in Example A, then gate(doc, body, driver="px1", ...)
```

### Example C — a round part (washer): a circle as the *profile*, not just as a hole

`circle()` is not only for holes — pad it and you get any disc-shaped part. Verified: Ø30 × 5 mm
washer with a Ø10 bore → `GATE: PASS`, volume 3141.593 (exact), both sketches
`FullyConstrained=True`; changing `outer_d`/`inner_d`/`thickness` to 40/16/8 in the spreadsheet
rebuilt it to 8444.601, and restoring them returned it to 3141.593.

```python
OUTER_D, INNER_D, T = 30.0, 10.0, 5.0
sheet = sheet_params(doc, [("outer_d", OUTER_D), ("inner_d", INNER_D), ("thickness", T)])
body = doc.addObject("PartDesign::Body", "Body"); doc.recompute()

sk = new_sketch(body, "OuterSketch", doc.XY_Plane)
o = circle(sk, 0.0, 0.0, OUTER_D/2.0, "outer")
bind(sk, o["x"], "0"); bind(sk, o["y"], "0")          # see note below
bind(sk, o["r"], "Parameters.outer_d / 2")
doc.recompute()
pad(body, sk, "BasePad", "Parameters.thickness")

hs = new_sketch(body, "HoleSketch", doc.XY_Plane)
h = circle(hs, 0.0, 0.0, INNER_D/2.0, "hole")
bind(hs, h["x"], "0"); bind(hs, h["y"], "0")
bind(hs, h["r"], "Parameters.inner_d / 2")
doc.recompute()
pocket_through(body, hs, "Hole")

import math
exp = math.pi * ((OUTER_D/2.0)**2 - (INNER_D/2.0)**2) * T
f = gate(doc, body, driver="outer_d", expected_volume=exp)
```

**Bind fixed-at-origin coordinates to the literal `"0"`.** `gate()` requires every sketch to carry
at least one expression, so a sketch whose position is genuinely fixed (a circle centred on the
origin) would otherwise fail with `not bound to Parameters`. Writing `bind(sk, o["x"], "0")` states
"this is deliberately at zero" rather than leaving it as an unexplained loose number.

### Example D — plate with rounded corners

Rounded corners belong in the **profile**, not in a `PartDesign::Fillet` added afterwards — edge
references break on the next parameter change (`common-pitfalls.md` #15). `rounded_rect()` takes
the same place in the recipe as `rect()`, binds itself from the three expressions you pass, and the
radius stays live.

Verified: 100 × 60 × 8, R10 corners, centred Ø10 hole → `GATE: PASS`, volume 46684.956 (exact),
sketch `FullyConstrained=True` with 8 geometries and 20 constraints; driving `fillet_r` to
5 / 20 / 10 gave 47200.000 / 44624.778 / 46684.956, each exact.

```python
L, W, T, HD, R = 100.0, 60.0, 8.0, 10.0, 10.0
sheet = sheet_params(doc, [("length",L), ("width",W), ("thickness",T),
                           ("hole_d",HD), ("fillet_r",R)])
body = doc.addObject("PartDesign::Body", "Body"); doc.recompute()

sk = new_sketch(body, "BaseSketch", doc.XY_Plane)
rounded_rect(sk, L, W, R, "plate",
             "Parameters.length", "Parameters.width", "Parameters.fillet_r")
doc.recompute()
pad(body, sk, "BasePad", "Parameters.thickness")
# ... hole and gate exactly as in Example C

import math
exp = (L*W - 4*R*R*(1 - math.pi/4))*T - math.pi*(HD/2.0)**2*T
f = gate(doc, body, driver="fillet_r", expected_volume=exp)
```

### Example E — breaking the top and bottom edges with a chamfer

A chamfer on the top/bottom faces cannot live in the profile — it is genuinely a 3D operation. It
is also the **only** fillet/chamfer selection that survives editing, so it gets its own helper
pair. Never select vertical corner edges this way (`common-pitfalls.md` #15); round those with
`rounded_rect()` instead.

Verified on the Example D plate with a 1 mm chamfer: `GATE: PASS`, volume 46384.218, removed
material 300.737 mm³ against an analytic 300.737. Eight consecutive edits — `chamfer` 1→2,
`fillet_r` 10→15, `hole_d` 10→20, `thickness` 8→12 and all the way back — recomputed cleanly and
returned exactly 46384.218.

```python
# ... rounded_rect + pad + hole exactly as in Example D, keeping the Pocket as `pk`
sheet = sheet_params(doc, [..., ("chamfer", 1.0)])

edges = horizontal_edges(pk, outer_only=True)          # top+bottom perimeter, skips the bore
ch = chamfer_edges(body, pk, edges, "Parameters.chamfer", "EdgeChamfer")

f = gate(doc, body, driver="length")                   # driver MUST be a base dimension
```

Pass `outer_only=False` to break the bore edges too. `gate()` here is not optional politeness: a
broken chamfer keeps `body.Shape` serving the previous shape, so the volume and `isValid()` both
still look right. Only the driver self-test notices.

## Making a dimension follow another one

A spreadsheet cell may hold a formula referencing other aliases (verified). To keep a hole 10 mm
from the left edge however `length` changes, put this in its `h1_x` cell instead of a number —
in the GUI, or `sheet.set(sheet.getCellFromAlias("h1_x"), "=-length / 2 + edge_off")`:

    =-length / 2 + edge_off

This is how you express design intent ("10 mm from the edge") rather than a frozen coordinate.

## Adding a new helper

Need an arc, slot, or fillet the prelude does not cover? Do **not** improvise it inline in a part
script. Instead:

1. Introspect the live API first — `print(obj.PropertiesList)`, `print([c for c in dir(Sketcher.Constraint)])`.
2. Write the helper as a small standalone script and run it on a throwaway document.
3. Confirm `sk.FullyConstrained is True` and `sk.solve() == 0` before using it for real.
4. Only then add it to this prelude, with the shape and numbers you verified it against.

The prelude is trusted precisely because every line in it has been executed and checked. Anything
you add without doing that breaks the guarantee for every future part.

## Verified against

- 2026-08-13, FreeCAD 1.1 via `freecad-mcp`, all helpers exercised end to end.
- Plate 100×60×8, two Ø8 holes → `GATE: PASS`, volume 47195.752 (exact), bbox 100×60×8.
- L-bracket, 6-vertex profile, four Ø6 holes, T=6 → volume 13721.416 (exact), 5/5 sketches
  `FullyConstrained=True`.
- Washer Ø30 × 5 with a Ø10 bore → volume 3141.593 (exact); editing `outer_d`/`inner_d`/`thickness`
  to 40/16/8 in the spreadsheet rebuilt it to 8444.601 and restoring them returned 3141.593.
- Plate 100 × 60 × 8 with R10 corners and a centred Ø10 hole → volume 46684.956 (exact), sketch
  8 geometries / 20 constraints / `FullyConstrained=True`; `fillet_r` driven to 5 / 20 / 10 gave
  47200.000 / 44624.778 / 46684.956, each exact.
- Same plate with a 1 mm chamfer on the top and bottom perimeter → `GATE: PASS`, volume 46384.218,
  removed material 300.737 mm³ against an analytic 300.737. Eight consecutive parameter edits
  (`chamfer`, `fillet_r`, `hole_d`, `thickness`, and back) recomputed cleanly and returned exactly
  46384.218.
- Plate re-run with 2, 4 and 6 holes — `GATE: PASS` each time, every sketch constrained.
- The prelude was loaded by parsing this file between its `PRELUDE v1` / `END PRELUDE` markers, so
  the block above is executable exactly as written; all 11 helpers resolve.
- `gate()` `driver=` self-test exercised with `px1`, `thickness`, `hole_d` (all PASS) and a
  nonexistent alias (correctly reported as failure).
