# MetaVLA — Unified Meta Co-Training for Efficient Embodied Adaptation

> **Venue:** ICLR 2026
> **Category:** VLA Training — Post-training / adaptation
> **Trend tag:** Efficient adaptation · meta-learning

## Approach diagram

```mermaid
flowchart LR
  VLA[Pretrained VLA<br/>backbone-agnostic] --> Meta[Context-Aware Meta Co-Training<br/>Attentive Neural Process]
  Tasks[Multiple target tasks + auxiliary tasks] --> Meta
  Meta --> Adapt[Single fine-tune phase]
  Adapt --> Out[Adapted VLA<br/>no extra inference cost]
```

*See Figure 1 of the original paper for the authors' own architecture diagram (link below).*

## Problem
Adapting a VLA to new tasks usually means per-task fine-tuning, which is computationally expensive and yields models that generalize poorly to siblings of the trained task. MetaVLA targets this post-training inefficiency.

## Method
**Context-Aware Meta Co-Training (CAMC):** consolidates multiple target tasks (plus auxiliary in-domain tasks) into a **single fine-tuning phase**. A lightweight meta-learning module derived from **Attentive Neural Processes** enables rapid context-conditioned adaptation. The framework is **backbone-agnostic** and adds **no inference-time cost or architectural modification**.

## Results
On **LIBERO**:
- **+8.0%** over OpenVLA on long-horizon tasks
- **−69%** training steps (240K → 75K)
- **−76%** GPU time

## Significance
Reframes VLA adaptation as a meta-learning problem rather than a fresh fine-tune per task — a complementary axis to architectural papers like [[HybridVLA|ICLR-2026-HybridVLA]]. Sits alongside [[FASTER|ICLR-2026-FASTER]], [[HyperVLA|ICLR-2026-HyperVLA]] and other 2026 work that treats *training/adaptation efficiency* as a first-class concern, not just an afterthought.

## Links
- OpenReview: https://openreview.net/forum?id=E1K2Ph3LtS

## Related pages
- [[HyperVLA|ICLR-2026-HyperVLA]]
- [[FASTER|ICLR-2026-FASTER]]
- [[Hybrid Training|ICLR-2026-Hybrid-Training]]
- [[LBM Cotraining|ICLR-2026-LBM-Cotraining]]

← Back to [[ICLR-2026]]
