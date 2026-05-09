# D-REX — Differentiable Real-to-Sim-to-Real for Dexterous Grasping

> **Venue:** ICLR 2026
> **Category:** Dexterous Manipulation — Sim-to-Real
> **Trend tag:** Differentiable simulation / digital twin

## Approach diagram

```mermaid
flowchart LR
  Real[Real visual obs] --> GS[Gaussian Splat scene]
  GS --> Diff[Differentiable engine<br/>mass identification]
  Hum[Human demos] --> Trans[Transfer to sim robot demos]
  Diff --> Train[Force-aware grasp policy]
  Trans --> Train
  Train --> Deploy[Real grasping]
```

## Problem
Sim-to-real transfer for dexterous grasping is bottlenecked by inaccurate object physics (especially mass) and by the cost of collecting robot-specific demonstrations. Standard real-to-sim pipelines reconstruct geometry but rarely identify dynamics parameters.

## Method
D-REX builds a differentiable simulation engine on top of Gaussian Splat scene representations, enabling object mass identification directly from real visual observations through gradient-based optimization of the digital twin. Mass identification and grasp-policy learning are performed jointly. Feasible human demonstrations are transferred into simulated robot demonstrations to train a force-aware grasping policy with limited data.

## Results
Reports accurate and robust mass identification across varied object geometries and mass values, and superior grasping performance with a reduced sim-to-real gap. (Specific benchmark numbers not stated in abstract.)

## Significance
Couples differentiable rendering (Gaussian Splats) with differentiable physics for dexterous policy learning — a concrete instantiation of the digital-twin agenda where dynamics, not just geometry, are inferred from pixels. Pairs naturally with [[DemoGrasp|ICLR-2026-DemoGrasp]] (data-efficient policy) and [[DexNDM|ICLR-2026-DexNDM]] (per-joint dynamics correction).

## Links
- OpenReview: https://openreview.net/forum?id=13jshGCK9i

## Related pages
- [[DemoGrasp|ICLR-2026-DemoGrasp]]
- [[DexNDM|ICLR-2026-DexNDM]]
- [[X-Sim|CoRL-2025-X-Sim]]

← Back to [[ICLR-2026]]
