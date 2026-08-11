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
