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
