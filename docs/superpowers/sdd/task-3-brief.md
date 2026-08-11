# Task 3 Brief: Extend `mcp-workflow.md` with real MCP call shapes

## Global Constraints (bind this task)
- Target: FreeCAD 1.1+ with `neka-nat/freecad-mcp`.
- Audience: small local LLM (7–14B) — it must see the EXACT call format, not just tool names.
- Call shapes are **candidate** until confirmed against the installed `freecad-mcp` during the live run. Add a candidate marker to the new section. Candidate status is INTENDED, not a defect.
- YAGNI: describe only the tools listed below; no new tools.
- English.

## File to modify
`C:\work\freecad\freecad-engineer\references\mcp-workflow.md`
(Existing content stays; ADD new sections. Do not delete or rewrite the existing prose unless it directly duplicates the new material.)

## What to add

### Section: "Tool call shapes (candidate)"
For EACH tool below, add: one-line purpose + a concrete example call showing argument NAMES and example VALUES (JSON-ish or the tool's actual arg form). The tools (from SKILL.md's known `neka-nat/freecad-mcp` capabilities):
- `create_document` — e.g. name of the new document
- `create_object` — create a simple native object (document, type, name, and properties)
- `edit_object` — edit properties of an existing object (document, object name, properties)
- `delete_object` — remove an object (document, object name)
- `execute_code` — run FreeCAD Python (the code string)
- `insert_part_from_library` — insert a part from the parts library
- `get_view` — screenshot of the current view
- `get_objects` — list objects in a document
- `get_object` — get one object's properties (document, object name)
- `get_parts_list` — list available library parts
- `run_fem_analysis` — run an FEM analysis (only when appropriate)

Mark the whole section clearly: "CANDIDATE — confirm exact argument names against the installed `freecad-mcp` during the golden-path run."

### Section: "Direct tools vs. execute_code"
One short decision rule: use direct object tools (`create_object`/`edit_object`/`get_object`) for a single simple change; use `execute_code` for multi-step or parameter-heavy construction. Point to `freecad-recipes.md` for the code snippets and to `golden-path-simple-part.md` for a worked example.

## Steps
1. Read the existing mcp-workflow.md so you extend rather than duplicate.
2. Add the "Tool call shapes (candidate)" section with all 11 tools.
3. Add the "Direct tools vs. execute_code" decision rule.
4. Self-check: all 11 tools have a call shape; candidate marker present; existing content preserved; no placeholders; English.
5. Save the file.

## Definition of done
mcp-workflow.md still contains its original sections PLUS a candidate-marked "Tool call shapes" section covering all 11 tools with example argument names/values, PLUS the direct-vs-execute_code rule. No placeholders, English.
