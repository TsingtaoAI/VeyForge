# VeyForge 3.0 Iteration Results

This document summarizes the latest iteration of VeyForge 3.0, focused on **physical parameter optimization**, **swappable asset generation pipelines**, and **Harness RSI (Recursive Self-Improvement)** integration.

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

### Video Demonstrations

- `20261010_113410.mp4` — Pipeline ① output
- `20261029_210618.mp4` — Pipeline ② output
- `20261029_210953.mp4` — Pipeline ③ output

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

### Example Videos

- `20261021-1221-44.4763147.mp4` — Input image
- `20261021-1231-27.7242860.mp4` — USDA output
- `40916c2cd845e292aa6568fd542f0336_raw.mp4` — Simulation result 1
- `1225f0313665968a7fd2e5d5b3b9527e_raw.mp4` — Simulation result 2
- `e40f34a9822a02ee23e2ae9950c8a678.mp4` — Additional validation

---

## 4. Harness RSI: Recursive Self-Improvement Framework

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

## 5. Visual Comparison: USDA Outputs

The following comparison shows USDA outputs from different pipelines for the same object (a tissue pack on an office chair):

![USDA Comparison](assets/v30-usda-comparison.png)

Left: Pipeline ① (existing VeyForge) — basic USDA with physics parameters.  
Right: Pipeline ③ (VeyForge 3.0) — enhanced USDA with richer structural and physical properties.

---

## 6. Key Takeaways

1. **Physics-first asset generation**: VeyForge 3.0 bridges the gap between visual 3D assets and physically simulatable objects.
2. **Modular pipeline design**: three swappable chains accommodate different object complexities without forcing a one-size-fits-all approach.
3. **Harness RSI integration**: the recursive self-improvement framework enables continuous enhancement of the asset generation harness itself.
4. **Production-ready outputs**: USDA files with complete physics properties are directly usable in Isaac Sim and downstream robotics workflows.

---

*Document generated from "VeyForge3.0 迭代研发成果.docx" — TsingtaoAI, 2026-10.*
