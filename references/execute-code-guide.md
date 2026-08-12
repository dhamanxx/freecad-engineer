# How to use `execute_code` (read this before writing any FreeCAD Python)

> **VERIFIED 2026-08-11, FreeCAD 1.1 + `neka-nat/freecad-mcp`.** Every rule and template below was
> confirmed in a live run.

`execute_code` is the MCP tool that runs a block of FreeCAD Python **inside** the running FreeCAD.
It is the right tool for anything with more than one step: sketches, pads, pockets, expressions,
reading values back. (For a single property change on one existing object, `edit_object` is fine —
see `mcp-workflow.md`.)

Tool arguments:
- `code` — one Python source string. Use `\n` for newlines.
- `include_screenshot` — `true` (default) returns a picture of the model. Set **`false`** when the
  code only computes or inspects (no visible change) to save tokens.
- `view_name` — which view for the screenshot (`Isometric`, `Front`, `Top`, ...). Default `Isometric`.

---

## Rule 1 — variables do NOT survive between calls. Re-fetch every time.

Each `execute_code` call is a **fresh, independent script**. A variable you set in one call is GONE
in the next call. Do not rely on `doc`, `body`, `pad` from an earlier call — look them up again by
name at the top of every script.

❌ Wrong — assumes `body` still exists from a previous call:
```python
pad = body.newObject("PartDesign::Pad", "BasePad")   # NameError: 'body' is not defined
```

✅ Right — re-fetch the document and objects by name first:
```python
import FreeCAD as App
doc = App.getDocument("Part1")     # or App.activeDocument()
body = doc.getObject("Body")
pad = body.newObject("PartDesign::Pad", "BasePad")
```

## Rule 2 — to see a value, `print()` it.

The tool returns whatever the script prints. If you do not print, you get no data back and cannot
verify anything. Print every value you need to check.

❌ Wrong — the value is computed but never returned to you:
```python
v = body.Shape.Volume        # you will never see this number
```

✅ Right:
```python
print("volume:", body.Shape.Volume)
print("valid:", doc.getObject("BasePad").isValid())   # getObject is a DOCUMENT method
```

## Rule 3 — always `recompute`, then check, in the SAME call.

Do the change, `doc.recompute()`, and print the check results in one script — because the next call
starts fresh, this is the only place you can confirm the step worked before moving on.

✅ Right:
```python
import FreeCAD as App
doc = App.getDocument("Part1")
body = doc.getObject("Body")
# ... make a change ...
doc.recompute()
print("errors:", [o.Name for o in doc.Objects if o.State and "Error" in o.State])
print("invalid:", [o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()])
print("volume:", round(body.Shape.Volume, 3))
```

## Rule 4 — "executed successfully" is NOT "model is correct".

The tool reports success when the Python raised no exception. The geometry can still be empty or
wrong (a classic: a `Pocket` that is valid but removed no material — see `common-pitfalls.md` #8).
**Judge the model by the printed volume / validity / error lists, never by the success message.**

## Rule 5 — reference objects by name, never by GUI selection.

Do not write code that depends on what is selected in the FreeCAD window. Always
`doc.getObject("ExactName")`. Give objects explicit names when you create them.

## Rule 6 — `execute_code` vs `execute_code_async`.

Use **`execute_code`** for all normal modeling (it runs on the GUI thread, so it may create/edit
objects, recompute, and save). Use `execute_code_async` **only** for long pure-math computations
that never touch the document or GUI. When in doubt, use `execute_code`.

---

## The mandatory skeleton (copy this for every call)

```python
import FreeCAD as App
import Part                                  # only if you add geometry

doc = App.getDocument("Part1")               # re-fetch: variables don't persist
body = doc.getObject("Body")                 # re-fetch every object you use

# --- do ONE coherent step here ---
# ...

doc.recompute()                              # always, after any change

# --- verify and print, so you can see the result ---
print("errors:", [o.Name for o in doc.Objects if o.State and "Error" in o.State])
print("invalid:", [o.Name for o in doc.Objects if hasattr(o, "isValid") and not o.isValid()])
print("volume:", round(body.Shape.Volume, 3))
```

If the very first step of a task needs a document, create it instead of fetching:
`doc = App.newDocument("Part1")` (see `recipe:new-document-body` in `freecad-recipes.md`).

## When a call fails — introspect, do not guess

Read the returned error message. It names the real problem (wrong property, missing object,
bad reference). Fix that specific thing — **do not invent a different API name and retry blindly.**
`AttributeError: ... has no attribute X` and `is not a document object type` both mean the same
thing: the name you used does not exist. Ask the live object what DOES exist:

```python
print(obj.PropertiesList)                              # real property names
print([m for m in dir(obj) if not m.startswith("_")])  # real methods
```

Note the underscore: `startswith("_")` drops private/dunder names. Do **not** write
`startswith('')` — the empty string is a prefix of everything, so that filter returns an empty
list and tells you nothing.

## Quick checklist before you send an `execute_code` call

- [ ] Imports at the top (`import FreeCAD as App`, and `import Part` if adding geometry).
- [ ] Re-fetched `doc` and every object by name (no leftover variables from a prior call).
- [ ] Exactly one coherent step (not five unrelated things).
- [ ] `doc.recompute()` after the change.
- [ ] `print()` for every value you need to verify.
- [ ] `include_screenshot=false` if nothing visible changed (inspection/compute only).

For ready-made code for each modeling step, see `freecad-recipes.md`. For a full worked example,
see `../workflows/golden-path-simple-part.md`.
