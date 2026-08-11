# FreeCAD CAD Modeling Best Practices

## Design intent

A good CAD model answers: "Why is this dimension/relationship here?"

Prefer:
- named dimensions
- expressions
- symmetry
- reference geometry
- reusable patterns
- meaningful feature names

Avoid:
- unexplained magic numbers
- duplicate dimensions that should derive from one parameter
- unnecessary manual copies
- long chains of fragile topology references

## Coordinate systems

Use the global origin and standard planes deliberately.

For symmetric components:
- center the model around the origin where practical
- use symmetry constraints
- use mirror/pattern features

For assemblies/interfaces:
- establish reference axes/planes for mating geometry

## Feature tree

A robust feature tree usually progresses from:
1. references/parameters
2. base geometry
3. major cuts/additions
4. interfaces
5. repeated features
6. finishing operations

Keep dependencies mostly forward and local.

## Fillets and chamfers

Fillets and chamfers can be topology-sensitive. In general:
- postpone cosmetic finishing features
- perform functional fillets at the point where they become necessary
- use named/intentional edge references where possible
- after changing upstream geometry, verify finishing features

## Boolean operations

Use booleans when they simplify the model. Avoid deeply nested boolean chains when a native Part Design feature provides the same result more robustly.

After a boolean:
- recompute
- inspect resulting solids
- check for unexpected fragments

## Sketch complexity

Prefer several simple, purposeful sketches over one huge sketch.

Typical separation:
- base profile
- mounting interface
- major cutout
- hole pattern
- secondary detail

Use construction geometry to encode relationships without creating manufacturing geometry.

## Constraints

Prioritize:
1. topology/connection constraints
2. orientation constraints
3. symmetry constraints
4. functional dimensions
5. secondary dimensions

Avoid "constraint spam". The goal is predictable behavior under change, not a maximum constraint count.

## Naming

Examples:
- `Body`
- `BaseSketch`
- `BasePad`
- `MountingHoleSketch`
- `MountingHolePocket`
- `HolePattern`
- `EdgeFillet`

For parameters:
- `overall_width`
- `overall_height`
- `wall_thickness`
- `mount_hole_diameter`

Use one naming convention consistently.

## Verification

Do not trust appearance alone. A model can look correct while containing:
- failed features
- missing solids
- wrong dimensions
- disconnected bodies
- accidental geometry

Use model inspection and recompute checks.

## Workbench choice: Part Design vs Part

Typical single-solid workflow: Document -> Part -> Body -> Sketch -> Pad/Pocket/etc.

- Prefer Part Design for a single mechanical solid built as a chronological chain of parametric
  features (this is the default for normal mechanical parts).
- Use Part workbench operations when they are more appropriate for multi-solid or boolean-heavy
  workflows.
- Do not force every problem into one workbench; pick the one that keeps the feature tree
  simplest for the geometry at hand.

A sketch does not need every degree of freedom eliminated, but critical design intent (the
dimensions and relationships that matter functionally) must be constrained.

## Requirements checklist (before building)

Before creating geometry, extract and confirm:
- overall dimensions
- functional interfaces
- mounting holes
- material/manufacturing assumptions
- critical dimensions/tolerances
- symmetry
- required output format

If information essential to correctness is missing, ask rather than guess. For non-critical
details, choose a reasonable assumption and state it.

## Manufacturing awareness

When the user specifies a manufacturing process, model accordingly.

### 3D printing
Consider: minimum wall thickness, overhangs, bridging, hole shrinkage/clearance, print
orientation, support requirements, layer-direction strength.

### CNC machining
Consider: tool access, internal corner radius, stock/material, through vs. blind features,
setup/orientation, realistic fillets.

### Sheet metal
Prefer sheet-metal-specific workflows when available rather than approximating bends with
arbitrary solids.
