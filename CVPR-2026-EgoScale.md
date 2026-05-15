# EgoScale — Scaling Dexterous Manipulation from Egocentric Human Data

> **Venue:** CVPR 2026
> **Category:** Egocentric data scaling / Dexterous
> **Trend tag:** Trend 5
> **Affiliations:** NVIDIA GEAR

## Approach diagram

```mermaid
flowchart LR
  EGO["20kh egocentric video"] --> LABEL["action-label via<br/>hand-pose extractor"]
  LABEL --> EGOSCALE["EgoScale dataset"]
  EGOSCALE --> MID["lightweight aligned<br/>human-robot mid-training"]
  ROBOT["robot data"] --> MID
  MID --> VLA["VLA (used by GR00T N1.7)"]
  VLA --> SCALE_LAW["log-linear scaling law<br/>ego-data volume vs. val loss"]
```

## Problem

How much ego video do you actually need before robot performance improves? Prior work (a few hundred to a few thousand hours) was inconclusive on the scaling curve. **EgoScale builds the dataset and runs the experiment.**

## Method

- Curate **20 000+ hours of action-labeled egocentric human video** (>20× prior ego-video efforts).
- Implement a **lightweight aligned human-robot mid-training** stage between human-only pretraining and robot fine-tuning.
- Fit a **log-linear scaling law** relating ego-data volume to downstream validation loss.

## Results

**Log-linear improvement** in validation loss with ego-video volume — the first quantitative scaling law for ego→robot pretraining at this scale. The dataset is the data delta that distinguishes **[[GR00T N1.7|Review-GR00T-Series]]** from N1.6 — N1.7's release notes credit EgoScale as the source of its generalization improvements.

## Significance

EgoScale's scaling law is the strongest empirical case that **the next 10× of robot data is ego video**. The 20 kh dataset is the resource; the law is the proof; the GR00T N1.7 deployment is the validation. Together with [[UniDex|CVPR-2026-UniDex]] and [[EgoVLA|CVPR-2026-EgoVLA]], CVPR 2026 hosts the trio that establishes ego-video pretraining as the dominant 2026 data strategy.

## Links

- arXiv: [2602.16710](https://arxiv.org/abs/2602.16710)
- Project: NVIDIA GEAR EgoScale page

## Related pages

- [[GR00T series review|Review-GR00T-Series]] — N1.7 backbone
- [[Cross-Embodiment review|Review-Cross-Embodiment]] · [[Dexterous Manipulation review|Review-Dexterous-Manipulation]]
- [[EgoDex|ICLR-2026-EgoDex]] · [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]] · [[UniDex|CVPR-2026-UniDex]] · [[EgoVLA|CVPR-2026-EgoVLA]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
