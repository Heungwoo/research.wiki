# Vlaser — VLA with Synergistic Embodied Reasoning

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Reasoning-augmented
> **Trend tag:** Embodied reasoning · VLM→VLA initialization

## Approach diagram

```mermaid
flowchart LR
  Pre[VLM pretraining<br/>internet-scale] --> Init[Embodied-aware VLM init]
  D[Vlaser-6M<br/>spatial reasoning, grounding, QA, planning] --> Init
  Init --> VLA[VLA fine-tuning]
  VLA --> A[Action]
```

*See Figure 1 of the original paper for the authors' own architecture diagram (link below).*

## Problem
VLAs typically initialize from internet-pretrained VLMs, but the gap between web vision-language data and embodied control is large. Vlaser examines **how different VLM initializations affect supervised VLA fine-tuning**, and argues a foundation VLM tuned for embodied reasoning bridges the domain shift better than a generic VLM.

## Method
Vlaser is a foundation VLM trained on **Vlaser-6M**, a 6M-sample dataset spanning embodied spatial reasoning, embodied grounding, embodied QA, and task planning. The same backbone is then used as the initialization for VLA policy learning, so high-level reasoning skills transfer into low-level control.

## Results
- SOTA across embodied reasoning benchmarks (spatial reasoning, grounding, QA, planning)
- SOTA on the **WidowX** simulation benchmark
- Competitive on the **Google Robot** benchmark
- Specific percentage numbers are (not stated in abstract).

Authors plan to release weights, data pipeline, and the full Vlaser-6M dataset.

## Significance
Treats the VLM→VLA initialization itself as the design lever — orthogonal to architectural innovations like [[HybridVLA|ICLR-2026-HybridVLA]] or [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]. Provides empirical evidence that **embodied-aware pretraining** is a load-bearing axis for VLA quality, alongside [[Embodied R1|ICLR-2026-Embodied-R1]] and [[OneTwoVLA|ICLR-2026-OneTwoVLA]].

## Links
- OpenReview: https://openreview.net/forum?id=8xTDnj39Ti

## Related pages
- [[OneTwoVLA|ICLR-2026-OneTwoVLA]]
- [[InstructVLA|ICLR-2026-InstructVLA]]
- [[Embodied R1|ICLR-2026-Embodied-R1]]

← Back to [[ICLR-2026]]
