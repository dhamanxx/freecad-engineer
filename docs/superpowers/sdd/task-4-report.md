# Task 4 Report: common-pitfalls.md

## File created
`C:\work\freecad\freecad-engineer\references\common-pitfalls.md`

## 7 seed pitfalls present (each with ❌ / ✅ / why)
1. Forgotten recompute — mutating a property then reading `.Shape`/`.Shape.Volume` without `doc.recompute()`. Has ❌, ✅, why.
2. App vs Gui objects — `Gui.Selection.getSelection()` vs `doc.getObject(...)`. Has ❌, ✅, why.
3. Part vs PartDesign module confusion — `Part::Box` forced into a `PartDesign::Body` vs. proper `PartDesign::Pad` on a sketch inside the body. Has ❌, ✅, why.
4. Sketch attachment/support — `MapMode` set before `AttachmentSupport` vs. support-then-MapMode. Cross-references `freecad-recipes.md` → `recipe:pocket-hole` and `recipe:sketch-on-plane` by name, and mirrors their exact object/property naming (`holeSk`, `pad`, `AttachmentSupport = [(pad, ["Face6"])]`, `MapMode = "FlatFace"`) so the two files stay consistent. Has ❌, ✅, why.
5. Fragile face/edge index references — raw `Face6`/`Edge3` indexing vs. a stable datum-plane reference. Has ❌, ✅, why.
6. Not checking validity — ignoring `doc.recompute()` failure count / `isValid()` / `State` vs. explicit checks before export. Has ❌, ✅, why.
7. "MCP returned OK" ≠ model correct — trusting `result["success"]` alone vs. also checking `isValid()` and `Shape.Volume` change. Has ❌, ✅, why.

## Live-observed failures section
Present as a real `## Live-observed failures` heading (not a stub) with an instruction sentence directing that real failures found during the golden-path live run be appended below it in the same title/❌/✅/why format, and that seed entries above should not be edited for this purpose.

## Other notes
- File opens with the same CANDIDATE CODE WARNING banner style used in `freecad-recipes.md`, and states scope (no CAM/assemblies/FEM/profiles) per YAGNI constraint.
- Read `C:\work\freecad\freecad-engineer\references\freecad-recipes.md` to confirm exact variable names (`doc`, `body`, `sk`, `pad`, `holeSk`) and the `AttachmentSupport`/`MapMode` ordering used in `recipe:pocket-hole`/`recipe:sketch-on-plane`, and mirrored them in pitfall #4 for consistency.
- No TODO/placeholder text; content is English throughout.

## Concerns
None. Self-check passed: all 7 items have ❌, ✅, and a why line; Live-observed failures is a real heading with an instruction sentence, not an empty stub.

## Fix applied after review (Pitfall #6)

**Reported issue (CRITICAL)**: Pitfall #6's ✅ snippet did `failures = doc.recompute(); if failures or ...: raise ...` and its "why" line claimed `doc.recompute()` "can return a non-zero failure count." This is wrong and contradicts `freecad-recipes.md` → `recipe:recompute-check`, where `doc.recompute()`'s return value is explicitly commented as "count of objects recomputed, NOT a failure/error count." As originally written, a normal successful recompute (positive count) would raise spuriously.

**Reported issue (MINOR)**: the same ✅ snippet also checked `pad.State` truthy, which flags any non-empty `State` (including benign states), instead of the recipe's specific `"Error" in o.State` check.

**Fix made**: rewrote Pitfall #6 (`C:\work\freecad\freecad-engineer\references\common-pitfalls.md`) so it mirrors `recipe:recompute-check` exactly:
- The prose now states that `doc.recompute()`'s return value is the count of objects recomputed, not a failure/error count, and that validity must be read from object `State`/`isValid()` instead.
- The ❌ snippet now shows the exact bug that was caught — using `failures = doc.recompute()` as a truthy failure flag plus a bare `pad.State` truthy check — so the entry teaches the specific mistake.
- The ✅ snippet now uses `n_recomputed = doc.recompute()  # count of objects recomputed, NOT a failure/error count`, checks `"Error" in o.State` for all `doc.Objects`, and checks `isValid()`, matching `recipe:recompute-check`'s pattern.
- The "why" line was corrected to state that `State`/`isValid()` — not the recompute return value — is the source of truth, and that treating the count as an error flag raises spuriously on every successful recompute.

No other pitfalls (1-5, 7) or the Live-observed failures section were changed. File re-saved at the same path.
