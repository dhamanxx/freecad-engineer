# Task 3 Report: Extend `mcp-workflow.md` with real MCP call shapes

## File modified
`C:\work\freecad\freecad-engineer\references\mcp-workflow.md`

## Sections added
1. **"Tool call shapes (candidate)"** — inserted after the existing "FEM" section.
   - Opens with a CANDIDATE blockquote per the brief's exact framing, plus a note that argument
     names were cross-checked against the `neka-nat/freecad-mcp` source (`server.py`, fetched
     live) but are still unconfirmed against a running, connected FreeCAD instance.
   - Notes the general MCP call shape `{"tool": "<name>", "arguments": {...}}` and calls out two
     recurring optional arguments (`include_screenshot`, `view_name`) once, instead of repeating
     them in every example.
   - One subsection per tool: one-line purpose + a JSON-ish example call with plausible argument
     names/values, plus a short usage note where useful (e.g. `get_parts_list` before
     `insert_part_from_library`; `obj_properties` keys are FreeCAD property names).
2. **"Direct tools vs. execute_code"** — appended after the tool-shapes section. One decision
   rule: direct object tools for a single simple change to one object, `execute_code` for
   multi-step/parameter-heavy/expression-driven work or sketch geometry. Points to
   `freecad-recipes.md` for snippets and `../workflows/golden-path-simple-part.md` for the
   worked example (relative path verified correct from `references/` to `workflows/`).

## All 11 tools covered
`create_document`, `create_object`, `edit_object`, `delete_object`, `execute_code`,
`insert_part_from_library`, `get_view`, `get_objects`, `get_object`, `get_parts_list`,
`run_fem_analysis` — each has its own `###` subsection with purpose + example call. No tools
beyond these 11 were added (confirmed against the real server, which also exposes
`execute_code_async`, `reload_document`, `list_documents` — deliberately omitted per the
brief's YAGNI constraint).

## Existing content preserved
All original sections (Discovery, Construction, Verification loop, Screenshots, Python
execution, FEM) are unchanged, in their original order, at the top of the file. Nothing was
deleted or rewritten; new material was appended after the original "FEM" section.

## Concerns
- Argument names in the new examples are more accurate than pure guesswork: I fetched
  `neka-nat/freecad-mcp`'s `server.py` from GitHub and used its actual tool signatures
  (`doc_name`, `obj_type`, `obj_name`, `obj_properties`, `relative_path`, `analysis_name`,
  `view_name`, `include_screenshot`, etc.). Despite this, the section is still marked CANDIDATE
  as instructed, since it has not been exercised against a live, connected FreeCAD/MCP instance
  — the installed server version could differ from what's on GitHub's default branch.
- No placeholders were left; all example values are concrete (e.g. `"Part1"`, `"Box"`,
  `80.0/60.0/10.0`, `"Machine Elements/Fasteners/ISO4762_Bolt.FCStd"`).
- Content is English throughout.
