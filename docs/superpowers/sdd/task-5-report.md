# Task 5 Report: Rewrite SKILL.md as a short directive router

## Files changed
1. `C:\work\freecad\freecad-engineer\SKILL.md` — full body rewrite (frontmatter untouched).
2. `C:\work\freecad\freecad-engineer\references\modeling-best-practices.md` — appended 3 new sections to preserve content cut from SKILL.md.

## Frontmatter preserved verbatim
Yes. `name: freecad-engineer`, `description: ...`, `compatibility: FreeCAD 1.1+ with neka-nat/freecad-mcp connected to Pi Agent.` — byte-identical to the original, untouched by the rewrite.

## Size
SKILL.md: 243 lines -> 40 lines (materially shorter, imperative voice throughout).

## The 5 required body sections — all present
1. **Identity + one rule**: "You are an engineering CAD agent... correct, editable, parametric, robust CAD model" + the hard rule "MCP returned OK != model is correct."
2. **Start-of-task decision tree**: new part -> `workflows/create-parametric-part.md`; modify existing -> `workflows/modify-existing-model.md`; first test/learning -> `workflows/golden-path-simple-part.md`.
3. **Fixed 5-step loop**: Plan -> Build -> Recompute -> Inspect -> Repair/Continue, each 1-2 imperative lines.
4. **When to open which file** (progressive disclosure): freecad-recipes.md (code recipe), common-pitfalls.md + validation.md (on error), mcp-workflow.md (exact MCP call shape), modeling-best-practices.md (deeper principles), export.md (exporting) — added this last pointer since export is a distinct, common task not explicitly listed in the brief's 4 bullets but whose workflow file already existed and had no other entry point.
5. **Hard guardrails**: recompute after every feature; verify Shape.Volume/isValid()/error state before trusting a result; never export before validation; never guess a missing critical dimension — ask.

## modeling-best-practices.md — appended (yes, with what)
Checked the file first; it already covered: design intent, coordinate systems, feature tree ordering, fillets/chamfers, boolean operations, sketch complexity, constraint prioritization, naming conventions, and "don't trust appearance alone" verification.

Three sections were cut from SKILL.md that were **not** already present there, so they were appended verbatim/condensed:
1. **"Workbench choice: Part Design vs Part"** — the guidance on when to prefer Part Design (single mechanical solid, chronological feature chain) vs. Part workbench (multi-solid/boolean), plus the sketch-DOF nuance ("does not need every degree of freedom eliminated, but critical design intent must be constrained"). This existed only as an undecorated decision-step name in `workflows/create-parametric-part.md` ("Decide Part Design vs Part") with no guidance on *how* to decide — the actual guidance was unique to SKILL.md.
2. **"Requirements checklist (before building)"** — the Phase-1 extraction checklist (overall dimensions, functional interfaces, mounting holes, material/manufacturing assumptions, critical dimensions/tolerances, symmetry, output format) plus the ask-vs-assume rule. Not present anywhere else at this level of detail.
3. **"Manufacturing awareness"** — 3D printing, CNC machining, and sheet-metal DFM considerations, condensed from SKILL.md's dedicated section. This had no home anywhere else in the reference/workflow set.

Content judged **already adequately covered elsewhere** and NOT re-appended (to avoid duplication):
- "Stable references / avoid face-edge numbering" — fully covered in `common-pitfalls.md` #5.
- "Validate continuously" / "recover rather than blindly continue" — covered in `references/validation.md` (Basic validation, Recovery procedure) and `references/mcp-workflow.md` (verification loop).
- "Use MCP as execution layer" / execute_code rules — covered extensively in `references/mcp-workflow.md`.
- Standard workflow Phases 1-5 (Requirements/Strategy/Build/Verify/Deliver) — covered by `workflows/create-parametric-part.md`, `workflows/modify-existing-model.md`, `workflows/export.md` (Phase 1's checklist specifically was appended to modeling-best-practices.md per above since the workflow file's version was thinner).
- Parametric/sketch/feature rule sections — overlap closely with modeling-best-practices.md's existing Design intent, Sketch complexity, Constraints, Fillets/chamfers, and Boolean operations sections; no unique content identified.
- Validation checklist (Geometry/Parametrics/Robustness/Output checkboxes) — conceptually covered by `references/validation.md` + `references/freecad-recipes.md` (`recipe:recompute-check`, `recipe:export`); judged non-substantive duplication rather than new principles.
- "Interaction style" section (explain plan briefly, batch execution, report assumptions) — judged general agent-behavior style guidance rather than a CAD modeling principle; its one substantive claim ("don't claim success from MCP success alone") is already the skill's headline hard rule and is covered in depth by `common-pitfalls.md` #7.

## Pointer verification
All 9 files SKILL.md and the append reference exist and were read directly:
- `references/freecad-recipes.md` — OK
- `references/common-pitfalls.md` — OK
- `references/validation.md` — OK
- `references/mcp-workflow.md` — OK
- `references/modeling-best-practices.md` — OK (now 158 lines after append)
- `workflows/create-parametric-part.md` — OK
- `workflows/modify-existing-model.md` — OK
- `workflows/export.md` — OK
- `workflows/golden-path-simple-part.md` — OK

No dangling references, no placeholders, all English, no git/tests involved (none used, per instructions).

## Concerns
- None blocking. One judgment call: I added `workflows/export.md` as a fifth pointer in section 4 even though the brief's bullet list for that section only named 4 references — export.md otherwise had no entry point from SKILL.md at all, which seemed like an oversight given export is a named step in the fixed loop's neighborhood and a common task. If the reviewer wants section 4 to match the brief's literal 4 bullets exactly, this line can be removed without breaking anything else.
- The "Requirements checklist" and "Manufacturing awareness" appends to modeling-best-practices.md are somewhat tangential to that file's existing "best practices" framing (they read more like a checklist/domain-knowledge appendix than best practices) but were placed there per the brief's explicit instruction to use that file as the sole fallback destination for cut content.
