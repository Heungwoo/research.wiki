# HinFlow — Translating Flow to Policy via Hindsight Online Imitation

> **Venue:** ICLR 2026 · **OpenReview:** dQ6d5bgXtM
> **Category:** Imitation Learning — Hierarchical / pixel-flow planner
> **Trend tag:** Cross-embodiment video pretraining / hindsight relabeling

## Approach diagram

```mermaid
flowchart LR
  Vid[Cross-embodiment video] --> Flow[2D point-flow planner<br/>high-level goals]
  Flow --> Low[Goal-conditioned<br/>low-level policy]
  Low --> Roll[Online rollouts]
  Roll --> Hind[Hindsight relabel<br/>achieved outcome = goal]
  Hind --> Low
```

## Problem
Pixel / point flows trained on cross-embodiment human and robot video make strong **high-level planners**, but turning their predictions into reliable **low-level robot actions** is hard: naive imitation throws away failed rollouts and the planner-policy gap accumulates.

## Method
**HinFlow** uses 2D point flows as the high-level planner and improves the low-level policy through a three-step online loop: (1) collect rollouts with the current policy, (2) **retrospectively relabel** high-level goals from the actually-achieved outcomes, (3) update a goal-conditioned imitation policy on the relabeled trajectories. Failed attempts become successful demonstrations for whatever they did achieve.

## Results
Reports **>2x performance improvement** over the base policy across manipulation tasks in simulation and on real robots, and "significantly outperforms existing methods" (specific benchmarks and exact numbers not stated in abstract). Demonstrated for policies bootstrapped from planners trained on cross-embodiment video.

## Significance
A practical bridge between the **video-pretrained flow planner** trend (cf. [[Human Video Pretraining|ICLR-2026-Human-Video-Pretraining]], [[EgoDex|ICLR-2026-EgoDex]]) and deployable robot policies. Hindsight relabeling reframes the planner-policy gap as free training signal rather than failure.

## Links
- OpenReview: https://openreview.net/forum?id=dQ6d5bgXtM

## Related pages
- [[Flow Matching Policy Gradients|ICLR-2026-Flow-Matching-PG]] (on-policy flow RL)
- [[Guided Flow Policy|ICLR-2026-Guided-Flow-Policy]]
- [[Human Video Pretraining|ICLR-2026-Human-Video-Pretraining]]
- [[EgoDex|ICLR-2026-EgoDex]]

← Back to [[ICLR-2026]] · Topic: [[RL]]
