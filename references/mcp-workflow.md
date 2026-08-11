# FreeCAD MCP Workflow

This skill is designed for `neka-nat/freecad-mcp`.

## Discovery

At the beginning of a task:
1. inspect available documents
2. inspect relevant objects
3. determine whether to create a new document or modify an existing one

Useful tools:
- `get_objects`
- `get_object`
- `get_view`

## Construction

Use:
- `create_document` for a new model
- `create_object` for simple native objects
- `edit_object` for direct property edits
- `execute_code` for multi-step FreeCAD Python construction

For repeated operations, scripted construction is often preferable because it makes the sequence explicit and reproducible.

## Verification loop

After a major operation:

```text
construct
  ↓
recompute
  ↓
inspect object/model
  ↓
visual check when useful
  ↓
continue OR repair
```

Never proceed through a known failed feature.

## Screenshots

Use `get_view` when:
- visual geometry is important
- the user expects visual confirmation
- a feature may have been created on an unexpected face/plane
- diagnosing a modeling error

Do not use screenshots as the only validation mechanism.

## Python execution

When using `execute_code`:
- prefer deterministic code
- avoid relying on current GUI selection
- reference objects by stable names
- recompute explicitly
- inspect the resulting document

For complex construction, create the entire feature sequence in a coherent script, then inspect the result.

## FEM

Use `run_fem_analysis` only when the model and FEM setup are actually appropriate.

Do not present FEM results as engineering certification. Report assumptions, material model, boundary conditions, loads, mesh limitations, and solver status.

## Tool call shapes

> **CONFIRMED against the live `freecad-mcp` server on 2026-08-11.** The tool names and argument
> shapes below match the server's actual tool schemas. Note that the *FreeCAD Python API* used
> inside `execute_code` (property/method names) is a separate concern — verify that against the
> running FreeCAD version, not against this list.

Each MCP tool call has the general shape `{"tool": "<name>", "arguments": {...}}`. Below, one
line of purpose plus a concrete example for each of the **14** tools the server exposes.

Several read/creation tools additionally accept `include_screenshot` (bool, default `true` —
attach a view screenshot to the result; set `false` to save tokens) and `view_name` (one of
`Isometric`, `Front`, `Top`, `Right`, `Back`, `Left`, `Bottom`, `Dimetric`, `Trimetric`).

### `list_documents`
Purpose: list the names of all currently open FreeCAD documents. Takes no arguments. Good first
call to discover whether a document already exists before creating one.
```json
{
  "tool": "list_documents",
  "arguments": {}
}
```

### `create_document`
Purpose: create a new, empty FreeCAD document.
```json
{
  "tool": "create_document",
  "arguments": {
    "name": "Part1"
  }
}
```

### `create_object`
Purpose: instantiate a new native object (Part / Draft / PartDesign / FEM) in a document with
explicit properties.
```json
{
  "tool": "create_object",
  "arguments": {
    "doc_name": "Part1",
    "obj_type": "Part::Box",
    "obj_name": "Box",
    "obj_properties": {
      "Length": 80.0,
      "Width": 60.0,
      "Height": 10.0
    }
  }
}
```
`obj_type` is a FreeCAD class name (e.g. `"Part::Box"`, `"PartDesign::Body"`,
`"Sketcher::SketchObject"`). `obj_properties` keys are the object's FreeCAD property names, not
arbitrary labels — check `get_object` on a similar existing object if unsure of a property name.

### `edit_object`
Purpose: change one or more properties of an existing object.
```json
{
  "tool": "edit_object",
  "arguments": {
    "doc_name": "Part1",
    "obj_name": "Box",
    "obj_properties": {
      "Height": 15.0
    }
  }
}
```

### `delete_object`
Purpose: remove an object from a document.
```json
{
  "tool": "delete_object",
  "arguments": {
    "doc_name": "Part1",
    "obj_name": "Box"
  }
}
```

### `execute_code`
Purpose: run arbitrary FreeCAD Python for multi-step, parametric, or otherwise non-trivial
construction/inspection.
```json
{
  "tool": "execute_code",
  "arguments": {
    "code": "import FreeCAD as App\ndoc = App.getDocument('Part1')\ndoc.recompute()\nprint(doc.Objects)"
  }
}
```
`code` is a single Python source string (use `\n` for newlines). See `freecad-recipes.md` for
recipe-sized snippets meant to be dropped straight into this argument.

### `execute_code_async`
Purpose: run **background-safe** Python that does NOT touch the FreeCAD document tree or GUI —
long, CPU-bound OCCT geometry math only. Returns immediately; the code runs off the GUI thread.
```json
{
  "tool": "execute_code_async",
  "arguments": {
    "code": "result = some_shape.fuse(other_shape)  # heavy OCCT math, no doc/GUI access"
  }
}
```
**Do not** use this for normal modeling. Anything that creates/edits objects, sets properties,
calls `doc.recompute()`, saves, or touches `FreeCADGui`/the active view/selection must run on
the GUI thread via `execute_code`. Pattern: fetch shapes with `execute_code` → heavy compute with
`execute_code_async` → apply results back with `execute_code`.

### `reload_document`
Purpose: close and re-open a document to pick up on-disk changes made outside the GUI (e.g. by a
headless `freecadcmd` script). Argument is the document name from `list_documents`.
```json
{
  "tool": "reload_document",
  "arguments": {
    "doc_name": "Part1"
  }
}
```

### `insert_part_from_library`
Purpose: insert a pre-built part from the parts-library addon into the current document.
```json
{
  "tool": "insert_part_from_library",
  "arguments": {
    "relative_path": "Machine Elements/Fasteners/ISO4762_Bolt.FCStd"
  }
}
```
`relative_path` is a path within the parts library addon, as returned by `get_parts_list` — do
not guess a path without first listing available parts.

### `get_view`
Purpose: capture a screenshot of the current 3D view for visual confirmation.
```json
{
  "tool": "get_view",
  "arguments": {
    "view_name": "Isometric",
    "width": 800,
    "height": 600
  }
}
```
`focus_object` (optional, object name) can be added to frame a specific object.

### `get_objects`
Purpose: list all objects currently present in a document.
```json
{
  "tool": "get_objects",
  "arguments": {
    "doc_name": "Part1"
  }
}
```

### `get_object`
Purpose: fetch one object's properties and data.
```json
{
  "tool": "get_object",
  "arguments": {
    "doc_name": "Part1",
    "obj_name": "Box"
  }
}
```

### `get_parts_list`
Purpose: list available parts in the library addon (no document needed).
```json
{
  "tool": "get_parts_list",
  "arguments": {}
}
```
Use this before `insert_part_from_library` to get a valid `relative_path`.

### `run_fem_analysis`
Purpose: run a CalculiX FEM analysis on a prepared analysis container and return
stress/displacement results. Only when the model and FEM setup are actually appropriate.
```json
{
  "tool": "run_fem_analysis",
  "arguments": {
    "doc_name": "Part1",
    "analysis_name": "Analysis"
  }
}
```
`timeout` (optional, seconds) can be added for long solves.

## Direct tools vs. execute_code

Decision rule: use `execute_code` once the task needs
multiple coupled steps, expression/parameter-driven construction, sketch geometry, or reading
back computed values inside the same script. When in doubt and the change is more than one
property on one object, prefer `execute_code`.

For ready-to-use code snippets, see `freecad-recipes.md`. For a full worked example that chains
both tool styles end to end, see `../workflows/golden-path-simple-part.md`.


## Parametric PartDesign execution

When the task requires a parametric mechanical part, `execute_code` should
prefer a complete deterministic PartDesign feature sequence:

    Body
      ↓
    Sketch
      ↓
    Pad
      ↓
    Sketch
      ↓
    Pocket

Use canonical code from:

    references/partdesign-python.md

Do not discover the FreeCAD API by trial and error if a canonical recipe
exists.

If an API call fails:

    error
      ↓
    diagnose
      ↓
    clean failed objects
      ↓
    retry

Do not create additional Bodies as recovery attempts.

Do not flatten the model into `Part::Feature` or manually assigned `Shape`
when the requested result is parametric.