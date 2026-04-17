# Visual Imitation Enables Contextual Humanoid Control

> **Venue:** CoRL 2025 **(Best Student Paper)** · **Authors:** Allshire, Choi, Zhang, McAllister, Kanazawa, Malik, Abbeel et al. — Berkeley BAIR
> **Category:** Humanoid / Whole-Body
> **Trend tag:** Human video → humanoid skills

## Approach diagram

```mermaid
flowchart LR
  V[Internet videos<br/>of everyday human activities] --> P[Pose estimation<br/>+ retargeting]
  P --> SIM[Simulated humanoid<br/>tracking retargeted motion]
  SIM --> DIST[Distill into<br/>context-aware policy]
  DIST --> REAL[Real humanoid]
```

## Problem
Humanoid control has been trained mostly on teleoperation or curated motion-capture. Internet-scale **everyday human video** is the obvious next data source, but retargeting to a humanoid and closing the sim-to-real gap at scale hadn't been shown convincingly.

## Method
Real-to-sim-to-real pipeline: mine internet videos → estimate human pose → retarget into a simulated humanoid → distill the tracking behavior into a **contextual** whole-body policy that conditions on visual context, not just target motion. Deployed on real humanoid hardware.

## Results
CoRL 2025 Best Student Paper. Contextual whole-body control emergent from everyday video — not just sit/walk/stand, but activity-appropriate postures.

## Significance
First credible demonstration at scale that **humanoid skills can be unlocked from everyday internet video**. Slots into the CoRL 2025 trend of human video as the default cross-embodiment data source ([[DexUMI|CoRL-2025-DexUMI]], UniSkill, ImMimic, [[X-Sim|CoRL-2025-X-Sim]]) and foreshadows ICLR 2026's [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]] and [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]].

## Links
- CoRL 2025 awards: https://2025.corl.org/program/awards

## Related pages
- [[DexUMI|CoRL-2025-DexUMI]] · [[X-Sim|CoRL-2025-X-Sim]] · [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
