# VeyForge 3.0 Iteration Results

This document summarizes the latest iteration of VeyForge 3.0, focused on **physical parameter optimization**, **swappable asset generation pipelines**, **interactive asset visualization**, and **Harness RSI (Recursive Self-Improvement)** integration.

---

## 1. Physical Parameter Optimization

VeyForge 3.0 introduces **automatic physical parameter inference** for generated 3D assets. Given a natural-language scene description, image, video frame, or 3D asset file, the system estimates physics parameters — mass, friction coefficient, damping, density, stiffness, center of mass, and moment of inertia — using pre-trained physical priors rather than numerical simulation.

Key points:

- **No manual parameter tuning**: the model leverages accumulated "physical common sense" to infer parameters directly.
- **Harness RSI automation**: given an object's characteristics, parameters are automatically identified and assigned, removing manual configuration burden.
- **Refinement support**: parameters can be fine-tuned when needed for specific scenarios.

This transforms asset generation from "visual correctness" to "robot-actionable" — assets arrive with physically meaningful properties ready for simulation.

---

## 2. Swappable Asset Generation Chains

VeyForge 3.0 supports three interchangeable asset production pipelines, selectable based on object complexity and degree-of-freedom (DOF) requirements.

### Pipeline Comparison

| Dimension | ① Existing VeyForge | ② Harness RSI | ③ VeyForge 3.0 (Recommended) |
|---|---|---|---|
| **Input** | Image | Image | Image |
| **Process** | Image → GLB → USDA | Image → Harness RSI (auto physics) → USDA | Image → GLB → Harness RSI → USDA |
| **Output** | USDA with physics | USDA with physics + structure | USDA with physics + structure |
| **Visual Fidelity** | Highest | Good | Highest |
| **Physics Richness** | Basic | Full | Full + structure |

### Visual Examples

**Original Image:**
![Original](assets/3d-modeling-tool.png)

**3D Model Preview:**
![3D Preview](assets/chair-3d-view.png)

**USDA Output:**
![USDA Output](assets/v30-usda-comparison.png)

### Selection Guide by Object Type

| Object Type | Recommended Pipeline | Rationale |
|---|---|---|
| **Single-DOF objects** | ① Existing VeyForge | Whole-body rigid body suffices; shortest path, best visual fidelity, no extra assembly needed |
| **Multi-DOF, simple boxy objects** | ② Harness RSI | Regular geometry expressible as boxes for collision; parametric modeling + assembly is efficient |
| **Multi-DOF, complex objects** | ③ VeyForge 3.0 | Complex shapes need GLB visual fidelity preserved, then physics + structural assembly added for full interactivity |

**Summary**: choose by DOF and complexity — single-DOF → Pipeline ①; multi-DOF simple → Pipeline ②; multi-DOF complex → Pipeline ③.

---

## 3. VeyForge 3.0 Chain: GLB → Harness RSI → USD

The flagship pipeline combines VeyForge's GLB generation with Harness RSI's physical reasoning:

```text
VeyForge GLB → Preprocessing → Particulate Inference → build_articulation_usd → Standard articulation USD
```

**Advantages over individual pipelines:**

- Retains VeyForge GLB's shape and color fidelity
- Gains Harness RSI's physics parameter estimation (mass, density, etc.)
- Supports collision bodies, joints, and multi-rigid-body assembly
- Produces complete, interactive physical structures

### Pipeline Flowchart

![Pipeline Flowchart](assets/pipeline-flowchart.png)

### Interactive Asset Examples

**Cabinet with doors:**
![Cabinet Interior](assets/interior-cabinet.png)

**Dresser with drawers:**
![Dresser Interactive](assets/interactive-dresser.png)

**Layered box structure:**
![Layered Box](assets/layered-box.png)

**Chair with joints:**
![Chair 3D View](assets/chair-3d-view.png)

### Technical Findings

![Technical Findings](assets/technical-findings.png)

Key discoveries from the iteration:

- **Welding breaks door seams**: pre-welding GLB fragments destroys articulation boundaries
- **Fragmentation ≠ needs welding**: use `--no_strict` mode to skip constraints instead
- **VRAM is the hard bottleneck**: model weights ≈1.85GiB; resolution scaling hits single-GPU limits

![GPU Memory](assets/gpu-memory.png)

---

## 4. Interactive Asset Visualization

VeyForge 3.0 includes a **browser-based interactive viewer** for inspecting and manipulating generated assets. Built on Three.js, the viewer supports:

- **Joint-level interaction**: drag sliders to rotate parts around joint axes
- **Layer control**: toggle visibility of individual parts (API 0, API 1, etc.)
- **Wireframe mode**: visualize mesh topology and collision boundaries
- **Coordinate axes**: display transform gizmos for each part
- **Bounding boxes**: show collision volumes and spatial extents

### Example: Interactive Cabinet

The cabinet example demonstrates joint-level control — doors can be rotated open/closed via sliders, layers can be toggled to isolate components, and wireframe mode reveals the underlying collision geometry.

![Interactive Cabinet](assets/interior-cabinet.png)

### Example: Interactive Dresser

The dresser showcases multi-layer decomposition — each drawer is a separate articulated part that can be manipulated independently.

![Interactive Dresser](assets/interactive-dresser.png)

### Example: Layered Box Structure

Complex objects are decomposed into hierarchical parts with parent-child joint relationships.

![Layered Box](assets/layered-box.png)

### Example: Chair with Joints

The chair model shows how SIMART identifies articulated components — seat, backrest, and legs are separate parts with defined joint axes.

![Chair 3D View](assets/chair-3d-view.png)

### Technical Chain

![Technical Chain](assets/technical-chain.png)

The five-stage pipeline:

1. **Format conversion**: `usd_to_glb.py` parses USDA → GLB (bypasses trimesh USD limitations)
2. **Normalization**: `process_raw_objects.py` centers and scales to unit size
3. **SIMART inference**: `run_simart.sh` runs MLLM + 3D VQ-VAE for joint decomposition
4. **Viewer preprocessing**: `prepare_viewer.py` merges OBJ parts into unified GLB
5. **Interaction**: `viewer.py` provides Three.js-based browser interaction

### Known Limitations

![Joint Decomposition Issues](assets/joint-decomposition-fail.png)

Current joint decomposition works but semantic accuracy is limited:

- **Cookie box** → identified as "scissors" (2 parts, 1 rotating joint)
- **Thermos** → identified as "knife" (2 parts, 1 rotating joint)
- **Tea caddy** → identified as "wall lamp" (2 parts, 1 rotating joint)

**Root cause**: SIMART training set focuses on articulated rigid bodies (doors, drawers, scissors, lamps). Static enclosed goods on shelves don't match the training distribution — this is a task mismatch, not a technical failure.

---

## 5. Harness RSI: Recursive Self-Improvement Framework

![Harness RSI Framework](assets/harness-rsi-framework.jpeg)

Harness RSI is a framework for **self-improving agents** where the model weights remain fixed while the operational harness iteratively improves through experience.

### Core Principle

> **Fixed model M · Iterative framework H**

### Three-Stage Loop

| Stage | Name | Description |
|---|---|---|
| **01** | **Experience Generation** | Run tasks with model M and current harness H_k; output trajectories τ capturing behavior, tool calls, cost, and results |
| **02** | **Evaluation & Diagnosis** | Score trajectories with evaluator J(τ); compare success/failure cases; identify generalizable mechanism defects — not memorized answers, but improved mechanisms |
| **03** | **Controlled Update & Gate** | Generate candidate harness H* from experience batch B_k; pass independent validation gate (holdout tasks, regression checks, anti-overfitting); adopt H_k+1 or rollback |

### Harness Editable Surface

The framework can iteratively improve:

- Persistent state
- Agent loop
- Tool usage
- Observation management
- Context management
- Completion detection

### Feedback Loop

Evaluated-and-passed H_k+1 flows back to become the starting point for the next execution round, creating a continuous improvement cycle.

> **Self-evolution ≠ self-improvement**: only changes proven beneficial by evaluation constitute true improvement.

---

## 6. Key Takeaways

1. **Physics-first asset generation**: VeyForge 3.0 bridges the gap between visual 3D assets and physically simulatable objects.
2. **Modular pipeline design**: three swappable chains accommodate different object complexities without forcing a one-size-fits-all approach.
3. **Interactive visualization**: browser-based viewer enables joint-level inspection and manipulation of generated assets.
4. **Harness RSI integration**: the recursive self-improvement framework enables continuous enhancement of the asset generation harness itself.
5. **Production-ready outputs**: USDA files with complete physics properties are directly usable in Isaac Sim and downstream robotics workflows.

---

*Document generated from "VeyForge3.0 迭代研发成果.docx" — TsingtaoAI, 2026-10.*
