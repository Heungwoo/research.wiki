# DexUMI — Universal Manipulation Interface for Dexterous Hands

> **Venue:** CoRL 2025 **(Oral, Best Paper Finalist)** · **Authors:** Xu, Zhang, Hou et al. — Stanford / Columbia · **arXiv:** [2505.21864](https://arxiv.org/abs/2505.21864)
> **Category:** Dexterous Manipulation / Data
> **Trend tag:** Human hand as a universal interface

## Approach diagram

```mermaid
flowchart LR
  H[Human wears<br/>sensorized glove] --> D[Teleop-free<br/>data collection]
  D --> TRAJ[Finger pose + force traces]
  TRAJ --> RET[Retarget to<br/>robot hand]
  RET --> POL[Dex manipulation<br/>policy]
```

## Problem
Collecting dexterous-hand data is painful: teleop rigs are brittle, motion-capture is indoor-only, and humans naturally have different hand morphology from any robot gripper. You want **hours of diverse dex demonstrations** but there's no scalable recorder.

## Method
**DexUMI** makes the **human hand itself the universal manipulation interface**: a wearable, sensorized glove records finger kinematics and (implied) contact as the human goes about tasks. The recorded traces are retargeted to a robot hand. No teleop, no mocap room.

## Results
Best Paper Finalist. Demonstrates that a single glove-based interface produces training data usable across different robot hand morphologies for a range of dexterous tasks.

## Significance
Paired with the Best Student Paper on humanoid control from video, DexUMI cements **wearable human capture as the scalable dex-data strategy**. Slots into ICLR 2026's dex thread via [[DexNDM|ICLR-2026-DexNDM]], [[UniHM|ICLR-2026-UniHM]], [[RFS|ICLR-2026-RFS]], and [[EgoDex|ICLR-2026-EgoDex]].

## Links
- arXiv: https://arxiv.org/abs/2505.21864

## Related pages
- [[Visual Imitation → Humanoid|CoRL-2025-Visual-Imitation-Humanoid]]
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
