# RealVLG-R1 — Large-Scale Real-World Visual-Language Grounding Benchmark for Robotic Perception and Manipulation

> **Venue:** CVPR 2026
> **Category:** Affordance / Grounding Benchmark + Model
> **Trend tag:** Trend 1
> **Affiliations:** Tongji

## Approach diagram

```mermaid
flowchart LR
  DATA["RealVLG-11B<br/>~165k images, ~1.3M annotations"] --> RL["R1-style RFT"]
  RL --> MODEL["RealVLG-R1 model"]
  IMG["real-world image"] --> MODEL
  LANG["language query"] --> MODEL
  MODEL --> MASK["object mask"]
  MODEL --> BBOX["bounding box"]
  MODEL --> GRASP["grasp pose"]
  MODEL --> CONTACT["contact point"]
```

## Problem

Manipulation grounding tasks (masks, bboxes, grasps, contact points) have historically been **siloed** — separate datasets, separate models. There has been no large-scale real-world dataset that **joints all four** under a single language-grounding interface.

## Method

- Build **RealVLG-11B** — ~165 000 real-world images with ~1.3 M annotations spanning masks, bboxes, grasp poses, and contact points, all with language descriptions.
- Train an **R1-style RFT model** (Reasoning-then-Response, with rule-based reward shaping) on the unified dataset.

## Results

The released model jointly predicts all four output modalities from natural language. Establishes baselines for cross-task grounding.

## Significance

RealVLG-R1 is the **CVPR-2026 grounding equivalent** of CVPR-2025's RoboSpatial — but with R1-style RFT training applied and four output modalities unified. Likely to become the standard grounding-benchmark dataset for VLA-adjacent perception, replacing per-task baselines.

## Links

- arXiv: [2603.14880](https://arxiv.org/abs/2603.14880)

## Related pages

- [[Embodied-R1|ICLR-2026-Embodied-R1]] · [[VLM4VLA|ICLR-2026-VLM4VLA]] · [[RoboSpatial|CVPR-2025-VLA-Manipulation-Survey]] (predecessor)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
