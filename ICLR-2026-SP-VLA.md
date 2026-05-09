# SP-VLA — Joint Model Scheduling and Token Pruning for VLA Acceleration

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Efficiency
> **Trend tag:** Efficiency / real-time deployment

## Approach diagram

```mermaid
flowchart LR
  Obs[Observation + Instruction] --> SCH[Action-aware scheduler]
  SCH -- deliberative --> VLA[Full VLA model]
  SCH -- intuitive --> LIGHT[Lightweight generator]
  Obs --> TP[Spatio-semantic dual-aware<br/>token pruning]
  TP --> VLA
  VLA --> ACT[Action]
  LIGHT --> ACT
```

## Problem
VLA models are too compute-heavy for real-time deployment. SP-VLA targets two redundancies that prior acceleration work treats in isolation: **temporal redundancy** in the sequential action stream (many steps do not require full reasoning) and **spatial redundancy** in visual tokens (most patches are background).

## Method
Two cooperating components:
- **Action-aware scheduling** classifies each step as *deliberative* (routed to the full VLA) or *intuitive* (routed to a lightweight generator), giving frequency-adaptive execution.
- **Spatio-semantic dual-aware token pruning** classifies visual tokens as spatial vs. semantic and prunes them by combined importance, retaining task-salient detail.

## Results
- **1.5× lossless acceleration on LIBERO**, **2.4× on SimplerEnv**.
- Inference frequency / latency improves **2.2× on SimplerEnv**, **1.4× on LIBERO**.
- Up to **6%** average performance improvement over base VLAs.

## Significance
Combines two efficiency axes that are usually attacked separately — model-level scheduling (cf. dual-system VLAs) and token-level pruning (cf. [[Action-aware Dynamic Pruning|ICLR-2026-Action-Aware-Pruning]]). The action-typing scheduler is a lightweight alternative to full hierarchical System-1/System-2 designs, and the joint formulation argues that temporal and spatial redundancy compound multiplicatively at deployment.

## Links
- OpenReview: https://openreview.net/forum?id=RwdGIIjPlC

## Related pages
- [[Action-aware Dynamic Pruning|ICLR-2026-Action-Aware-Pruning]] — token-level efficiency
- [[AutoQVLA|ICLR-2026-AutoQVLA]] — channel-aware quantization
- [[FASTER|ICLR-2026-FASTER]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
