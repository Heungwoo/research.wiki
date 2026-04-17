# ClutterDexGrasp — Zero-Shot Sim-to-Real Closed-Loop Dex Grasping in Clutter

> **Venue:** CoRL 2025 **(Oral #1)** · **Authors:** Chen, Yan, Chen, Yang, Dong et al. — Peking University / BIGAI · **arXiv:** [2506.14317](https://arxiv.org/abs/2506.14317)
> **Category:** Dexterous Manipulation
> **Trend tag:** Closed-loop dex at clutter scale

## Approach diagram

```mermaid
flowchart LR
  SIM[Large-scale sim<br/>cluttered scenes + dex hands] --> POL[Dex grasping policy<br/>closed-loop, target-oriented]
  POL -- zero-shot --> REAL[Real dex grasping<br/>in clutter]
```

## Problem
Dexterous grasping in **clutter** is the natural frontier after single-object grasping: you have to reason about collisions, re-orient, and occasionally push other objects. Open-loop planners fail, and closed-loop learned policies had not been shown to transfer zero-shot from simulation.

## Method
Trains a **closed-loop, target-oriented** dexterous grasping policy in large-scale simulation, then **zero-shot** deploys on real hardware in cluttered scenes.

## Results
CoRL 2025 Oral (#1 slot). First demonstrated zero-shot sim-to-real closed-loop dex grasping at clutter scale.

## Significance
Sets a new bar for what "dexterous manipulation in the wild" means at CoRL. Part of the CoRL 2025 dex wave alongside [[DexUMI|CoRL-2025-DexUMI]], DexSkin, KineSoft. Threads into ICLR 2026's [[DexNDM|ICLR-2026-DexNDM]], [[UniHM|ICLR-2026-UniHM]], [[RFS|ICLR-2026-RFS]].

## Links
- arXiv: https://arxiv.org/abs/2506.14317

## Related pages
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
