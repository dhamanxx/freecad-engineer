# Workflow: Create a Parametric Mechanical Part

## 1. Understand the design

Restate:

- geometry
- dimensions
- holes/features
- required relationships
- coordinate system
- future modification requirements

If a critical requirement is ambiguous, ask before modeling.

---

## 2. Choose modeling strategy

For a normal mechanical part with future modification:

    PartDesign::Body
        ↓
    Sketcher::SketchObject
        ↓
    PartDesign features

Use Part primitives only when they are appropriate to the requested
design intent.

---

## 3. Define the expected feature tree

Before construction, determine the expected final tree.

Example:

    Body
      ├── BaseSketch
      ├── Pad
      ├── HoleSketch
      └── Pocket

This is part of the acceptance criteria.

---

## 4. Read the canonical Python recipes

Before using execute_code for PartDesign/Sketcher:

    references/partdesign-python.md

Do not invent FreeCAD object types or method names.

---

## 5. Create a clean document

If starting a new model, prefer a new clean document.

Do not reuse a document polluted by failed previous attempts unless the user
explicitly asks to repair it.

---

## 6. Create the Body

Create exactly one PartDesign Body for a normal single mechanical part.

---

## 7. Create the primary Sketch

Use:

    body.newObject("Sketcher::SketchObject", "...")

Attach it to the Body Origin plane.

Do not invent attachment properties.

---

## 8. Encode design intent

Use:

- geometric constraints
- dimensional constraints
- named constraints
- expressions where appropriate

Do not rely only on initial coordinates.

---

## 9. Create the primary feature

Use a real PartDesign feature:

    PartDesign::Pad

or another appropriate feature.

Do not create a generic PartDesign::Feature and manually assign Shape when a
native feature exists.

---

## 10. Add secondary features

For holes and cuts:

    Sketch
       ↓
    Pocket

Prefer sketches attached to robust references.

Avoid unnecessary direct face dependencies when a stable Body Origin plane or
other robust reference can express the design intent.

---

## 11. Recompute

Always:

    doc.recompute()

---

## 12. Validate immediately

Check:

- feature State
- Shape.isValid()
- Shape.Volume
- solid count
- expected dimensions
- feature tree
- sketch constraints

---

## 13. If something fails

STOP.

Do not continue building on a failed feature.

Read the exception.

Compare the operation with:

    references/partdesign-python.md

Repair the current attempt.

Delete failed temporary objects if necessary.

Retry.

Do not create Body001/Body002/etc. as a recovery strategy.

---

## 14. Final parametric validation

If the user asked for a parametric model:

change at least one driving dimension when practical.

Example:

    Width: 100 -> 120

Then verify that dependent geometry updates correctly.

---

## 15. Visual validation

Use get_view when useful.

Visual correctness is supplemental to structural validation.

---

## 16. Definition of done

Do not report success until:

- geometry is correct
- requested dimensions are correct
- feature tree is correct
- model recomputes cleanly
- Shape.isValid() is true
- expected solid count is present
- parametric relationships are preserved
- no failed recovery objects remain
- `gate(doc, body, driver="<alias>", expected_volume=<value>)` from `references/prelude.md`
  returned `[]`. This is not optional and not replaceable by reading the checks above: it is the
  only step that proves the `Parameters` spreadsheet exists, that dimensions are bound to it, that
  every sketch is fully constrained, and that changing a parameter actually moves the geometry.

---

## 17. Export

Export only after all validation passes.