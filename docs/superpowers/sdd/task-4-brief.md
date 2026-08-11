# Task 4 Brief: Create `common-pitfalls.md` (initial seed)

## Global Constraints (bind this task)
- Target: FreeCAD 1.1+ with `neka-nat/freecad-mcp`.
- Audience: small local LLM (7–14B) — anti-patterns must be short, concrete, and show the fix.
- FreeCAD code is **candidate** until confirmed by the live run. Candidate status is INTENDED, not a defect.
- YAGNI: only the anti-patterns listed; no CAM/assemblies/FEM/profiles.
- English.

## File to create
`C:\work\freecad\freecad-engineer\references\common-pitfalls.md`

## Purpose
An anti-pattern reference the agent opens ON ERROR. Format every item as: short title + ❌ wrong snippet + ✅ right snippet + one line why.

## Seed anti-patterns (write all of these)
1. **Forgotten recompute** — mutating a feature/property then reading `.Shape` without `doc.recompute()`.
2. **App vs Gui objects** — confusing `App`/document objects with `Gui`/view objects; relying on GUI selection in scripted code.
3. **Part vs PartDesign module confusion** — mixing `Part::` primitives with `PartDesign::` body features incorrectly.
4. **Sketch attachment/support** — setting `MapMode` without first setting `AttachmentSupport` (cross-reference: this is the exact mistake fixed in freecad-recipes.md `recipe:pocket-hole`).
5. **Fragile face/edge index references** — referencing `Face6`/`Edge3` by index (breaks on topology change) vs. a stable reference (datum, named geometry, sketch).
6. **Not checking validity** — ignoring `feature.isValid()` / object `State` / the result of `doc.recompute()`; assuming no exception means success.
7. **"MCP returned OK" ≠ model correct** — trusting an MCP tool's success return instead of inspecting `Shape.Volume`/error state.

## Also add
A clearly-labeled section heading **"Live-observed failures"** with a one-sentence instruction (NOT an empty placeholder): that real failures found during the golden-path live run get appended here, each as title + ❌ + ✅ + why. This is a real heading with a real instruction sentence, not a stub-for-code.

## Steps
1. Write the 7 seed anti-patterns in title / ❌ / ✅ / why format.
2. Add the "Live-observed failures" heading with its instruction sentence.
3. Self-check: every item has both ❌ and ✅ and a why; no TODO/placeholder; the live-observed section is a real heading with an instruction sentence; English.
4. Save the file.

## Definition of done
File exists with all 7 seed anti-patterns (each ❌/✅/why) + a real "Live-observed failures" section heading with an instruction sentence. No placeholders, English.
