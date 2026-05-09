# Guided Flow Policy — Offline RL from High-Value Actions

> **Venue:** ICLR 2026 · **OpenReview:** EBjy1rmpv0
> **Category:** RL for VLA — Offline RL with flow-matching policies
> **Trend tag:** Flow-matching policies / value-weighted BC

## Approach diagram

```mermaid
flowchart LR
  Data[Offline dataset] --> FM[Multi-step<br/>flow-matching policy]
  FM --> Distill[Distilled<br/>one-step actor]
  Distill --> WBC[Weighted BC on<br/>high-value actions]
  Crit[Critic / advantage] --> WBC
  FM -. constrain .-> Distill
  WBC --> Distill
```

## Problem
Standard offline-RL behavior regularization treats every dataset action equally, so the policy clones low-value transitions just as much as high-value ones. Flow-matching policies model the dataset distribution well but, on their own, inherit this **unselective** imitation.

## Method
**GFP** couples a **multi-step flow-matching policy** with a **distilled one-step actor** that mutually guide each other: the actor uses **weighted behavior cloning** to focus on high-advantage actions, while the flow policy constrains the actor to stay close to the dataset's best transitions. The critic provides the advantage weights; the flow side keeps the actor in-distribution.

## Results
Reports state-of-the-art performance across **144 state- and pixel-based tasks** spanning **OGBench, Minari, and D4RL**, with substantial gains specifically on suboptimal datasets and challenging tasks (specific per-benchmark numbers not stated in abstract).

## Significance
Shows that the flow-matching policy class — increasingly common in VLAs — is a strong fit for **offline RL** when paired with value-weighted distillation. Complements on-policy [[Flow Matching Policy Gradients|ICLR-2026-Flow-Matching-PG]] on the offline side, and is a candidate plug-in for offline post-training of flow / diffusion VLAs like [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]].

## Links
- OpenReview: https://openreview.net/forum?id=EBjy1rmpv0

## Related pages
- [[Flow Matching Policy Gradients|ICLR-2026-Flow-Matching-PG]]
- [[Flow-To-Policy|ICLR-2026-Flow-To-Policy]]
- [[VLA-RFT|ICLR-2026-VLA-RFT]]

← Back to [[ICLR-2026]] · Topic: [[RL]]
