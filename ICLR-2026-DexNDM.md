# DexNDM — Closing the Reality Gap for In-Hand Rotation via Joint-Wise Neural Dynamics

> **Venue:** ICLR 2026
> **Category:** Dexterous Manipulation
> **Trend tag:** Trend 6

## Approach diagram

```mermaid
flowchart LR
  Sim[Simulator dynamics] --> Comp[Per-joint composition]
  RT[Real-data correction<br/>seconds, not hours] --> NDM[Neural dynamics correction<br/>ONE per joint]
  NDM --> Comp
  Comp --> Hyb[Hybrid sim with realistic dynamics]
  Hyb --> Train[Policy training on hybrid sim]
  Train --> Pol[Policy that transfers to real]
```

## Problem
Sim-to-real transfer for dexterous in-hand manipulation has been dominated by heavy **domain randomization** — train on a wide distribution and hope the real robot is in it. Works, but brittle and tuning-heavy.

## Method
Model-based: for **each joint** of the dexterous hand, learn a **neural dynamics correction** that maps simulated to real dynamics. Trained on small amounts of real-world data (seconds, not hours), composed with the simulator during policy training. The **per-joint decomposition** keeps the correction learnable from limited data.

## Results
Sharply reduces the sim-to-real gap for in-hand rotation tasks, outperforming domain-randomization baselines with **far less training compute**.

## Significance
A concrete alternative to domain randomization for sim-to-real. The per-joint structure exploits the **physical locality** of hand dynamics and is likely to generalize to other contact-rich dexterous settings.

## Links
- ICLR 2026 listing

## Related pages
- [[EgoDex|ICLR-2026-EgoDex]]
- [[UniHM|ICLR-2026-UniHM]]
- [[RFS|ICLR-2026-RFS]]

← Back to [[ICLR-2026]]
