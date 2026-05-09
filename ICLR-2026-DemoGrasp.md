# DemoGrasp — Universal Dexterous Grasping from a Single Demonstration

> **Venue:** ICLR 2026
> **Category:** Dexterous Manipulation — Grasping
> **Trend tag:** Data efficiency / sim-to-real

## Approach diagram

```mermaid
flowchart LR
  Demo[Single successful grasp] --> Edit[Trajectory edit:<br/>wrist where + hand how]
  Edit --> MDP[Single-step MDP<br/>RL with binary success + collision penalty]
  MDP --> Pol[Universal grasp policy]
```

## Problem
Dexterous grasping policies typically rely on either large-scale grasp datasets or brittle reward engineering. Generalizing a high-DoF hand to many novel object geometries from minimal data remains hard.

## Method
DemoGrasp begins from a single successful grasp demonstration and learns to *edit* it for new objects: adjust wrist pose (where to grasp) and finger angles (how to grasp). The trajectory-edit problem is cast as a single-step MDP optimized by RL with a minimal reward (binary success + collision penalty), parallel-trained across hundreds of objects in simulation.

## Results
- Simulation: 95% success on DexGraspNet objects with Shadow Hand.
- Cross-embodiment: 84.6% average success across six unseen object datasets, trained on only 175 objects.
- Real-world: grasps 110 unseen objects, including small/thin items; robust to spatial, background, and lighting variations.
- Supports RGB or depth input and extends to language-guided grasping in clutter.

## Significance
Reframes universal grasping as a low-dimensional edit problem on a single demo, sidestepping the typical curriculum/reward design and big-data requirements. Sits alongside [[ClutterDexGrasp|CoRL-2025-ClutterDexGrasp]] and [[DexNDM|ICLR-2026-DexNDM]] as evidence that careful problem reformulation can replace brute-force scaling for dexterous skills.

## Links
- OpenReview: https://openreview.net/forum?id=Bf4FeuW0Mr

## Related pages
- [[DexNDM|ICLR-2026-DexNDM]]
- [[ClutterDexGrasp|CoRL-2025-ClutterDexGrasp]]
- [[D-REX|ICLR-2026-D-REX]]

← Back to [[ICLR-2026]]
