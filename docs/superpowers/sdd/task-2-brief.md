# Task 2 Brief: Create `golden-path-simple-part.md` (test #1)

## Global Constraints (bind this task)
- Target: FreeCAD 1.1+ with `neka-nat/freecad-mcp`.
- Audience: small local LLM (7–14B) — short, imperative, mechanically followable.
- FreeCAD code is **candidate** until a live run confirms it (that live run is a later task). Add a candidate note; candidate status is INTENDED, not a defect.
- YAGNI: only this one part; no CAM/assemblies/FEM.
- English.

## File to create
`C:\work\freecad\freecad-engineer\workflows\golden-path-simple-part.md`

## Consumes (from freecad-recipes.md — reference these recipe IDs by name, do NOT restate their full code)
`recipe:new-document-body`, `recipe:sketch-on-plane`, `recipe:pad`, `recipe:parameter-spreadsheet`, `recipe:pocket-hole`, `recipe:inspect`, `recipe:export`.

## The target part (exact — use verbatim)
Rectangular plate **80 × 60 × 10 mm** with a centered **⌀20 mm** through hole.
- Expected volume = 80·60·10 − π·10²·10 = 48000 − 3141.59 = **44 858.41 mm³** (tolerance ±0.5 mm³).
- Expected bounding box: **80 × 60 × 10 mm**.
- Parameters (Spreadsheet `Parameters`): length=80, width=60, thickness=10, hole_d=20.

## Required sections
1. **Goal + exact expected numbers** (volume 44 858.41 mm³ ±0.5, boundbox 80×60×10). Show the arithmetic.
2. **Step-by-step sequence**, each step pointing to its recipe ID:
   parameters (Spreadsheet) → base sketch centered on origin → Pad(thickness) → hole sketch centered → Pocket(ThroughAll) → recompute → inspect volume+boundbox → export STEP → verify file exists.
3. **Validation block** — explicit PASS criteria the agent must CHECK, not assume:
   - recompute has no errors
   - `Body.Shape.Volume` within ±0.5 mm³ of 44 858.41
   - boundbox is 80×60×10
   - STEP file exists on disk
   Include the reminder: "MCP returned OK ≠ model is correct."

## Steps
1. Write goal + expected numbers (verify arithmetic: 48000 − 3141.59 = 44858.41).
2. Write the ordered step sequence referencing recipe IDs.
3. Write the validation block.
4. Self-check: arithmetic correct, every step references a real recipe ID from the list above, no placeholders, English.
5. Save the file.

## Definition of done
File exists at the path above; states the exact expected volume 44 858.41 mm³ and boundbox 80×60×10; ordered steps each reference a real recipe ID; explicit validation block with the 4 PASS criteria; no placeholders; English.
