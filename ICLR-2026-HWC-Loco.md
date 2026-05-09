# HWC-Loco — Hierarchical Whole-Body Control for Robust Humanoid Locomotion

> **Venue:** ICLR 2026
> **Category:** Humanoid Control — Locomotion
> **Trend tag:** Robust RL / safety

## Approach diagram

```mermaid
flowchart LR
  Goal[Goal-tracking objective] --> Hier[Hierarchical policy]
  Safe[Human behavior norms +<br/>dynamic constraints] --> Hier
  Hier --> Robust[Robust optimization<br/>recovery from safety-critical states]
  Robust --> Act[Whole-body humanoid action]
```

## Problem
Humanoid locomotion policies trained in simulation often fail in safety-critical real-world states (slips, pushes, terrain transitions) and trade off task performance against safety in ad-hoc ways.

## Method
HWC-Loco reformulates whole-body locomotion policy learning as a robust optimization problem and uses a hierarchical policy that dynamically arbitrates between goal tracking and safety recovery. The arbitration is guided by human behavior norms and dynamic constraints, so the controller prioritizes recovery in unsafe states while retaining task performance otherwise.

## Results
Compared against state-of-the-art baselines across diverse terrains, robot structures, and locomotion tasks, in both simulation and on real humanoid hardware, with reported superior performance. (Specific numerical results not stated in abstract.)

## Significance
Makes safety recovery a first-class component of the policy hierarchy rather than a post-hoc filter. Complements promptable foundation-model approaches like [[BFM-Zero|ICLR-2026-BFM-Zero]] and language-conditioned humanoid control like [[Lang-To-Loco|ICLR-2026-Lang-To-Loco]] by focusing on the robustness axis.

## Links
- OpenReview: https://openreview.net/forum?id=3UE3Aatcjy

## Related pages
- [[BFM-Zero|ICLR-2026-BFM-Zero]]
- [[Lang-To-Loco|ICLR-2026-Lang-To-Loco]]
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]

← Back to [[ICLR-2026]]
