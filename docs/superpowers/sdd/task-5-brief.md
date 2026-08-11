# Task 5 Brief: Rewrite `SKILL.md` as a short directive router

## Global Constraints (bind this task)
- Target: FreeCAD 1.1+ with `neka-nat/freecad-mcp`.
- Audience: small local LLM (7–14B) — SKILL.md is the ONLY file always read, so it must be SHORT and DIRECTIVE (imperative), not an encyclopedia. It routes the model to the right reference at the right time (progressive disclosure).
- YAGNI: no CAM/assemblies/FEM/profiles content.
- English.

## File to modify
`C:\work\freecad\freecad-engineer\SKILL.md`
(This is a REWRITE. Keep the YAML frontmatter unchanged. Make the body materially shorter and directive.)

## Preserve
- The existing YAML frontmatter block (`name`, `description`, `compatibility`) — keep verbatim.

## New body structure (short — each section brief)
1. **Identity + one rule** (2–3 sentences): produce a correct, editable, parametric, robust model — not just visible geometry. One hard rule: "MCP returned OK ≠ model is correct."
2. **Start-of-task decision tree**:
   - new part → open `workflows/create-parametric-part.md`
   - modify existing model → open `workflows/modify-existing-model.md`
   - first test / learning the workflow → open `workflows/golden-path-simple-part.md`
3. **Fixed 5-step loop** (imperative, each 1–2 lines): Plan → Build → Recompute → Inspect → Repair/Continue.
4. **When to open which file** (progressive disclosure):
   - need a code recipe → `references/freecad-recipes.md`
   - an operation failed / an error → `references/common-pitfalls.md` + `references/validation.md`
   - need the exact MCP call format → `references/mcp-workflow.md`
   - deeper principles / design intent → `references/modeling-best-practices.md`
5. **Hard guardrails** (short bullet list): always `recompute` after a feature; verify `Shape.Volume`/error state before trusting a result; never export before validation; never guess a missing critical dimension — ask.

## Do not lose content
The current SKILL.md contains rich principle prose. Any substantive principle you REMOVE from SKILL.md that is not ALREADY present in `references/modeling-best-practices.md` must be APPENDED to that file so nothing is lost (it becomes the second layer). Read C:\work\freecad\freecad-engineer\references\modeling-best-practices.md first to check what's already there. If everything you cut is already covered there, you may leave modeling-best-practices.md unchanged (say so in the report).

## Steps
1. Read current SKILL.md and modeling-best-practices.md.
2. Rewrite SKILL.md body per the structure above, keeping frontmatter verbatim.
3. If you cut principle content not already in modeling-best-practices.md, append it there.
4. Self-check: SKILL.md is materially shorter and directive; every file it points to actually exists (freecad-recipes.md, common-pitfalls.md, validation.md, mcp-workflow.md, modeling-best-practices.md, the 4 workflows); frontmatter intact; no dangling references; no placeholders; English.
5. Save the file(s).

## Files that must exist for the pointers to be valid (verify paths)
- references/freecad-recipes.md, references/common-pitfalls.md, references/validation.md, references/mcp-workflow.md, references/modeling-best-practices.md
- workflows/create-parametric-part.md, workflows/modify-existing-model.md, workflows/export.md, workflows/golden-path-simple-part.md

## Definition of done
SKILL.md rewritten: frontmatter intact, short directive body with the 5 sections above, all file pointers resolve to existing files, no principle content silently lost, no placeholders, English.
