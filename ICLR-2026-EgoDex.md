# EgoDex — Learning Dexterous Manipulation from Large-Scale Egocentric Video

> **Venue:** Apple Machine Learning Research · **arXiv:** 2505.11709 · **ICLR 2026**
> **Category:** Data
> **Trend tag:** Trends 5 + 6

## Approach diagram

```mermaid
flowchart LR
  V[Apple Vision Pro<br/>worn by 100s of people] --> E[Egocentric video stream]
  V --> H[Built-in hand &<br/>finger trackers]
  E --> Pair[Paired data]
  H --> Pair
  Pair --> D[EgoDex dataset<br/>829 hours · 194 tabletop tasks<br/>shoelaces → laundry folding]
  D --> Pre[Dexterous-policy pretraining]
```

## Problem
Dexterous manipulation has historically been **data-starved**. Teleoperation with dexterous hands is slow, expensive, and produces unnatural trajectories. Human video is abundant but lacks the paired 3D hand and finger information that dexterous policies need.

## Method
Use **Apple Vision Pro** to collect **829 hours** of egocentric video paired with **dense, continuous 3D hand and finger tracking** (captured by the device's sensors). Data covers **194 tabletop tasks** ranging from tying shoelaces to folding laundry, performed by multiple people in their actual homes.

## Results
Pretraining on EgoDex produces significantly better dexterous policies than pretraining on existing teleop datasets, with particularly strong gains on **fine-grained multi-finger tasks**.

## Significance
Roughly an **order of magnitude larger** than any prior dexterous dataset. Captures natural variation (grip style, pose, speed) that teleop suppresses. Single biggest enabler of the "dexterity enters the data + RL era" trend ([[Survey|ICLR-2026-VLA-Manipulation-Survey]] §4). Vision Pro collection methodology hints at a new scaling path: **consumer AR/VR hardware as a dexterous-data pipeline**.

## Links
- arXiv: https://arxiv.org/abs/2505.11709
- Apple ML Research: https://machinelearning.apple.com/research/egodex
- OpenReview: https://openreview.net/forum?id=FFxkFMU89E

## Related pages
- [[UniHM|ICLR-2026-UniHM]] (consumer of EgoDex)
- [[DexNDM|ICLR-2026-DexNDM]] (sim-to-real for dexterity)
- [[RFS|ICLR-2026-RFS]] (residual RL for dexterity)

← Back to [[ICLR-2026]]
