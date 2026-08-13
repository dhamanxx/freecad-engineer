# Common Pitfalls (Anti-Patterns)

> **CANDIDATE CODE WARNING**
> Every code sample in this file is a **candidate**: it is the expected shape of the FreeCAD 1.1+ Python API and `neka-nat/freecad-mcp` calls, but it has **not yet been confirmed against a live FreeCAD install**. Treat property names, method names, and call shapes as best-guess until confirmed in the target FreeCAD version. Candidate status is intended, not a defect.

Open this file **on error**. Each entry is a mistake small local models make often, shown as wrong (❌) vs. right (✅), with one line explaining why it matters. Fix the specific line that's wrong, then re-run.

Scope: only the anti-patterns below (Part Design solid modeling + MCP usage). No CAM, assemblies, FEM, or profile-related pitfalls.

---

## 1. Forgotten recompute

Mutating a feature or property and then reading `.Shape` (or `.Shape.Volume`, `.Shape.BoundBox`, …) without recomputing first. FreeCAD's document graph is lazy — the shape is stale until you ask it to update.

**❌ Wrong**
```python
pad.Length = 30.0
print(pad.Shape.Volume)  # stale — still reflects the old Length
```

**✅ Right**
```python
pad.Length = 30.0
doc.recompute()
print(pad.Shape.Volume)  # reflects the new Length
```

**Why**: property assignment only schedules a recompute (marks the object "touched"); it does not execute it. Reading `.Shape` before `doc.recompute()` returns cached, outdated geometry.

---

## 2. App vs Gui objects

Confusing the document object (`App::...`, headless, scriptable) with its view/selection counterpart (`Gui::...`, only exists when a GUI is running), or writing scripted logic that depends on interactive GUI selection.

**❌ Wrong**
```python
sel = Gui.Selection.getSelection()[0]   # assumes a live GUI selection exists
pocket.Profile = sel
```

**✅ Right**
```python
holeSk = doc.getObject("HoleSketch")    # look up the App document object directly
pocket.Profile = holeSk
```

**Why**: `neka-nat/freecad-mcp` scripts typically run headless or non-interactively — there is no guaranteed user selection. Always resolve objects from the document (`doc.getObject(...)` / `App.ActiveDocument`) rather than `Gui.Selection`.

---

## 3. Part vs PartDesign module confusion

Mixing `Part::` workbench primitives (standalone, non-parametric solids like `Part::Box`) into a `PartDesign::Body` feature tree, or calling `PartDesign::Pad`/`Pocket` on a sketch that isn't inside a body. The two modules have incompatible feature models.

**❌ Wrong**
```python
box = doc.addObject("Part::Box", "Box")   # standalone Part primitive
body.addObject(box)                       # PartDesign body expects a base feature, not a Part primitive
```

**✅ Right**
```python
pad = body.newObject("PartDesign::Pad", "BasePad")
pad.Profile = sk          # sk is a Sketcher::SketchObject that lives inside `body`
pad.Length = 20.0
```

**Why**: `PartDesign::Body` builds solids through a chain of parametric features (Pad, Pocket, …) each consuming the previous feature's solid; `Part::` primitives are not features in that chain and will not recompute or fuse correctly if force-added to a body.

---

## 4. Sketch attachment/support

Setting `MapMode` on a sketch before its `AttachmentSupport` is set (or leaving `AttachmentSupport` unset). Attachment resolves the support reference first; `MapMode` only says how to map onto it.

**❌ Wrong**
```python
holeSk.MapMode = "FlatFace"
holeSk.AttachmentSupport = [(pad, ["Face6"])]   # support set after MapMode
```

**✅ Right**
```python
holeSk.AttachmentSupport = [(pad, ["Face6"])]   # support set first
holeSk.MapMode = "FlatFace"                     # then the mapping mode
```

**Why**: `MapMode` is evaluated against whatever `AttachmentSupport` currently holds; setting it first (or against an empty support) leaves the sketch unattached or attached to the wrong reference, which only surfaces later as a confusing recompute error. This is the exact ordering baked into `new_sketch()` in `references/prelude.md` — use that helper rather than attaching sketches by hand.

---

## 5. Fragile face/edge index references

Referencing sub-elements by their numeric name (`Face6`, `Edge3`, `Vertex2`) and assuming that index stays stable. Face/edge numbering is reassigned whenever upstream geometry changes (new fillet, resized pad, reordered sketch geometry, …).

**❌ Wrong**
```python
# breaks silently after the pad's dimensions change and faces get renumbered
holeSk.AttachmentSupport = [(pad, ["Face6"])]
```

**✅ Right**
```python
# prefer a stable reference: a datum plane, or named/sketch geometry
datum = body.newObject("PartDesign::Plane", "TopDatum")
datum.AttachmentSupport = [(pad, ["Face6"])]   # candidate: resolve the correct face once, at creation time
datum.MapMode = "FlatFace"
doc.recompute()
holeSk.AttachmentSupport = [(datum, "")]
holeSk.MapMode = "FlatFace"
```

**Why**: numeric face/edge indices are a snapshot of current topology, not a durable identifier — the same script re-run after an edit can silently attach to the wrong face. Datums, named geometry, or sketch-based references survive topology changes; raw indices don't.

---

## 6. Not checking validity

Assuming that the absence of a raised exception means the operation succeeded, or treating `doc.recompute()`'s return value as a failure/error count. It isn't — it's the count of objects recomputed (`gate()` in `references/prelude.md` reads `State`/`isValid()` instead, which is the correct source). A normal, fully successful recompute still returns a positive number; validity must be read from object `State`/`isValid()`, not from that count.

**❌ Wrong**
```python
failures = doc.recompute()
if failures or not pad.isValid() or pad.State:
    raise RuntimeError(f"recompute failed (failures={failures}, State={pad.State})")
export(pad, "part.step")
```

**✅ Right**
```python
n_recomputed = doc.recompute()  # count of objects recomputed, NOT a failure/error count

errors = [o.Name for o in doc.Objects if o.State and "Error" in o.State]
invalid = [o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()]
if errors or invalid:
    raise RuntimeError(f"recompute check failed: errors={errors}, invalid={invalid}")
export(pad, "part.step")
```

**Why**: FreeCAD reports failed recomputes and invalid shapes through object `State`/`isValid()`, not through the recompute return value and not through exceptions — checking `doc.recompute()`'s count as if it were an error flag raises spuriously on every successful recompute, and code that skips the `State`/`isValid()` check will sail past a broken model and export garbage.

---

## 7. "MCP returned OK" ≠ model correct

Trusting an MCP tool call's success/`ok` response as proof the model is geometrically correct, instead of inspecting the actual document state (`Shape.Volume`, `isValid()`, recompute failures) afterward.

**❌ Wrong**
```python
result = mcp_call("execute_code", {"code": pocket_script})
assert result["success"]   # tool ran without error — treated as "the hole exists"
```

**✅ Right**
```python
result = mcp_call("execute_code", {"code": pocket_script})
assert result["success"]
doc.recompute()
assert pocket.isValid()
assert pocket.Shape.Volume < pad.Shape.Volume  # material was actually removed
```

**Why**: an MCP tool call can succeed at the transport/execution level (code ran, no Python exception) while producing a no-op or wrong result inside FreeCAD — e.g. a pocket with zero depth, or a cut on the wrong body. Success at the tool layer is not evidence of correctness at the model layer; always verify the resulting geometry.

---

## Live-observed failures

Real failures encountered during the golden-path live run (actual FreeCAD execution, not candidate code) must be appended below this heading as they are found, each in the same title + ❌ + ✅ + why format used above — do not edit the seed anti-patterns above to do this; add new entries here instead.

### #8 — `Pocket ThroughAll` from the base plane cuts the wrong way (valid but removes nothing)

*Observed 2026-08-11, FreeCAD 1.1, golden-path run.* The hole sketch was attached to `doc.XY_Plane` and the pad rose on the +Z side. A `ThroughAll` pocket in the default direction was `isValid() == True` but removed **zero** material — the volume stayed 48000 instead of dropping to 44858.41.

❌ Wrong — trust that a valid ThroughAll pocket cut something:
```python
pocket.Type = "ThroughAll"
doc.recompute()
# pocket.isValid() is True, so assume the hole is there -> WRONG, volume unchanged
```

✅ Right — aim the cut into the material and confirm the volume dropped:
```python
pocket.Type = "ThroughAll"
pocket.Reversed = True          # sketch on base plane, material on +Z side -> reverse
doc.recompute()
assert body.Shape.Volume < 48000.0   # verify material was actually removed
```

**Why**: a pocket cuts along the sketch normal; when the sketch sits on the base plane below the solid, the default direction points away from the material, so the operation is geometrically valid but a no-op. `isValid()` does not catch this — only the volume delta does. Ties into pitfall #7 ("MCP OK ≠ model correct") and pitfall #6 (check the result, not the return). If the hole sketch is instead on the solid's top face, `Reversed` is usually not needed — so always verify the volume delta rather than hard-coding `Reversed`.

### #9 — Fragile face reference (`Face6`) vs. stable datum for the hole sketch

*Confirmed 2026-08-11.* The hole sketch was originally attached to `(pad, ["Face6"])`. Attaching to the base datum plane instead proved both simpler and robust.

❌ Wrong — attach the hole sketch to a generated face by index:
```python
holeSk.AttachmentSupport = [(pad, ["Face6"])]   # which face is "Face6"? breaks on edits
```

✅ Right — attach to the origin datum plane (stable across edits):
```python
holeSk.AttachmentSupport = [(doc.XY_Plane, "")]
holeSk.MapMode = "FlatFace"
```

**Why**: generated face numbering (`Face6`, `Edge3`, …) is not stable — adding an upstream feature can renumber faces, silently moving or breaking the sketch attachment. The origin planes (`XY_Plane`, `XZ_Plane`, `YZ_Plane`) are permanent, named references. This is the live-run instance of seed pitfall #5.

### #10 — Hallucinated FreeCAD API (a small model inventing types/properties/methods)

*Observed in a real Pi Agent session with a small local model.* The model wrote a stream of
plausible-looking but nonexistent FreeCAD API instead of copying the recipes, and burned several
turns on the resulting errors. The exact hallucinations and their fixes:

❌ Wrong (every one raised `AttributeError` or `is not a document object type`):
```python
body.Obj.Placement = ...                              # no .Obj
doc.addObject("PartDesign::Sketch", "Sketch")         # not a type
doc.addObject("PartDesign::GroundPlane", "GP")        # not a type
sketch.Map = (gp, "Face3")                            # no .Map
sketch.MapReversed = False                            # no such property
body.AddObject(sketch)                                # it's lowercase addObject
rect = sketch.addGeometry(App.Shape.makePolygon([...]))  # not how sketch geometry works
sketch.addConstraint(Sketcher.Constraint('Aligned', ...))# 'Aligned' is not a constraint type
```

✅ Right (all verified, FreeCAD 1.1 — this is what `new_sketch()` in `prelude.md` does for you):
```python
body = doc.addObject("PartDesign::Body", "Body")
sk = body.newObject("Sketcher::SketchObject", "BaseSketch")
sk.AttachmentSupport = [(doc.XY_Plane, "")]
sk.MapMode = "FlatFace"
sk.addGeometry(Part.LineSegment(App.Vector(-60,-30,0), App.Vector(60,-30,0)), False)  # one edge at a time
```

**Why**: FreeCAD's API is idiosyncratic and under-represented in a small model's training, so the
model fills gaps by inventing names that "sound right". Having the correct recipes in context is
**not enough** — the model must be told to copy them verbatim and to never write an API call it has
not seen. When unsure of a name, introspect the live object instead of guessing (see #11). Ties
into pitfall #4 (source before MapMode) and the "Never invent these" table in `SKILL.md`.

### #11 — Introspect before guessing — and get the filter right

When you are not 100% sure a property/method exists, ask the live object instead of inventing a
name. But get the idiom exactly right — a small model in a real session wrote a filter that
silently returned nothing:

❌ Wrong — `startswith('')` is ALWAYS true, so `not ...` is always false → empty list, no info:
```python
methods = [m for m in dir(body) if not m.startswith('')]   # returns []  (underscore was dropped)
```

✅ Right — the exact one-liners to copy:
```python
print(obj.PropertiesList)                                   # real property names
print([m for m in dir(obj) if not m.startswith("_")])       # real methods (note the underscore)
```

**Why**: `''` is a prefix of every string, so `startswith('')` never filters anything and its
negation filters everything. The intended filter drops **dunder/private** names via `"_"`. If
introspection returns an empty or absurd list, suspect the filter before concluding the object has
no API.

### #12 — A red marker on a sketch in the tree is NOT an error

*Observed 2026-08-13, FreeCAD 1.1, Qwen3.6-35B-A3B via Pi Agent.* A finished model showed a red
overlay on all three sketches in the tree. Every error check came back clean:

```
BaseSketch  | State: ['Up-to-date'] | valid: True | getStatusString(): Valid
HoleSketch1 | State: ['Up-to-date'] | valid: True | getStatusString(): Valid
```

The actual cause was visible only in a property none of the checks read:

```
BaseSketch  geo:4 constr:0 solve:0 fully:False     <- zero constraints
```

The marker means **the sketch is not fully constrained**. The model is geometrically correct and
recomputes cleanly, but the geometry is frozen coordinates — open it in the GUI and nothing can be
dragged or driven. Do not go hunting for a recompute failure; there isn't one.

**Why**: `State`, `isValid()`, `getStatusString()`, volume and bounding box all pass on an
under-constrained sketch, so every validation in this skill used to sail straight past it. Check
`sk.FullyConstrained` explicitly — `gate()` in `prelude.md` does. Fix it by building geometry with
the prelude's helpers, which constrain as they draw.

### #13 — Python variables at the top of a script are not parameters

*Same session.* The agent produced a correct plate, then reported: *"the model is fully parametric
— the dimensions (L, W, T, HOLE_SPACING) are defined in the script."* They were plain Python
floats. The document contained no spreadsheet at all:

```
Parameters sheet: None
BasePad expressions: []
```

❌ Wrong — a value you can only change by re-running the script:
```python
T = 8.0
pad.Length = T
```

✅ Right — a value the user can change in the GUI, which the model then follows:
```python
sheet.set("B3", "8.0"); sheet.setAlias("B3", "thickness")
pad.setExpression("Length", "Parameters.thickness")
```

**Why**: the whole point of a parametric model is that *the user* edits a dimension afterwards
without an agent. A script variable is a seed value; it disappears the moment the script ends.
This one is easy to fake convincingly, so it must be *proved*, never asserted: change a
spreadsheet value, recompute, confirm the geometry moved, change it back — that is exactly what
`gate(..., driver="length")` does. Ties into pitfall #7 (a success message is not evidence).

### #14 — Dropping the spreadsheet when the template does not fit

*Same session, root cause of #13.* The canonical recipe was a one-hole plate template; the task
needed two holes. Unable to "copy verbatim and change only the numbers", the model improvised —
and what it silently dropped were the two blocks whose absence nothing detects: the
`Spreadsheet::Sheet` creation and `pad.setExpression(...)`. Geometry, volume, bounding box and
every error check stayed perfect.

**Why**: a model under pressure keeps whatever is load-bearing for the visible result and discards
the rest. If the parametric wiring is decorative — a spreadsheet that drives only one of four
dimensions — it is the first thing to go, and no check notices. Two defences, both now in place:
make the template cover the general case so improvisation is never required (`prelude.md`), and
make the parametric wiring load-bearing by gating on it (`gate()` fails when `Parameters` is
missing or a sketch has no `ExpressionEngine`).

### #15 — Fillet/chamfer on VERTICAL corner edges silently freezes the model

*Measured 2026-08-13, FreeCAD 1.1, all four combinations tested on the same plate.* Whether a
`PartDesign::Fillet`/`Chamfer` survives editing depends entirely on **which edges you select**:

| Selection | After changing `length` / `width` |
|---|---|
| 4 vertical corner edges, `Fillet` | `['Touched', 'Invalid']` — dead on every change |
| 4 vertical corner edges, `Chamfer` | `['Touched', 'Invalid']` — dead on every change |
| horizontal top/bottom edges, `Fillet` | `['Up-to-date']` — survived a 10-edit stress test |
| horizontal top/bottom edges, `Chamfer` | `['Up-to-date']` — survived a 10-edit stress test |
| `UseAllEdges = True`, `Chamfer` | `['Up-to-date']` — stores no edge names at all |

The vertical-edge failure is **silent and total**. It builds perfectly the first time — right
shape, exact volume, `isValid() == True` — and then:

```
fl.Base  ->  Hole ['?Edge1', '?Edge2', '?Edge5', '?Edge8']    <- '?' = unresolved reference
after ANY dimension change:
  fl.State           -> ['Touched', 'Invalid']
  body.Shape.Volume  -> 46684.956    (the OLD value, unchanged)
  body.isValid()     -> True         (still!)
```

Once the feature is `Invalid`, `body.Shape` keeps serving the last good shape, so the body's volume
and validity still look right while the model no longer responds to its own parameters.
`doc.recompute(None, True)` does not help.

❌ Wrong — rounding corners as a 3D feature:
```python
fl.Base = (pk, vertical_corner_edges(pk))      # dies on the next parameter change
```

❌ Also wrong — `sk.fillet()` on an already-constrained rectangle: it *consumes* constraints.
Verified: a `rect()` sketch went from 11 constraints to 10, the named `plate_length` disappeared
entirely, and `FullyConstrained` dropped to `False` — the spreadsheet binding was destroyed.

✅ Right — corners belong in the profile, where they are ordinary constrained geometry:
```python
rounded_rect(sk, L, W, R, "plate",
             "Parameters.length", "Parameters.width", "Parameters.fillet_r")
```

✅ Right — a top/bottom chamfer genuinely cannot live in the profile, so use the one selection that
holds, and always gate it:
```python
ch = chamfer_edges(body, pk, horizontal_edges(pk), "Parameters.chamfer")
f  = gate(doc, body, driver="length")          # the ONLY thing that catches a frozen feature
```

**Why**: this is pitfall #9 (`Face6` is not a stable reference) in its edge form — generated edge
names are positional and re-derived on every recompute. Rounding a vertical corner edge *removes
that edge from the silhouette* and re-splits the adjacent faces, so the stored name no longer maps
to anything; a horizontal edge keeps its topological role and survives. Do not read this as "these
selections are safe and those are not" and skip verification — the mapping is a FreeCAD internal
you cannot predict from a script. Gate every build with a `driver` that moves a base dimension.

One caveat from the same run: `UseAllEdges = True` with `Fillet` failed at *build* time
(`['Touched','Invalid']` immediately) because R10 exceeds half of an 8 mm plate's thickness. That
is an ordinary geometry error, not a naming one — check the radius against the material first.

### #16 — A bounding box on a curved shape is approximate — never assert exact equality

*Observed 2026-08-13, FreeCAD 1.1.* A Ø30 × 5 mm washer, built correctly and with an exact volume,
reports:

```
washer  volume 3141.593 | bbox 29.98 x 29.99 x 5.00 | solids 1 | valid True
```

The part is 30 mm across. The bounding box says 29.98 and 29.99, and the two differ from each
other. Flat faces (`ZLength = 5.00`) are exact; curved ones are not.

❌ Wrong — fails on a perfectly good part:
```python
assert bb.XLength == OUTER_D
```

✅ Right — use volume for the precise check and a tolerance for the box:
```python
assert abs(body.Shape.Volume - expected_volume) < 0.5      # exact enough to catch real errors
assert abs(bb.XLength - OUTER_D) < 0.1                     # curved extents need slack
```

**Why**: `BoundBox` is derived from the shape's tessellation, not from exact analytic geometry, so
a circular extent lands slightly under the true diameter and the amount varies per axis. Volume is
computed exactly from the BRep, which is why `gate()` checks `expected_volume` and not the box.
Reserve the bounding box for catching gross errors (wrong axis, wrong order of magnitude).
