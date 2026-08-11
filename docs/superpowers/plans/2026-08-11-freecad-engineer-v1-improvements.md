# FreeCAD Engineer V1 Improvements — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. When authoring or editing skill files, also consult superpowers:writing-skills for skill-authoring conventions.

**Goal:** Turn the `freecad-engineer` V1 skill from an abstract philosophy document into philosophy + a concrete, verifiable cookbook a small local LLM (7–14B) can follow to complete the first real FreeCAD test with minimal API hallucination.

**Architecture:** Keep the existing principle files as a second layer. Add concrete, copy-pasteable recipes and a fully worked golden-path test. Rewrite `SKILL.md` into a short directive router with progressive disclosure. All new FreeCAD code is *candidate* until validated by a live golden-path run against real FreeCAD 1.1 + `freecad-mcp`; that run is the real test and seeds the pitfalls file with observed failures.

**Tech Stack:** Markdown skill files; FreeCAD 1.1+ Python API; `neka-nat/freecad-mcp`; Pi Agent + local LLM via LM Studio.

## Global Constraints

- Target: FreeCAD 1.1+ with `neka-nat/freecad-mcp` connected to Pi Agent.
- Audience is a small local LLM (7–14B): prefer short, imperative instructions; every code recipe must be minimal, deterministic, and carry an explicit "how to verify it worked" check.
- All new FreeCAD Python and MCP call shapes are marked **candidate** until confirmed by a live run. Never present unverified API as confirmed.
- YAGNI hard boundary: no CAM (V2), no assemblies, no FEM, no machine/material/tool profiles (V3).
- Existing files `modeling-best-practices.md`, `validation.md`, and the three existing `workflows/*.md` stay unchanged unless a task says otherwise.
- Project is not a git repo yet. Commits are optional (see Task 0). Where a step says "Checkpoint", it means save the file; run `git commit` only if git was initialized.
- Skill content language: English (matches existing README and skill files).

---

## File Structure

| File | Action | Responsibility |
|------|--------|----------------|
| `freecad-engineer/references/freecad-recipes.md` | Create | Verifiable copy-pasteable Python snippets (the cookbook) |
| `freecad-engineer/workflows/golden-path-simple-part.md` | Create | Fully worked test #1, end to end, with exact expected numbers |
| `freecad-engineer/references/mcp-workflow.md` | Extend | Real MCP call shapes with example arguments |
| `freecad-engineer/references/common-pitfalls.md` | Create | Small-model anti-patterns, ❌ wrong / ✅ right |
| `freecad-engineer/SKILL.md` | Rewrite | Short directive router + progressive disclosure |

Ordering rationale: build the concrete building blocks first (recipes → golden path), then the MCP shapes and the initial pitfalls seed, then rewrite `SKILL.md` last so its pointers are accurate, then run the live verification that validates everything.

---

## Task 0: (Optional) Initialize git

**Files:** none (repo-level)

- [ ] **Step 1: Decide with the user whether to track this in git**

If yes, run:

```bash
cd /c/work/freecad && git init && git add -A && git commit -m "chore: baseline freecad-engineer V1 + design/plan docs"
```

If no, skip all `git commit` steps below; "Checkpoint" means the file is saved.

---

## Task 1: Create `freecad-recipes.md` (the cookbook)

**Files:**
- Create: `freecad-engineer/references/freecad-recipes.md`

**Interfaces:**
- Produces: canonical recipe IDs referenced by the golden path and `SKILL.md` — `recipe:new-document-body`, `recipe:sketch-on-plane`, `recipe:pad`, `recipe:parameter-spreadsheet`, `recipe:pocket-hole`, `recipe:inspect`, `recipe:recompute-check`, `recipe:export`.

- [ ] **Step 1: Write the file header and candidate warning**

Add a top note: every snippet here is **candidate** until the golden-path live run confirms it against FreeCAD 1.1 + `freecad-mcp`. Each recipe must follow the format: **What it does / Code / How to verify**.

- [ ] **Step 2: Write recipe `new-document-body`**

Minimal Part Design setup. Representative content (candidate — verify names against installed FreeCAD):

```python
import FreeCAD as App
doc = App.newDocument("Part1")
body = doc.addObject("PartDesign::Body", "Body")
doc.recompute()
```

Verify: `doc` exists, `body` in `doc.Objects`, `doc.recompute()` returns without raising.

- [ ] **Step 3: Write recipe `sketch-on-plane`**

Create a sketch attached to the XY origin plane and add geometry + constraints. Representative content (candidate):

```python
sk = body.newObject("Sketcher::SketchObject", "BaseSketch")
sk.AttachmentSupport = [(doc.XY_Plane, "")]
sk.MapMode = "FlatFace"
# add lines / rectangle, then dimensional + geometric constraints
doc.recompute()
```

Verify: `sk.MapMode == "FlatFace"`, no error state after recompute. Note in the recipe: prefer symmetry/coincident-to-origin constraints so the profile is centered.

- [ ] **Step 4: Write recipe `pad`**

Pad a sketch to a length. Representative content (candidate):

```python
pad = body.newObject("PartDesign::Pad", "BasePad")
pad.Profile = sk
pad.Length = 10.0
doc.recompute()
```

Verify: `pad.isValid()` and `body.Shape.Volume > 0`.

- [ ] **Step 5: Write recipe `parameter-spreadsheet`**

Centralize dimensions in a Spreadsheet and reference by expression. Representative content (candidate):

```python
sheet = doc.addObject("Spreadsheet::Sheet", "Parameters")
sheet.set("A1", "length"); sheet.set("B1", "80")
sheet.setAlias("B1", "length")
doc.recompute()
pad.setExpression("Length", "Parameters.length")
```

Verify: editing `Parameters.length` and recomputing changes geometry.

- [ ] **Step 6: Write recipe `pocket-hole`**

Cut a through hole via a Pocket from a circle sketch. Include the "cut must intersect the solid" note and prefer `Type = "ThroughAll"`. Representative content (candidate):

```python
holeSk = body.newObject("Sketcher::SketchObject", "HoleSketch")
# attach to top face or a datum; draw a centered circle Ø20
pocket = body.newObject("PartDesign::Pocket", "Hole")
pocket.Profile = holeSk
pocket.Type = "ThroughAll"
doc.recompute()
```

Verify: `pocket.isValid()`, volume decreased by the expected amount.

- [ ] **Step 7: Write recipe `inspect`**

How to read model state through MCP / Python:

```python
shape = body.Shape
print(shape.Volume, shape.BoundBox)
print([o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()])
```

Verify: volume and bounding box match expectations; the invalid-objects list is empty.

- [ ] **Step 8: Write recipe `recompute-check`**

The mandatory loop after any feature: recompute, then check for touched/error objects. Include how to detect a failed recompute.

- [ ] **Step 9: Write recipe `export`**

Export the target body to STEP and STL, then confirm the file exists on disk. Representative content (candidate):

```python
import Part
body.Shape.exportStep("/path/out.step")
import os; assert os.path.exists("/path/out.step")
```

Verify: file exists; report its absolute path.

- [ ] **Step 10: Self-check the file**

Confirm: every recipe has What/Code/Verify; no `TODO`/placeholder; every recipe ID from the Interfaces block is present; candidate warning is at the top.

- [ ] **Step 11: Checkpoint**

```bash
git add freecad-engineer/references/freecad-recipes.md && git commit -m "docs(skill): add candidate FreeCAD recipe cookbook"
```

---

## Task 2: Create `golden-path-simple-part.md` (test #1)

**Files:**
- Create: `freecad-engineer/workflows/golden-path-simple-part.md`

**Interfaces:**
- Consumes: recipe IDs from Task 1 (`new-document-body`, `sketch-on-plane`, `pad`, `pocket-hole`, `inspect`, `export`).
- Produces: the canonical success criteria referenced by Task 6.

- [ ] **Step 1: State the target part and exact expected numbers**

Part: rectangular plate **80 × 60 × 10 mm** with a centered **⌀20 mm** through hole.
Expected volume = 80·60·10 − π·10²·10 = 48000 − 3141.59 = **44 858.41 mm³** (tolerance ±0.5 mm³).
Expected bounding box: 80 × 60 × 10 mm.

- [ ] **Step 2: Write the end-to-end step sequence**

Ordered steps, each pointing to its recipe: parameters (Spreadsheet: length=80, width=60, thickness=10, hole_d=20) → base sketch centered on origin → Pad(thickness) → hole sketch centered → Pocket(ThroughAll) → recompute → inspect volume + boundbox → export STEP → verify file.

- [ ] **Step 3: Write the validation block**

Explicit pass criteria the agent must check (not assume): recompute has no errors; `Body.Shape.Volume` within tolerance of 44 858.41; boundbox is 80×60×10; STEP file exists. Include the "MCP OK ≠ model correct" reminder.

- [ ] **Step 4: Self-check**

Confirm the arithmetic (48000 − 3141.59 = 44858.41), that every step references a real recipe ID, and there are no placeholders.

- [ ] **Step 5: Checkpoint**

```bash
git add freecad-engineer/workflows/golden-path-simple-part.md && git commit -m "docs(skill): add golden-path test #1 (plate with hole)"
```

---

## Task 3: Extend `mcp-workflow.md` with real MCP call shapes

**Files:**
- Modify: `freecad-engineer/references/mcp-workflow.md`

**Interfaces:**
- Consumes: nothing.
- Produces: an example call shape for each `freecad-mcp` tool, referenced by `SKILL.md`.

- [ ] **Step 1: Add a "Tool call shapes" section**

For each tool the skill already lists (`create_document`, `create_object`, `edit_object`, `delete_object`, `execute_code`, `insert_part_from_library`, `get_view`, `get_objects`, `get_object`, `get_parts_list`, `run_fem_analysis`), add: purpose (one line) + a concrete example call with argument names and example values. Mark the whole section **candidate — confirm argument names against the installed `freecad-mcp` during the golden-path run**.

- [ ] **Step 2: Add guidance on `execute_code` vs. direct tools**

One short decision rule: use direct object tools for single simple changes; use `execute_code` for multi-step or parameter-heavy construction (points to `freecad-recipes.md`).

- [ ] **Step 3: Self-check**

Every listed tool has a call shape; candidate marker present; no placeholders.

- [ ] **Step 4: Checkpoint**

```bash
git add freecad-engineer/references/mcp-workflow.md && git commit -m "docs(skill): add candidate MCP call shapes"
```

---

## Task 4: Create `common-pitfalls.md` (initial seed)

**Files:**
- Create: `freecad-engineer/references/common-pitfalls.md`

**Interfaces:**
- Produces: an anti-pattern reference `SKILL.md` points to on error; extended by Task 6 with real observed failures.

- [ ] **Step 1: Write the seed anti-patterns in ❌/✅ format**

Cover: forgotten `doc.recompute()`; `App` vs `Gui` objects; module `Part` vs `PartDesign` confusion; sketch attachment/support on a plane; referencing faces/edges by index (fragile) vs. stable reference; not checking `feature.isValid()` / recompute result; assuming "MCP returned OK" means the model is correct. Each: a short ❌ wrong snippet and ✅ right snippet.

- [ ] **Step 2: Add a "Live-observed failures" section stub**

A clearly labeled section (with a one-line note, not a placeholder-for-code) where Task 6 appends real failures found during the golden-path run.

- [ ] **Step 3: Self-check**

Every item has both ❌ and ✅; no `TODO`; the live-observed section is a real heading with an instruction sentence, not an empty stub.

- [ ] **Step 4: Checkpoint**

```bash
git add freecad-engineer/references/common-pitfalls.md && git commit -m "docs(skill): add common-pitfalls anti-pattern reference"
```

---

## Task 5: Rewrite `SKILL.md` as a short directive router

**Files:**
- Modify: `freecad-engineer/SKILL.md`

**Interfaces:**
- Consumes: file names + recipe IDs produced by Tasks 1–4.
- Produces: the entry point the model always reads.

- [ ] **Step 1: Preserve the frontmatter**

Keep the existing YAML frontmatter (`name`, `description`, `compatibility`) unchanged.

- [ ] **Step 2: Write the short spine**

Sections, each brief: (1) Identity + one rule ("produce a correct parametric model, not just visible geometry; MCP OK ≠ model correct"). (2) Start-of-task decision tree (new part → `create-parametric-part.md`; modification → `modify-existing-model.md`; first test → `golden-path-simple-part.md`). (3) Fixed 5-step loop: Plan → Build → Recompute → Inspect → Repair/Continue, each 1–2 lines. (4) "When to open which file": recipes → `freecad-recipes.md`; error → `common-pitfalls.md` + `validation.md`; MCP call format → `mcp-workflow.md`; principles → `modeling-best-practices.md`. (5) Hard guardrails list.

- [ ] **Step 3: Move (don't delete) displaced detail**

Any rich principle prose removed from `SKILL.md` that is not already in `modeling-best-practices.md` gets appended there. Verify nothing is lost — the content becomes the second layer.

- [ ] **Step 4: Self-check**

`SKILL.md` is materially shorter and directive; every file/recipe it points to exists (Tasks 1–4 + existing files); frontmatter intact; no dangling references.

- [ ] **Step 5: Checkpoint**

```bash
git add freecad-engineer/SKILL.md freecad-engineer/references/modeling-best-practices.md && git commit -m "docs(skill): rewrite SKILL.md as directive router"
```

---

## Task 6: Live verification run (the real test)

**Files:**
- Modify (as failures are found): `freecad-engineer/references/freecad-recipes.md`, `freecad-engineer/references/mcp-workflow.md`, `freecad-engineer/references/common-pitfalls.md`

**Interfaces:**
- Consumes: `golden-path-simple-part.md` success criteria from Task 2.

**Precondition:** FreeCAD 1.1+ installed and `freecad-mcp` connected to Pi Agent (user is setting this up).

- [ ] **Step 1: Run the golden path against real FreeCAD via MCP**

Follow `golden-path-simple-part.md` exactly, using the actual model.

- [ ] **Step 2: Check the success criteria**

Model recomputes with no errors; `Body.Shape.Volume` within ±0.5 mm³ of 44 858.41; boundbox 80×60×10; STEP file exists. Record actual values.

- [ ] **Step 3: For every mismatch, fix the source**

Wrong API name / call shape / version difference → correct the recipe or MCP shape, and remove its **candidate** marker once confirmed. Append the real failure to the "Live-observed failures" section of `common-pitfalls.md`.

- [ ] **Step 4: Re-run until the golden path passes clean**

Repeat Steps 1–3 until all success criteria pass with no candidate markers left on any recipe the golden path exercises.

- [ ] **Step 5: Checkpoint**

```bash
git add -A && git commit -m "docs(skill): verify golden path against FreeCAD; confirm recipes"
```

---

## Self-Review

**Spec coverage:**
- SKILL.md rewrite → Task 5 ✓
- freecad-recipes.md → Task 1 ✓
- common-pitfalls.md → Task 4 (+ Task 6 real failures) ✓
- mcp-workflow.md extension → Task 3 ✓
- golden-path-simple-part.md → Task 2 ✓
- Candidate-until-verified status → Global Constraints + Task 6 ✓
- Verification (volume 44 858.4, STEP exists) → Task 2 Step 3 + Task 6 Step 2 ✓
- Deferred V2/V3 → Global Constraints (YAGNI) ✓
- Unchanged principle/validation/workflow files → Global Constraints ✓

**Placeholder scan:** Code blocks are marked *candidate* by design (honest about unverified API), not placeholders — each still shows concrete, runnable-shaped code and a verify step. Task 4 Step 2's "stub" is a real heading with an instruction, not empty. No "TBD"/"implement later".

**Type/name consistency:** Recipe IDs (`new-document-body`, `sketch-on-plane`, `pad`, `parameter-spreadsheet`, `pocket-hole`, `inspect`, `recompute-check`, `export`) are defined in Task 1 and referenced identically in Tasks 2 and 5. Object names (`Body`, `BaseSketch`, `BasePad`, `HoleSketch`, `Hole`, `Parameters`) are consistent across recipes and the golden path.
