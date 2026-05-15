# VIRAL — Visual Sim-to-Real at Scale for Humanoid Loco-Manipulation

> **Venue:** CVPR 2026
> **Category:** Humanoid Loco-Manipulation / Sim-to-Real
> **Trend tag:** Trend 2 (humanoid sub-cluster)
> **Affiliations:** NVIDIA + UC Berkeley + CMU + UT Austin + CUHK

## Approach diagram

```mermaid
flowchart LR
  SIM["simulator with privileged state"] --> TEACHER["RL teacher<br/>privileged-state policy"]
  TEACHER --> ROLL["expert rollouts"]
  ROLL --> STUDENT["student policy<br/>vision-only"]
  TILED["tiled-rendering vision pipeline"] --> STUDENT
  STUDENT --> DEPLOY["zero-shot Unitree G1<br/>54 cycles"]
```

## Problem

Humanoid loco-manipulation in the real world is bottlenecked by the **sim-to-real gap on visual observations**. RL policies trained on rendered images often fail to transfer; policies trained on raw images do not learn fast enough.

## Method

Standard teacher-student with two scaling refinements:

- **Privileged-state RL teacher** — trained in simulation with full state access; produces strong reference rollouts.
- **Tiled-rendering student** — visual student policy trained on a tile-rendered version of the simulator at scale, which lets training run with high throughput and high diversity.
- The student is the only model deployed; the teacher exists only to provide rollouts.

## Results

**54 zero-shot cycles** on Unitree G1 humanoid — substantial real-world deployment evidence on a commercially available humanoid platform.

## Significance

VIRAL is the **infrastructure** half of CVPR 2026's humanoid cluster. The companion paper [[Open-Sim-to-Real|CVPR-2026-Open-Sim-to-Real]] (same lab affiliations) is the **methods** half, attacking articulated-object loco-manipulation. Together they push humanoid sim-to-real to a level where commercially available platforms (Unitree G1) can be trained at scale.

## Links

- arXiv: [2511.15200](https://arxiv.org/abs/2511.15200)
- Project: `viral-humanoid.github.io`

## Related pages

- [[Open-Sim-to-Real|CVPR-2026-Open-Sim-to-Real]] (companion paper)
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] · [[Visual Imitation → Humanoid|CoRL-2025-Visual-Imitation-Humanoid]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
