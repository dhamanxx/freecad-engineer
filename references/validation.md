# Validation and Recovery

## Basic validation

After construction, verify:
- document exists
- target Body/Part exists
- expected features exist
- feature error states are absent
- expected solid count is present
- bounding dimensions are plausible

## Parametric validation — the part error checks cannot see

Every check above passes on a model that is geometrically right but not parametric and not
editable. These four do not, and they are what `gate()` in `prelude.md` enforces:

- `doc.getObject("Parameters")` is not `None` — the spreadsheet exists
- every feature carrying a driving dimension has a non-empty `ExpressionEngine`
- every `Sketcher::SketchObject` has `FullyConstrained == True`
  (`False` is what paints the red marker in the tree — see `common-pitfalls.md` #12)
- changing one alias in `Parameters`, recomputing, and observing the shape change — then
  restoring it. Nothing else proves the model is parametric; see `common-pitfalls.md` #13.

Run `gate(doc, body, driver="<alias>", expected_volume=<value>)` and require `[]`. Do not export
and do not report success on any other result.

## Recovery procedure

If an operation fails:

1. Stop adding dependent features.
2. Identify the failed feature.
3. Inspect its properties and dependencies.
4. Check the supporting sketch/reference.
5. Recompute.
6. Repair or replace the feature.
7. Revalidate downstream features.
8. Only then continue.

## Common failure classes

### Sketch failure
Likely causes:
- missing support
- conflicting constraints
- redundant constraints
- invalid geometry

Response:
- inspect sketch
- simplify constraints
- verify support plane
- rebuild only the problematic portion if necessary

### Pad/Pocket failure
Likely causes:
- profile is not suitable
- cut does not intersect the solid
- invalid direction/length
- upstream feature failure

Response:
- inspect profile
- verify support
- verify extent/direction
- recompute

### Fillet/Chamfer failure
Likely causes:
- unstable edge reference
- radius too large
- topology changed upstream

Response:
- verify edge
- reduce radius if physically appropriate
- move finishing operation later
- rebuild reference if needed

### Boolean failure
Likely causes:
- coincident/tangent geometry
- invalid solids
- complex topology

Response:
- validate operands
- simplify geometry
- avoid unnecessary boolean nesting
- use native Part Design operations where appropriate
