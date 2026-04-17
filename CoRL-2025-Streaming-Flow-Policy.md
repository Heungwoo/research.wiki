# Streaming Flow Policy

> **Venue:** CoRL 2025 *(Oral, Best Paper Finalist)* · **arXiv:** [2505.21851](https://arxiv.org/abs/2505.21851)
> **Category:** Flow / Diffusion Policies
> **Trend tag:** Trajectory streaming

## Approach diagram

```mermaid
flowchart LR
  O[Observation ot] --> F[Flow trajectory<br/>long horizon]
  F -- window 1 --> C1[Action chunk 1]
  F -- window 2 --> C2[Action chunk 2]
  F -- window 3 --> C3[Action chunk 3]
  C1 & C2 & C3 --> EXEC[Streamed execution]
```

## Problem
Chunked flow/diffusion policies regenerate an action chunk from scratch each inference cycle. This wastes compute (most of the trajectory is predictable) and causes discontinuities at chunk boundaries.

## Method
**Streaming Flow Policy** reframes the action chunk as a *window on a longer flow trajectory*. A single flow field is trained to generate a long-horizon action sequence; at runtime, the policy streams by extending and re-conditioning the same trajectory rather than regenerating.

## Results
CoRL 2025 Oral and Best Paper Finalist. Drops inference latency and handles drift gracefully across chunk boundaries.

## Significance
Part of the CoRL 2025 **trajectory-streaming** trend alongside **SAIL** and **DemoSpeedup**. Makes the "chunk boundary problem" obsolete for flow-matching policies. Related to ICLR 2026's runtime-efficiency work ([[FASTER|ICLR-2026-FASTER]], [[OmniSAT|ICLR-2026-OmniSAT]], [[HyperVLA|ICLR-2026-HyperVLA]]).

## Links
- arXiv: https://arxiv.org/abs/2505.21851

## Related pages
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
