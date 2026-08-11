# Golden Path: Simple Part (Test #1)

> **Status: VERIFIED (2026-08-11, FreeCAD 1.1 + `neka-nat/freecad-mcp`).** This walkthrough was
> run end to end against a live FreeCAD instance. Measured result: `Body.Shape.Volume` =
> **44 858.407 mm³** (−0.003 from target), BoundBox **80 × 60 × 10**, no errors/invalid objects,
> STEP/STL/FCStd exported. Follow this sequence exactly; do not improvise steps or skip validation
> because a call "looked like" it worked.

This is the first, simplest end-to-end test: one Part Design body, one pad, one through hole,
driven by a parameter spreadsheet, exported to STEP. Follow the steps in order. Each step names
the recipe ID that supplies its code — look that recipe up in `references/freecad-recipes.md`
instead of guessing the API.

Scope: this single part only. No CAM, no assemblies, no FEM.

---

## 1. Goal and exact expected numbers

**Target part:** a rectangular plate **80 × 60 × 10 mm** with a centered **⌀20 mm** through hole.

**Expected volume** (plate volume minus hole volume):

```
plate volume = length x width x thickness = 80 x 60 x 10       = 48000.00 mm3
hole volume  = pi x r^2 x thickness = pi x 10^2 x 10            =  3141.59 mm3
part volume  = 48000.00 - 3141.59                               = 44858.41 mm3
```

- **Expected `Body.Shape.Volume` = 44 858.41 mm³**, tolerance **±0.5 mm³**.
- **Expected `Body.Shape.BoundBox` = 80 × 60 × 10 mm** (X x Y x Z extents, in some order
  depending on sketch orientation — the three extents must be exactly these three numbers).

**Parameters** (held in a `Spreadsheet::Sheet` named `Parameters`):

| alias      | value |
|------------|-------|
| length     | 80    |
| width      | 60    |
| thickness  | 10    |
| hole_d     | 20    |

Object names to use, kept consistent with the recipes: `Body`, `BaseSketch`, `BasePad`,
`Parameters`, `HoleSketch`, `Hole`.

---

## 2. Step-by-step sequence

Work through these steps in order. Do not start a step until the previous one's recompute is
clean (see `recipe:recompute-check` in step 6 and the validation block in section 3).

1. **Create the document and body.**
   Use `recipe:new-document-body`. Result: `doc` (new document) and `body` (`PartDesign::Body`
   named `Body`).

2. **Create the parameter spreadsheet.**
   Use `recipe:parameter-spreadsheet` to add a `Spreadsheet::Sheet` named `Parameters` with
   aliases `length`, `width`, `thickness`, `hole_d` set to `80`, `60`, `10`, `20` respectively.
   Create this before the sketches/pad so later steps can reference it by expression instead of
   hard-coding numbers.

3. **Create the base sketch, centered on the origin.**
   Use `recipe:sketch-on-plane` to create `BaseSketch` on `doc.XY_Plane`. Draw a rectangle
   **80 mm (X) x 60 mm (Y)** centered on the origin (i.e. corners at
   `(-length/2, -width/2)` .. `(length/2, width/2)`), with coincident and symmetry constraints
   so it stays centered if a dimension changes. Reference the `Parameters` sheet's `length` and
   `width` aliases for the dimensional constraints rather than hard-coding 80/60.

4. **Pad the base sketch.**
   Use `recipe:pad` to create `BasePad` from `BaseSketch` with `Length` driven by the
   `Parameters.thickness` alias (10 mm), per the expression pattern in
   `recipe:parameter-spreadsheet`.
   **Caution:** `recipe:parameter-spreadsheet`'s example expression binds `Length` to
   `Parameters.length` (80 mm) — that is illustrative only. For this part, bind
   `pad.Length` to `Parameters.thickness`, NOT `Parameters.length`, or the pad will be
   80 mm tall instead of 10 mm and the final volume will be far from 44 858.41 mm³.

5. **Create the hole sketch on the base datum plane.**
   Use `recipe:pocket-hole`'s sketch step to create `HoleSketch`, attached to `doc.XY_Plane`
   (the stable base datum — NOT a `Face6`-style face reference, which is not stable across
   edits), with a single circle of diameter driven by `Parameters.hole_d` (20 mm), centered at
   the sketch origin (i.e. centered on the plate in X and Y).

6. **Cut the through hole and recompute-check.**
   Use `recipe:pocket-hole` to create the `PartDesign::Pocket` named `Hole` from `HoleSketch`
   with `Type = "ThroughAll"`. **Because the hole sketch is on the base plane and the pad rises
   on the +Z side, set `pocket.Reversed = True`** so the cut goes into the material — verified:
   with the default direction the pocket is valid but removes nothing (volume stays 48000); with
   `Reversed = True` the volume becomes 44 858.41. Then immediately run `recipe:recompute-check`
   — do not proceed to inspection until it reports zero errors and zero invalid objects, and
   confirm the volume actually dropped.

7. **Inspect volume and bounding box.**
   Use `recipe:inspect` to read `body.Shape.Volume` and `body.Shape.BoundBox`. Compare both
   against the expected numbers in section 1. This is the step that actually confirms the model
   is correct — do not skip it.

8. **Export to STEP.**
   Use `recipe:export` to export `body.Shape` to a `.step` file (STL is optional for this test;
   STEP is the required deliverable).

9. **Verify the exported file exists.**
   Confirm `os.path.exists(step_path)` is `True` for the STEP path used in step 8, as described
   in `recipe:export`'s verification. Report the absolute path back to the user.

10. **Save the document.**
    Save the FreeCAD document to disk. This is the final step of the golden path — do not
    consider the test complete until the document is saved.

---

## 3. Validation block — PASS criteria (check, do not assume)

An MCP call returning "OK" only means the call did not raise an exception. It does **not** mean
the geometry is correct. **MCP returned OK ≠ model is correct.** After running the sequence
above, explicitly check every one of the following before declaring the test passed:

1. **Recompute has no errors.**
   From `recipe:recompute-check`: `errors` is an empty list (no object has `"Error"` in
   `obj.State`) and `invalid` is an empty list (`obj.isValid()` is `True` for every
   solid-producing object, including `BasePad` and `Hole`).

2. **Volume matches within tolerance.**
   `Body.Shape.Volume` is within **±0.5 mm³** of **44 858.41 mm³**. If it is outside this
   range, the model is wrong (wrong hole size/position, hole not cutting all the way through,
   wrong pad length, etc.) — stop and diagnose before exporting.

3. **Bounding box matches.**
   `Body.Shape.BoundBox` extents are exactly **80 x 60 x 10 mm**. A mismatch here (e.g. a
   90 x 60 x 10 box) usually means a constraint or expression was not applied as intended.

4. **STEP file exists on disk.**
   `os.path.exists(step_path)` is `True` for the path used in step 8 above, checked after the
   export call returns — not assumed from the export call's return value alone.

If any of these four checks fails, stop, re-read the relevant recipe's "How to verify" section,
fix the offending object, re-run `recipe:recompute-check`, and re-check from criterion 1. Do not
export or save over a model that has failed any of these checks.
