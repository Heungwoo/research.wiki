# UniFP — Unified Policy for Position and Force Control in Legged Loco-Manipulation

> **Venue:** CoRL 2025 **(Best Paper)** · **Authors:** Zhi, Li, Yin, Jia, Huang — BIGAI / BUPT
> **Category:** Dexterous / Whole-Body / Humanoid
> **Trend tag:** Force as first-class policy output

## Approach diagram

```mermaid
flowchart LR
  S[State + vision] --> POL[Unified policy]
  POL --> TGT[Target<br/>joint position + force]
  TGT --> CTRL[Low-level<br/>hybrid controller]
  CTRL --> R[Legged robot<br/>loco-manipulation]
```

## Problem
Contact-rich tasks (pushing doors, opening drawers, carrying loads while walking) require **force control**, but learned policies almost always output positions. Switching between position-mode and force-mode with hand-engineered logic is brittle, especially on legged platforms where loco and manipulation must be co-scheduled.

## Method
A **single learned policy** that outputs both position and force targets at every timestep; downstream control is a hybrid position/force controller. The policy learns when to "push with force" vs. "track position" without being told.

## Results
CoRL 2025 Best Paper award. Demonstrated on legged loco-manipulation tasks that standard position-only policies cannot complete.

## Significance
One of CoRL 2025's strongest signals that **contact and force are now first-class** in robot learning — alongside [[TA-VLA|CoRL-2025-TA-VLA]], DexSkin, and Tactile Beyond Pixels. Previous position-only paradigm was leaving capability on the table for anything contact-rich.

## Links
- CoRL 2025 awards: https://2025.corl.org/program/awards

## Related pages
- [[TA-VLA|CoRL-2025-TA-VLA]] · [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
