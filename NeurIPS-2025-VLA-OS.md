# VLA-OS — Structuring and Dissecting Planning Representations

> **Venue:** NeurIPS 2025 · **Authors:** Tsinghua NICS-EFC et al. · **arXiv:** [2506.17561](https://arxiv.org/abs/2506.17561)
> **Category:** VLA Architecture — controlled study

## Approach diagram

```mermaid
flowchart LR
  subgraph Variants[VLA-OS variants]
    OSA[OS-A: Action-Only<br/>no planner]
    OSI[OS-I: Integrated<br/>planner + action one stream]
    OSH[OS-H: Hierarchical<br/>planner → action]
  end
  Variants --> Bench[Controlled benchmark:<br/>2D + 3D · rigid + deformable ·<br/>gripper + dex hand]
  Bench --> F[Finding 1: visual-grounded planning > language planning]
  Bench --> F2[Finding 2: Hierarchical > Integrated > ActionOnly]
```

## Problem
The VLA field has been exploring planning representations (language subtasks, subgoal images, action CoT, latent plans) piecemeal — each paper invents one and claims it helps, but nobody has **controlled** the architecture to isolate "which planning representation" from "which training data / backbone / task."

## Method
A **unified VLA architecture suite** (**OS-A**, **OS-I**, **OS-H**) that differs *only* in how planning is exposed:
- **OS-A** (Action-Only): no explicit planner; VLA directly emits actions.
- **OS-I** (Integrated): planner + action share one decoding stream.
- **OS-H** (Hierarchical): explicit planning stage feeds action generation.

All three variants share backbone, data mix, and training recipe. Ablations run across 2D vs. 3D vision, rigid vs. deformable objects, and gripper vs. dexterous hand.

## Results
- **Visual-grounded planning beats language-grounded planning** (subgoal images > subtask text).
- **Hierarchical VLA beats Integrated beats Action-Only** in both quality and data efficiency.
- Deformable tasks + dexterous hands benefit most from explicit hierarchy.

## Significance
The 2025–2026 hierarchical-VLA design ([[π0.5|CoRL-2025-pi05]] / [[π0.7|ICLR-2026-pi07]] / GR00T N1.6) is vindicated by VLA-OS's controlled study. The finding that **visual-grounded > language-grounded** also directly motivates π0.7's BAGEL-generated subgoal images and [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]]'s joint image+action denoising.

## Links
- arXiv: https://arxiv.org/abs/2506.17561
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/118219
- OpenReview: https://openreview.net/forum?id=PQYazNKEYo

## Related pages
- [[π0.7|ICLR-2026-pi07]] (uses subgoal images per VLA-OS finding)
- [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]] (joint image+action denoising)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.F + §5.G

← Back to [[NeurIPS-2025]]
