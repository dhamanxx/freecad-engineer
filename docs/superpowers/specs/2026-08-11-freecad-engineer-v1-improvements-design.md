# Design: FreeCAD Engineer V1 Improvements

**Date:** 2026-08-11
**Status:** Approved (pending final spec review)
**Scope:** Improve the existing `freecad-engineer` V1 skill. Do NOT start V2 (CAM).

---

## 1. Context

`freecad-engineer` (V1) is a Pi Agent skill that teaches robust FreeCAD CAD
modeling through `neka-nat/freecad-mcp`. It currently consists of:

- `SKILL.md` — principles, a 5-phase workflow, MCP strategy, validation checklist
- `references/` — modeling-best-practices, mcp-workflow, validation
- `workflows/` — create-parametric-part, modify-existing-model, export

Two facts drive this design:

1. **V1 has not yet been run against a real FreeCAD + MCP session.** Per the
   project's own roadmap (README Phase 1/2 and guiding rule §11), the next step
   is to test the real workflow before adding complexity — not to build V2.
2. **The agent is powered by a small local LLM (7–14B class) via LM Studio.**
   Such models have unreliable knowledge of FreeCAD's actual (quirky,
   version-dependent) Python API and will hallucinate non-existent calls. They
   follow short, directive instructions better than long dense prose, and they
   benefit enormously from concrete, copy-pasteable recipes they can adapt
   rather than generate from scratch.

**The core weakness of V1 today:** it is almost entirely abstract. There is not
a single real FreeCAD Python snippet or concrete MCP call shape. Good philosophy,
nothing copy-pasteable.

## 2. Goal

Turn V1 from a philosophy document into **philosophy + cookbook**, targeted so a
small local model can complete the first real test (a simple parametric part)
with minimal API hallucination — and so that first test yields usable failures
to feed the roadmap's Phase 2.

## 3. Scope

### In scope
- Rewrite `SKILL.md` into a short, directive operational spine with progressive
  disclosure to references.
- Add verified, copy-pasteable FreeCAD Python recipes and real MCP call shapes.
- Add one fully worked "golden path" for test #1 with exact expected numbers.
- Add a common-pitfalls anti-pattern reference (wrong-way / right-way).

### Out of scope (YAGNI)
- CAM / V2 in any form
- Assemblies
- FEM examples
- Machine / material / tool profiles (V3)

Only what serves test #1 plus general recipes that will also be needed for the
later tests #2 (constraints/holes/symmetry) and #3 (parametric modification).

### Candidate status
Recipes and the golden path are written from established FreeCAD 1.1 API
patterns, but **the small model will copy them verbatim**. Until validated
against the real FreeCAD 1.1 + `freecad-mcp`, they are marked *candidate*. The
first golden-path run is their verification.

## 4. File structure

```text
freecad-engineer/
├── SKILL.md                         ← REWRITE: short directive spine + pointers
├── references/
│   ├── modeling-best-practices.md   (unchanged — principles remain)
│   ├── mcp-workflow.md              ← EXTEND: real MCP call shapes + examples
│   ├── validation.md                (unchanged)
│   ├── freecad-recipes.md           ← NEW: verifiable Python snippets (cookbook)
│   └── common-pitfalls.md           ← NEW: wrong-way / right-way anti-patterns
└── workflows/
    ├── create-parametric-part.md    (unchanged — general procedure)
    ├── modify-existing-model.md     (unchanged)
    ├── export.md                    (unchanged)
    └── golden-path-simple-part.md   ← NEW: fully worked test #1
```

Rationale:
- `SKILL.md` is the only file always read → must be short and route the model to
  the right reference at the right time.
- `freecad-recipes.md` is the core of the change (the missing concreteness).
- `common-pitfalls.md` is a separate genre (anti-patterns), loaded only on error.
- `golden-path-simple-part.md` is a mechanically-followable first run and a
  repeatable baseline for debugging.
- Existing principle files stay nearly untouched — they become the *second
  layer* behind the concrete recipes.

## 5. Content design

### 5.1 `SKILL.md` (rewrite)

Short operational spine:

1. **Identity + one rule** (2–3 sentences): produce a correct parametric model,
   not just visible geometry; "MCP returned OK ≠ model is correct".
2. **Start-of-task decision tree**: new part vs. modification → which workflow to open.
3. **Fixed 5-step loop**, imperative: Plan → Build → Recompute → Inspect →
   Repair/Continue. Each step 1–2 lines + pointer to `references/…`.
4. **When to open which file** (progressive disclosure): recipes →
   `freecad-recipes.md`; error → `common-pitfalls.md` + `validation.md`; MCP call
   format → `mcp-workflow.md`; first test → `golden-path-simple-part.md`.
5. **Hard guardrails** (short list): always `recompute` after a feature; verify
   `Shape.Volume` / error state; never export before validation; never guess a
   missing critical dimension — ask.

The current rich principles are not discarded — they move to (already largely
live in) `modeling-best-practices.md` as the second layer. `SKILL.md` becomes a
router, not an encyclopedia.

### 5.2 `references/freecad-recipes.md` (new)

Minimal, deterministic snippets. Each snippet: *what it does / the code / how to
verify it worked*. Coverage:

- create document + Part Design Body
- sketch on XY plane + lines + constraints (dimensional + geometric)
- Pad from a sketch
- centralized parameter (Spreadsheet or property) + expression referencing it
- hole / Pocket from a profile
- inspection: `get_object`, check `Shape.Volume`, `Shape.BoundBox`, error state
- `recompute()` + error-check pattern
- export STEP / STL

### 5.3 `references/mcp-workflow.md` (extend)

For each `freecad-mcp` tool, add a real call shape with example arguments (not
just the name), so the model sees the exact format instead of guessing.

### 5.4 `references/common-pitfalls.md` (new)

Small-model anti-patterns, ❌ wrong / ✅ right format:

- forgotten `doc.recompute()`
- `App` vs `Gui` objects
- confusing module `Part` vs `PartDesign`
- sketch attachment/support on a plane
- referencing faces/edges by index (fragile) vs. stable reference
- checking `feature.isValid()` / the result of `doc.recompute()`
- assuming "MCP returned OK" means the model is correct

### 5.5 `workflows/golden-path-simple-part.md` (new)

One concrete part, end to end.

**Part:** rectangular plate **80 × 60 × 10 mm** with a centered **⌀20 mm**
through hole.

**Expected volume** = 80·60·10 − π·10²·10 = **44 858.4 mm³** (± tolerance) — the
exact number the agent verifies.

Steps: parameters → sketch → constraints → Pad → hole sketch → Pocket →
recompute → inspect volume/boundbox → export STEP → verify file exists.

## 6. Verification

- Recipes and the golden path are *candidate* until they run against real
  FreeCAD 1.1 + `freecad-mcp`.
- First live run = the golden path. Success criteria:
  - model recomputes with no errors
  - `Shape.Volume` ≈ 44 858.4 mm³
  - STEP file exists on disk
- Every mismatch (wrong API name, different MCP call shape, version difference)
  → fix the recipe + record the anti-pattern in `common-pitfalls.md`. This is how
  the roadmap's Phase 2 (collect failures) actually starts.

## 7. Explicitly deferred

- V2 (CAM) and everything under it
- V3 machine/material/tool profiles
- Broad refactoring of the principle files beyond what serves the above
