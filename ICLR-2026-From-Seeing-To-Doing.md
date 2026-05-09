# From Seeing to Doing — Spatial Reasoning Bridge for VLA

> **Venue:** ICLR 2026
> **Category:** Embodied reasoning · Spatial CoT
> **Trend tag:** Reasoning / decision bridge

## Approach diagram

```mermaid
flowchart LR
  Img[Image + instruction] --> SR[Spatial reasoning step<br/>intermediate spatial representation]
  SR --> SCA[Self-consistency alignment<br/>coords ↔ visual signals]
  SCA --> Act[Manipulation policy / action]
```

## Problem
General-purpose VLMs underlie most VLA models, but their zero-shot manipulation performance is fragile because embodied datasets are scarce and heterogeneous. The paper argues the missing link between "seeing" and "doing" is an intermediate **spatial-reasoning** stage that gives the policy fine-grained guidance.

## Method
FSD is a VLM trained to produce intermediate spatial representations — a spatial chain-of-thought — before action. Two ingredients: (1) a **self-consistency alignment** objective that ties predicted spatial coordinates to visual evidence during training, and (2) a **hierarchical data pipeline** that constructs spatial-reasoning supervision from heterogeneous embodied data sources.

## Results
- 8 spatial-reasoning / embodied-reference benchmarks: leading scores (specific per-benchmark numbers not stated in abstract).
- **SimplerEnv:** 40.6% success.
- **Real-world:** 72% across 8 tasks.
- Reported to outperform the strongest baseline by ~30%.

## Significance
Positions spatial reasoning as the explicit interface between perception and action — an alternative to monolithic VLA fine-tuning and to pointing-only intermediates like [[Embodied-R1|ICLR-2026-Embodied-R1]]. Suggests that scaling **reasoning supervision** (not just trajectories) is a viable axis for VLA generalization.

## Links
- OpenReview: <https://openreview.net/forum?id=yngvAamNQi>

## Related pages
- [[Embodied-R1|ICLR-2026-Embodied-R1]]
- [[OmniEVA|ICLR-2026-OmniEVA]]
- [[RoboInter|ICLR-2026-RoboInter]]

← Back to [[ICLR-2026]]
