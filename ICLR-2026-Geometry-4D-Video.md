# Geometry-aware 4D Video Generation for Robot Manipulation

> **Venue:** ICLR 2026
> **Category:** World Model / Video-for-Actions
> **Trend tag:** Trend 8 (geometry-aware video world models)

## Approach diagram

```mermaid
flowchart LR
  RGBD[RGB-D image per view] --> Gen[4D video generator<br/>cross-view pointmap alignment]
  Gen --> Vid[Multi-view consistent<br/>future video]
  Vid --> Track[6DoF pose tracker<br/>off-the-shelf]
  Track --> Traj[End-effector trajectory / policy]
```

## Problem
Video generators for manipulation rarely respect **3D geometry across viewpoints** — frames may be temporally coherent yet inconsistent between cameras, undermining their use as a planning substrate. Existing approaches also typically depend on explicit camera poses.

## Method
A 4D video generation model trained with **cross-view pointmap alignment** as geometric supervision. This forces the model to learn a **shared 3D scene representation**, so it can generate spatio-temporally aligned future videos from novel viewpoints given a single **RGB-D image per view** — without camera poses as input. Predicted 4D videos are then fed to an **off-the-shelf 6DoF pose tracker** to recover end-effector trajectories.

## Results
Reported as more visually stable and spatially aligned than baselines on simulated and real robotic datasets. Recovered trajectories yield manipulation policies that **generalize to novel camera viewpoints**. (Specific benchmark names / numbers not stated in abstract.)

## Significance
Pushes video-as-world-model from 2D-temporal toward genuinely **4D / geometry-aware**. Aligns with the broader "video → action" agenda ([[ViPRA|ICLR-2026-ViPRA]], [[Vid2World|ICLR-2026-Vid2World]], [[Genie Envisioner|ICLR-2026-Genie-Envisioner]]) by adding a geometric prior that makes the generated future actually usable for downstream pose-based control.

## Links
- OpenReview: https://openreview.net/forum?id=18gC6pZVVc

## Related pages
- [[Vid2World|ICLR-2026-Vid2World]]
- [[ViPRA|ICLR-2026-ViPRA]]
- [[Genie Envisioner|ICLR-2026-Genie-Envisioner]]
- [[Ctrl-World|ICLR-2026-Ctrl-World]]

← Back to [[ICLR-2026]]
