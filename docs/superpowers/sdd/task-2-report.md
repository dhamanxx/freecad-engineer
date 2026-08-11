# Task 2 Report: golden-path-simple-part.md

## File created
`C:\work\freecad\freecad-engineer\workflows\golden-path-simple-part.md`

## Sections present
1. Header / candidate-status note (FreeCAD 1.1+, `neka-nat/freecad-mcp`, points to
   `references/freecad-recipes.md`'s own candidate-code warning, scope note: this part only, no
   CAM/assemblies/FEM).
2. **Goal and exact expected numbers** — states the target part (80 x 60 x 10 mm plate, centered
   ⌀20 mm through hole), shows the arithmetic line by line, states expected volume
   44 858.41 mm³ ±0.5 mm³ and expected bounding box 80 x 60 x 10 mm, and a parameters table
   (length=80, width=60, thickness=10, hole_d=20). Object names table: Body, BaseSketch, BasePad,
   Parameters, HoleSketch, Hole.
3. **Step-by-step sequence** — 10 ordered steps: new-document-body → parameter-spreadsheet →
   sketch-on-plane (centered rectangle) → pad → pocket-hole sketch (centered circle) →
   pocket-hole cut + recompute-check → inspect → export → verify file exists → save document.
4. **Validation block** — 4 explicit PASS criteria (recompute no errors, volume within ±0.5 of
   44858.41, boundbox 80x60x10, STEP file exists on disk), each phrased as a check against
   concrete recipe outputs, plus the required reminder "MCP returned OK ≠ model is correct."
   verbatim, plus a stop/diagnose/re-check instruction on failure.

## Recipe IDs referenced
`recipe:new-document-body`, `recipe:parameter-spreadsheet`, `recipe:sketch-on-plane`,
`recipe:pad`, `recipe:pocket-hole` (used twice: sketch sub-step and cut sub-step),
`recipe:recompute-check`, `recipe:inspect`, `recipe:export`. All eight IDs were verified to
exist verbatim as `##` headings in `references/freecad-recipes.md` before use. No recipe code
was restated — only recipe IDs, object names, and target values (dimensions, aliases) specific
to this part.

Note: `recipe:recompute-check` was not in the brief's explicit "Consumes" list, but the brief's
own required step sequence calls for a standalone "recompute" step distinct from "inspect", and
validation criterion #1 ("recompute has no errors") maps exactly to `recipe:recompute-check`'s
purpose and output (`errors`/`invalid` lists). It is a real, existing recipe ID in the same
cookbook, directly on the `pocket-hole` → `inspect` path the cookbook itself prescribes. Using
it (rather than inventing an ad hoc recompute step) seemed like the more correct choice — flagging
this substitution as the one judgment call in this task in case a stricter reading of "Consumes"
was intended.

## Arithmetic confirmed
- 80 x 60 x 10 = 48000 ✓
- pi x 10^2 x 10 = 3141.59 (pi x 100 x 10 = 1000·pi ≈ 3141.59) ✓
- 48000 - 3141.59 = 44858.41 ✓
All three values appear verbatim in the file's section 1, shown as an explicit calculation, and
restated in the validation block.

## Self-check (per brief step 4)
- Arithmetic correct: yes (see above).
- Every step references a real recipe ID from the cookbook: yes, verified each ID exists as a
  heading in `references/freecad-recipes.md` before writing.
- No placeholders: yes — all values are concrete (80/60/10/20, 44858.41, ±0.5, object names).
- English: yes.
- Object names match recipe conventions (Body, BaseSketch, BasePad, Parameters, HoleSketch,
  Hole): yes.

## Concerns
- The one substitution noted above (`recipe:recompute-check` used for the "recompute" step,
  not explicitly listed in the brief's "Consumes" line but present in the same cookbook and a
  better fit than any of the seven listed IDs for that specific step). This is a minor,
  defensible interpretation gap, not a defect — flagging per instructions to surface concerns.
- No other concerns. No git/tests involved; "save the file" is the final step in the sequence.
