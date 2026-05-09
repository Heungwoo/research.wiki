# DexMove — Tactile-Guided Non-Prehensile Dexterous Manipulation

> **Venue:** ICLR 2026
> **Category:** Dexterous Manipulation — Non-Prehensile / Tactile
> **Trend tag:** Tactile / contact-rich

## Approach diagram

```mermaid
flowchart LR
  Sim[Sim pipeline:<br/>physically plausible wrist–finger trajectories] --> Data[Training data]
  Wear[Wearable tactile glove<br/>multi-finger contact from humans] --> Data
  Data --> Flow[Flow-based policy<br/>real-time wrist+finger control]
```

## Problem
Non-prehensile manipulation (pushing, sliding, pivoting without enclosure grasps) with multi-fingered dexterous hands is largely unexplored. Existing dexterous learning focuses on grasping and lacks data and policies that synergize wrist motion with finger contacts.

## Method
DexMove combines (1) a scalable simulation pipeline that produces physically plausible wrist–finger trajectories and (2) a wearable device with vision-based tactile sensors that captures multi-finger contact from human demonstrations. A flow-based policy learns real-time, synergistic wrist–finger control unifying coarse arm motion with fine fingertip contact.

## Results
- 77.8% real-world success across six varied objects.
- Outperforms ablated baselines by 36.6%; reports nearly 300% improvement over baseline methods.
- Extends to language-conditioned long-horizon tasks (object sorting, desktop tidying).

## Significance
Opens the non-prehensile regime for dexterous hands by treating wrist and fingers as a coupled control problem rather than two separate stages, and by bringing real tactile data into the loop via a wearable. Complements grasp-centric work like [[DemoGrasp|ICLR-2026-DemoGrasp]] and [[DexNDM|ICLR-2026-DexNDM]].

## Links
- OpenReview: https://openreview.net/forum?id=dT3ZciXvNX

## Related pages
- [[DemoGrasp|ICLR-2026-DemoGrasp]]
- [[DexNDM|ICLR-2026-DexNDM]]
- [[DexUMI|CoRL-2025-DexUMI]]

← Back to [[ICLR-2026]]
