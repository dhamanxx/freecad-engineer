# FreeCAD Project — Pi Agent + FreeCAD MCP

# Installation
### Pi
Install freecad-engineer as a Pi package from this repository:

```bash
pi install git:github.com/dhamanxx/freecad-engineer
```

## 1. Goal

Build a robust local AI-assisted CAD/CAM workflow where Pi Agent can operate FreeCAD through MCP and follow engineering best practices.

Primary stack:

- Pi Agent
- Local LLM via LM Studio
- FreeCAD
- `neka-nat/freecad-mcp`
- Custom Pi Skills

The system should produce editable, parametric, validated CAD models rather than merely visually plausible geometry.

---

## 2. Architecture

```text
                         Pi Agent
                            |
              +-------------+-------------+
              |                           |
       freecad-engineer              freecad-cam
           Skill                        Skill
              |                           |
              +-------------+-------------+
                            |
                     freecad-mcp
                            |
                  +---------+---------+
                  |                   |
                 CAD                 CAM
                  |                   |
             FreeCAD API         FreeCAD CAM
                                      |
                                  Toolpaths
                                      |
                                   G-code
```

MCP is the execution/interface layer.

Skills are the engineering knowledge, workflows, validation rules, and decision-making guidance.

---

## 3. V1 — FreeCAD Engineer

### Objective

Create a Pi Skill that teaches the agent robust FreeCAD modeling.

Current Skill:

```text
freecad-engineer/
├── SKILL.md
├── references/
│   ├── modeling-best-practices.md
│   ├── mcp-workflow.md
│   └── validation.md
└── workflows/
    ├── create-parametric-part.md
    ├── modify-existing-model.md
    └── export.md
```

### Core principles

- Model design intent, not only final geometry.
- Prefer parametric modeling.
- Prefer native Part Design features for single mechanical solids.
- Use stable references and datums.
- Use meaningful Sketch constraints.
- Centralize important dimensions.
- Prefer patterns/mirrors for repeated geometry.
- Keep feature trees logical and understandable.
- Delay cosmetic fillets/chamfers where practical.
- Validate after significant operations.
- Never assume an MCP call succeeding means the CAD model is correct.
- Repair failed features before continuing.
- Export only after validation.

### Initial tests

1. Simple parametric part.
2. Part with dimensions, constraints, holes and symmetry.
3. Modification of an existing model while preserving parametric intent.

V1 should be tested before expanding the system.

---

## 4. V2 — FreeCAD CAM

### Objective

Extend the system from CAD modeling into CNC preparation.

Do not implement a new CAM engine.

Use FreeCAD's existing CAM functionality and expose the necessary capabilities through MCP.

### Planned CAM capabilities

```text
CAM
├── Job
├── Stock
├── WCS / origin
├── Tool Library
├── Tool Controller
├── Feeds & Speeds
├── 2.5D operations
├── 3D operations
├── drilling
├── pocket
├── profile / contour
├── facing
├── adaptive strategies where supported
├── toolpath generation
├── toolpath inspection
├── simulation
├── G-code inspection
└── post processing
```

### Initial MCP extension

Start with a small high-level API rather than exposing every GUI action:

```text
cam_create_job
cam_inspect_job
cam_create_operation
cam_recompute
cam_simulate
cam_post_process
```

Use FreeCAD Python API through `execute_code` for operations that do not yet justify dedicated MCP tools.

Repeated or error-prone operations can later become first-class MCP tools.

---

## 5. CAM workflow

The agent should follow this sequence:

```text
Validated CAD model
        |
        v
Create CAM Job
        |
        v
Define Stock
        |
        v
Define WCS
        |
        v
Select tools
        |
        v
Set feeds & speeds
        |
        v
Plan operations
        |
        v
Generate toolpaths
        |
        v
Validate toolpaths
        |
        v
Simulate
        |
        v
Inspect G-code
        |
        v
Post-process
        |
        v
Final G-code
```

The agent must not jump directly from CAD geometry to G-code.

---

## 6. CNC safety / validation

Before post-processing, the agent should summarize critical parameters:

- machine/controller
- material
- stock dimensions
- WCS
- tool number
- tool diameter
- flute count
- spindle RPM
- cutting feed
- plunge feed
- stepdown
- stepover
- safe height
- clearance height
- final depth
- selected operations
- postprocessor

The workflow should require explicit user confirmation before producing final machine-ready G-code.

Simulation and validation are mandatory before claiming the CAM job is ready.

The agent should check for:

- toolpath outside stock
- excessive cutting depth
- insufficient clearance
- unsafe rapid movements
- impossible tool access
- incorrect WCS assumptions
- wrong tool/controller assumptions
- failed CAM operations
- suspicious feeds/speeds
- unexpected toolpath geometry

---

## 7. Feeds & speeds knowledge

The CAM Skill should eventually contain material/tool heuristics.

Core relationship:

```text
Feed = RPM × number_of_flutes × chipload
```

The agent should reason about:

- material
- cutter diameter
- flute count
- tool material
- spindle capability
- chipload
- radial engagement
- axial engagement
- stepdown
- stepover
- coolant/lubrication
- machine rigidity

Values should be treated as starting recommendations, not guaranteed safe machine parameters.

---

## 8. Future V3 ideas

Possible future extensions:

### Machine profiles

```text
machines/
├── grbl-router.md
├── linuxcnc.md
├── mach3.md
└── ...
```

Each profile can define:

- controller
- axes
- limits
- coordinate conventions
- safe Z
- spindle capabilities
- supported G-code
- postprocessor

### Material profiles

```text
materials/
├── aluminum-6061.md
├── steel.md
├── stainless.md
├── brass.md
├── plywood.md
└── plastics.md
```

### Tool library

```text
tools/
├── endmills.md
├── drills.md
├── ball-nose.md
└── chamfer.md
```

### Manufacturing workflows

```text
workflows/
├── cnc-2.5d.md
├── cnc-3d.md
├── drilling.md
├── engraving.md
└── prototype-part.md
```

---

## 9. Design philosophy

The project should optimize for:

1. Correctness
2. Parametric editability
3. Robustness
4. Manufacturability
5. Verifiability
6. Reproducibility
7. Safety

The agent should prefer a slightly slower workflow with validation over fast generation of unreliable geometry or G-code.

---

## 10. Development strategy

### Phase 1
Test current `freecad-engineer` V1.

### Phase 2
Collect failures and weaknesses from real Pi Agent + FreeCAD sessions.

### Phase 3
Build `freecad-engineer` V2 based on observed failures.

### Phase 4
Extend `freecad-mcp` with a minimal CAM API.

### Phase 5
Create `freecad-cam` Skill.

### Phase 6
Test complete CAD → CAM → simulation → G-code workflow.

### Phase 7
Add machine/material/tool knowledge and profiles.

---

## 11. Guiding rule

Do not add complexity merely because an API capability exists.

First test the real workflow.

If the agent repeatedly needs the same FreeCAD Python operation, promote it into an MCP tool.

If the agent repeatedly makes the same reasoning mistake, add or improve the Skill.

This keeps the MCP interface small and the Skill useful.
