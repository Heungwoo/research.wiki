# Gallant — Voxel-Grid-based Humanoid Locomotion across 3-D Constrained Terrains

> **Venue:** CVPR 2026 (Poster #37444)
> **Category:** Humanoid Locomotion
> **Trend tag:** Trend 2
> **Affiliations:** Shanghai AI Lab + InternRobotics

## Approach diagram

```mermaid
flowchart LR
  LIDAR["LiDAR / depth sensor"] --> VOX["voxelize to 3D grid"]
  VOX --> ZG["z-grouped 2D CNN<br/>height-aware encoding"]
  ZG --> POL["humanoid locomotion policy"]
  POL --> ACT["walking action"]
  TERRAIN["overhead, lateral 3D constraints"] -.-> POL
```

## Problem

Existing humanoid locomotion policies mostly assume flat or moderately uneven ground. Real environments (warehouses, construction sites, kitchens) have **overhead constraints** (low pipes, shelving) and **lateral constraints** (narrow corridors, posts). A 2D height-map representation is insufficient.

## Method

- Sense the environment with LiDAR; voxelize into a 3D occupancy grid.
- Encode the voxel grid with a **z-grouped 2D CNN** — each height slice is processed by a shared 2D CNN, then the height channel is treated as an additional feature dimension. Captures the full 3D structure (overhead and lateral) without the cost of a full 3D CNN.
- End-to-end policy from the 3D representation to humanoid joint actions.

## Results

Demonstrates locomotion across terrain with overhead and lateral 3D constraints — the first end-to-end policy of this kind for humanoids. (Full results on project page.)

## Significance

Gallant occupies the **environment-perception** corner of CVPR 2026's humanoid cluster (vs. VIRAL/Open-Sim-to-Real's task-perception corner and Humanoid-GPT's motion-prior corner). Together the four papers cover the full stack for humanoid deployment.

## Links

- arXiv: [2511.14625](https://arxiv.org/abs/2511.14625)
- CVPR Poster: #37444

## Related pages

- [[VIRAL|CVPR-2026-VIRAL]] · [[Open-Sim-to-Real|CVPR-2026-Open-Sim-to-Real]] · [[Humanoid-GPT|CVPR-2026-Humanoid-GPT]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
