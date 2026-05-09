# VER — Vision Expert Transformer with Foundation Distillation and Dynamic Routing

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Visual encoder / MoE
> **Trend tag:** Visual representation / parameter-efficient adaptation

## Approach diagram

```mermaid
flowchart LR
  VFMs[Multiple vision foundation models<br/>SigLIP · DINOv2 · SAM · ...] --> DISTILL[Distill into vision expert library]
  DISTILL --> LIB[Vision expert library]
  LIB --> ROUTE[Patchwise router<br/>< 0.4% params<br/>Curriculum Top-K Annealing]
  Img[Image patches] --> ROUTE
  ROUTE --> ACT[Activated experts → robot policy]
```

## Problem
Single vision foundation models each have blind spots — SigLIP for semantics, DINOv2 for geometry, SAM for segmentation, etc. Naively concatenating their features is heavy and not task-adaptive. VER asks how to consolidate many VFMs into one backbone whose experts are **dynamically selected** per task and per image patch.

## Method
Two phases:
1. **Pre-training:** distill multiple VFMs into a unified **vision expert library**.
2. **Fine-tuning:** train a lightweight router (**< 0.4% of parameters**) that selects task-appropriate experts per patch.

The router uses **Patchwise Expert Routing with Curriculum Top-K Annealing**, gradually tightening the number of experts activated per patch during training to balance flexibility and precision.

## Results
- Evaluated on **17 diverse robotic tasks** with multiple policy heads, achieving state-of-the-art performance.
- Reduces large-norm outliers in task-irrelevant regions (e.g., backgrounds).
- Concentrates compute on task-critical areas. (Specific success-rate numbers not stated in abstract.)

## Significance
Sits at the intersection of **MoE** and **VLA visual encoders**: instead of picking one VFM, the policy learns *which* foundation model to listen to *where* in the image. Parameter-efficient adaptation (router only) makes this practical to deploy across many tasks. Complements the multi-encoder fusion seen in π₀-class systems and the spatial-encoder push of [[Spatial Forcing|ICLR-2026-Spatial-Forcing]].

## Links
- OpenReview: https://openreview.net/forum?id=aoorNQFpM6

## Related pages
- [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]] — hierarchical MoE
- [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] — spatial visual encoders
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
