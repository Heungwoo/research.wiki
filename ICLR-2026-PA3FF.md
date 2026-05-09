# PA3FF — Part-Aware Dense 3D Feature Field

> **Venue:** ICLR 2026 / **Category:** Representations — 3D feature fields / **Trend tag:** Spatial / 3D for VLA

## Approach diagram

```mermaid
flowchart LR
  PC[Point cloud] --> PA3FF[PA3FF<br/>feedforward 3D feature field<br/>contrastive on part proposals]
  PA3FF --> PADP[Part-Aware Diffusion Policy]
  PADP --> Act[Action]
  PA3FF -.-> Aux[Correspondence / segmentation]
```

## Problem
Articulated-object manipulation needs to localize functional parts (handles, knobs, lids). 2D foundation features (CLIP, DINOv2, Grounded-SAM) lift to 3D awkwardly — high cost, view inconsistency, low resolution — limiting their use in policy learning.

## Method
PA3FF produces a continuous 3D feature field in a feedforward pass, trained with contrastive learning on 3D part proposals from large labeled datasets so that feature distance reflects functional-part proximity. PADP is an imitation-learning framework (Part-Aware Diffusion Policy) built on top of PA3FF for sample-efficient articulated manipulation.

## Results
State-of-the-art on simulated and real-world articulated manipulation versus 2D/3D baselines including CLIP, DINOv2, and Grounded-SAM. Specific success-rate numbers (not stated in abstract). PA3FF additionally supports correspondence learning and segmentation as downstream uses.

## Significance
Pushes 3D features from "lifted 2D" to "natively 3D and part-aware." Complementary to the VLA-centric spatial papers ([[Spatial Forcing|ICLR-2026-Spatial-Forcing]], [[FALCON|ICLR-2026-Spatial-to-Actions]]): instead of injecting geometry into a VLA, build a representation that is geometrically and semantically right by construction, then drop a diffusion policy on top.

## Links
- OpenReview: https://openreview.net/forum?id=qXfRXfAHOK

## Related pages
- [[EquAct|ICLR-2026-EquAct]]
- [[FALCON|ICLR-2026-Spatial-to-Actions]]

← Back to [[ICLR-2026]]
