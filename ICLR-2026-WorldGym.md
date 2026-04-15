# WorldGym — World Model as an Environment for Policy Evaluation

> **Venue:** ICLR 2026
> **Category:** Benchmark
> **Trend tag:** Trend 8 (evaluation)

## Approach diagram

```mermaid
flowchart LR
  Pol[Policy under test] --> Act[Action]
  Act --> WM[Action-conditioned<br/>video world model]
  WM --> NF[Generated next frame]
  NF --> Pol
  NF --> Judge[VLM-derived reward / progress]
  Judge --> Score[Final policy score]
```

## Problem
Physics simulators are the standard substrate for large-scale policy evaluation, but building them is engineering-heavy and they struggle with deformable, cluttered, long-horizon scenes. Alternatively, evaluate inside a **learned world model** — but closed-loop policy rollouts inside a generative model are non-trivial as a simulation substitute.

## Method
Use an **action-conditioned video world model** as the evaluation environment. Policy emits actions → world model generates next frame → loop repeats. Rewards computed by a **VLM** that inspects the generated sequence for task progress. **No physics simulator required.**

## Results
Policy rankings produced by WorldGym correlate with rankings in physics simulators and (to the extent tested) with real-robot performance.

## Significance
Fully generative evaluation pipeline: **world model + VLM reward**. If validity holds at scale, this is the substrate on which next-generation VLA RL fine-tuning can happen — no simulator engineering required.

## Links
- ICLR 2026 listing

## Related pages
- [[RoboArena ∞|ICLR-2026-RoboArena]]
- [[Ctrl-World|ICLR-2026-Ctrl-World]]
- [[VLA-RFT|ICLR-2026-VLA-RFT]]

← Back to [[ICLR-2026]]
