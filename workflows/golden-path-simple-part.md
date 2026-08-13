# Golden path — build one simple part end to end

Run this once to confirm the toolchain works and to learn the shape of every task. It is a
smoke test with known-correct numbers: if your run does not reproduce them, something in your
setup or your code is wrong, and you will know it immediately.

**Target**: a rectangular plate 100 × 60 mm, 8 mm thick, with two Ø8 mm through holes on the
horizontal centre line, 10 mm in from the left and right edges.

**Expected result** (verified 2026-08-13, FreeCAD 1.1 via `freecad-mcp`):

| Check | Value |
|---|---|
| `gate(...)` | `[]` (prints `GATE: PASS`) |
| volume | 47195.752 mm³ (± 0.5) |
| bounding box | 100 × 60 × 8 |
| sketches | 3, all `FullyConstrained == True` |
| feature tree | `Parameters`, `Body`, `BaseSketch`, `BasePad`, `HoleSketch1`, `Hole1`, `HoleSketch2`, `Hole2` |

## Steps

1. **Read the mechanism.** Open `references/prelude.md`. Everything below composes its helpers;
   you write no constraint calls and no geometry indices yourself.

2. **Read how to call `execute_code`.** Open `references/execute-code-guide.md` if you have not
   run FreeCAD Python through MCP before.

3. **Build it.** Paste the prelude verbatim, then Example A from `prelude.md` — it is exactly
   this part. Change nothing.

4. **Gate it.** `gate(doc, body, driver="length", expected_volume=exp)` must return `[]`.
   Anything else means stop and fix, not proceed. The gate is what proves the model is
   parametric; the numbers alone do not.

5. **Inspect it.** `inspect_body(body, "plate")` — compare against the table above.

6. **Export it.** Only now: `export_part(body, r"C:\work\freecad\golden-path-output", "Plate")`.
   It writes STEP, STL and FCStd and raises if any file is missing or empty. Report the paths.

7. **Prove it is editable.** In the FreeCAD GUI open the `Parameters` spreadsheet and change
   `length` from 100 to 130. The plate resizes. Change it back. If you also want the holes to
   follow the edge rather than sit at fixed X, put `=-length / 2 + edge_off` in the `h1_x` cell
   and `=length / 2 - edge_off` in `h2_x` — see "Making a dimension follow another one" in
   `prelude.md`.

## Acceptance criteria

Do not report success until all of these hold:

- `gate(...)` returned `[]`
- volume is 47195.752 ± 0.5 and the bounding box is 100 × 60 × 8
- all three sketches report `FullyConstrained == True`
- the feature tree matches the table above, with no `Body001` or other recovery leftovers
- the exported files exist on disk with non-zero size
- changing `Parameters.length` in the GUI visibly resizes the plate

## If something fails

Stop. Do not stack more features on a broken model.

- Read the failure reasons `gate()` returned — they are specific and each maps to a fix.
- `UNCONSTRAINED: <sketch>` means you drew geometry without a prelude helper. Use `rect()`,
  `polyline()` or `circle()`; see `common-pitfalls.md` #12.
- `NOT PARAMETRIC` or a missing `Parameters` sheet means you dropped the spreadsheet wiring;
  see `common-pitfalls.md` #13 and #14.
- Volume unchanged after a pocket means the cut went the wrong way; see `common-pitfalls.md` #8.
- An `AttributeError` on a FreeCAD name means you wrote API from memory. Introspect the live
  object (`print(obj.PropertiesList)`) instead of guessing; see `common-pitfalls.md` #10 and #11.

Then re-run from step 3 on a clean document. Do not create `Body001`/`Part001` as a workaround.
