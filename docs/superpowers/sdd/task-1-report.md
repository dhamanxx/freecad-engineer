# Task 1 Report: freecad-recipes.md

## File created
`C:\work\freecad\freecad-engineer\references\freecad-recipes.md`

## Recipe IDs present (all 8, exact match to brief)
1. `recipe:new-document-body`
2. `recipe:sketch-on-plane`
3. `recipe:pad`
4. `recipe:parameter-spreadsheet`
5. `recipe:pocket-hole`
6. `recipe:inspect`
7. `recipe:recompute-check`
8. `recipe:export`

No extra recipes were added beyond these 8 (YAGNI honored).

## Format confirmation
- Candidate-code warning is present as a blockquote at the very top of the file, before any recipe content, explicitly stating the code is unverified against a live FreeCAD install and must not be presented as confirmed.
- Every one of the 8 recipes uses the exact three-part structure: **What it does** / **Code** (fenced python block) / **How to verify**.
  - `recipe:sketch-on-plane` and `recipe:pocket-hole` additionally carry a short **Note** paragraph (centering/symmetry advice; "cut must intersect the solid" warning) as required by the brief, on top of the mandatory three sections.
  - `recipe:recompute-check` did not have a code sample given verbatim in the brief (only a description of what to detect), so I authored a minimal candidate code block for it (recompute + check `obj.State` for `"Error"` + `obj.isValid()`) to keep it consistent with the other recipes' What/Code/Verify format, per the brief's global instruction that "every code recipe MUST be minimal, deterministic, and carry an explicit verify check."
  - `recipe:export` includes both the STEP export line from the brief and an added STL export line (`exportStl`), as the brief asked to "also show an STL export line."
- Object/variable naming kept consistent across recipes and matches the brief's required names: `Body`, `BaseSketch`, `BasePad`, `Parameters`, `HoleSketch`, `Hole` (plus lowercase Python variables `doc`, `body`, `sk`, `pad`, `sheet`, `holeSk`, `pocket`), documented in a short "consistent names" list right under the candidate warning.
- No TODO/FIXME/placeholder text — verified via grep.
- Content is English only. Scope note at top explicitly excludes CAM, assemblies, FEM, and machine/material/tool profiles (YAGNI boundary from the brief).
- File style (headings, tone, terse imperative prose) matches the existing sibling files in `references/` (`mcp-workflow.md`, `modeling-best-practices.md`, `validation.md`) for consistency with the rest of the skill.

## Concerns
- Two code snippets were extended slightly beyond the brief's literal listing, both flagged inline as candidate and clearly justified:
  1. `sketch-on-plane` brief said "add lines / rectangle, then dimensional + geometric constraints" without literal code; I added a concrete (still candidate) rectangle-drawing example using `Part.LineSegment` / `sk.addGeometry` so the recipe is runnable, not just descriptive.
  2. `pocket-hole` brief said "draw a centered circle Ø20" without literal code; I added a concrete `Part.Circle` example with radius 10.0 (diameter 20) and a commented-out `AttachmentSupport` line (since the actual face/datum reference is context-dependent and can't be hard-coded generically).
  These additions are consistent in style/naming with the rest of the brief's candidate code and are clearly marked as part of the overall file-wide candidate warning, but they were not copy-pasted verbatim from the brief — flagging this so the verification pass against live FreeCAD pays extra attention to these two blocks (geometry-adding API calls: `Part.LineSegment`, `Part.Circle`, `addGeometry` signatures, and `AttachmentSupport` tuple-list shape).
- No git and no test framework were used, per instructions; the file was only written and self-checked via grep, not executed against real FreeCAD.

## Fix report (coordinator review round 1)

Two issues were found by task review and fixed in `C:\work\freecad\freecad-engineer\references\freecad-recipes.md`:

1. **`recipe:pocket-hole` attachment order (major).** `holeSk.MapMode = "FlatFace"` was set while `AttachmentSupport` was left commented out, so the sketch had nothing to attach to and would default to the wrong plane — contradicting the recipe's own "attach to top face" / "cut must intersect the solid" guidance. Fixed by setting `holeSk.AttachmentSupport = [(pad, ["Face6"])]` **before** `MapMode`, matching the order used in `recipe:sketch-on-plane`, with an added candidate note explaining that `"Face6"` is a placeholder (face numbering isn't stable) and should be replaced with the real top-face reference or a datum plane for the target model.
2. **`recipe:recompute-check` misleading variable (minor).** `failed = doc.recompute()` implied the return value was a failure count; it is actually the count of recomputed objects. Renamed to `n_recomputed` with an inline comment clarifying this. The "How to verify" text already checked error state via `errors`/`invalid` (derived from `obj.State` and `obj.isValid()`), not via the recompute return value, so no verify-text change was needed there.

File re-saved. Candidate flagging preserved throughout; all other content left unchanged.
