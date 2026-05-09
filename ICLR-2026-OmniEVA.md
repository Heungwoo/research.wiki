# OmniEVA — Embodied Versatile Planner with Adaptive 3D Grounding

> **Venue:** ICLR 2026
> **Category:** Embodied reasoning · Planning
> **Trend tag:** 3D grounding · Embodiment-aware planning

## Approach diagram

```mermaid
flowchart LR
  Obs[2D obs + 3D features] --> GR[Gated router<br/>task-adaptive 3D injection]
  GR --> MLLM[MLLM reasoning]
  Cons[Embodiment constraints + goals] --> MLLM
  MLLM --> Plan[Executable plan / action]
```

## Problem
Two gaps in MLLM-based embodied planners: a **geometric adaptability gap** (models either lack 3D or are stuck in 2D), and an **embodiment constraint gap** (plans ignore real robot kinematics, producing plausible-but-infeasible steps).

## Method
OmniEVA introduces (1) **Task-Adaptive 3D Grounding**, a gated router that decides per-task whether to inject 3D features into the MLLM, and (2) **Embodiment-Aware Reasoning**, which folds task goals together with the robot's physical constraints into the reasoning chain so output plans remain executable.

## Results
- State-of-the-art on **7 of 8** embodied-reasoning benchmarks (per-benchmark numbers not stated in abstract).
- Strong downstream results on object navigation and mobile manipulation.
- Validated on proprietary primitive and composite planning benchmarks.

## Significance
A counterpoint to "always-3D" embodied planners: 3D grounding is treated as a **router decision** rather than a fixed pipeline, and embodiment constraints are first-class inputs to reasoning. Aligns with the broader 2026 push (cf. [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]) toward planners that produce *feasible* rather than merely *coherent* plans.

## Links
- OpenReview: <https://openreview.net/forum?id=tkEmIJv1tB>

## Related pages
- [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]
- [[RoboInter|ICLR-2026-RoboInter]]
- [[Embodied-R1|ICLR-2026-Embodied-R1]]

← Back to [[ICLR-2026]]
