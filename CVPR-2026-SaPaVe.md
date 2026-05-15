# SaPaVe — Active Perception and Manipulation in Vision-Language-Action Models

> **Venue:** CVPR 2026 (Poster #37201)
> **Category:** Active Perception VLA
> **Trend tag:** Trend 1
> **Affiliations:** PKU + BAAI

## Approach diagram

```mermaid
flowchart LR
  TASK["manipulation task"] --> CAM_POL["camera-motion policy<br/>where to look next"]
  TASK --> MANIP_POL["manipulation policy<br/>what to do"]
  CAM_POL --> POSE["camera viewpoint"]
  POSE --> OBS["new observation"]
  OBS --> MANIP_POL
  MANIP_POL --> ACT["robot action"]
```

## Problem

Most VLAs assume a **fixed camera viewpoint**. Real manipulation often needs the robot to **look around** — peer behind objects, get closer for fine alignment, reposition to see occluded parts. Coupling camera motion and manipulation in one policy creates a credit-assignment mess.

## Method

**Decouple camera motion from manipulation actions** into two policies trained together:

- A **camera-motion policy** decides where to look next.
- A **manipulation policy** decides what to do, conditioned on the resulting observation.

Both are trained on the introduced **ActiveViewPose-200K** dataset (200 k examples of active-viewpoint manipulation) and benchmarked on **ActiveManip-Bench**.

## Results

Reports gains on tasks where occlusion or fine viewpoint matters. The decoupled-policy ablation shows that joint single-policy training underperforms the two-policy design.

## Significance

SaPaVe is the first principled "**active perception VLA**" — most prior VLAs assume passive cameras. As humanoid manipulation matures, head-camera control will be the standard. SaPaVe is the framework-and-dataset combo most likely to define how that's done.

## Links

- CVPR Poster: #37201
- ActiveViewPose-200K dataset + ActiveManip-Bench released alongside

## Related pages

- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] · [[VLA Architecture review|Review-VLA-Architecture]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
