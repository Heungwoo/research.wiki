# WholeBodyVLA — Unified Latent VLA for Whole-Body Loco-Manipulation

> **Venue:** ICLR 2026 · **GitHub:** [OpenDriveLab/WholebodyVLA](https://github.com/OpenDriveLab/WholebodyVLA)
> **Category:** VLA Architecture — Humanoid
> **Trend tag:** Trend 6

## Approach diagram

```mermaid
flowchart LR
  V[Vision] --> VLA[VLA backbone]
  L[Language instruction] --> VLA
  VLA --> Z[Unified latent<br/>captures loco↔manip correlation]
  Z --> Base[Base posture]
  Z --> Legs[Leg trajectories]
  Z --> Arms[Arm motions]
  Z --> Hands[Hand grasps]
  Base --> Coord[Coordinated whole-body action]
  Legs --> Coord
  Arms --> Coord
  Hands --> Coord
```

## Problem
Humanoid robots must coordinate **locomotion (legs)** and **manipulation (arms)** simultaneously. Bending to pick up an object requires concurrent base posture, leg balance, and hand trajectory control. Tabletop-only manipulation VLAs assume a fixed base and cannot directly handle this.

## Method
A **unified latent space** that covers the full humanoid body — base, legs, arms, hands — all decoded from a single VLA-produced latent. The latent is designed to capture **correlations between locomotion and manipulation** (e.g., forward lean for reaching ↔ specific leg configurations). Trained on paired loco-manipulation data.

## Results
Successfully executes coordinated whole-body tasks (reaching low, stepping while manipulating, bimanual loco-manipulation) on humanoid platforms.

## Significance
Extends the generalist-VLA recipe to whole-body humanoid control — historically a separate sub-field. Strongest signal that humanoid loco-manipulation can be tackled with the same VLA toolkit as tabletop manipulation, not a separate methodology.

## Links
- GitHub: https://github.com/OpenDriveLab/WholebodyVLA

## Related pages
- [[UniHM|ICLR-2026-UniHM]] (dexterous-hand counterpart)

← Back to [[ICLR-2026]]
