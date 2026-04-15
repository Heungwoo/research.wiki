# Progressive Stage-Aware Reinforcement for VLA Fine-Tuning

> **Venue:** ICLR 2026
> **Category:** RL for VLA
> **Trend tag:** Trend 3

## Approach diagram

```mermaid
flowchart LR
  T[Manipulation task] --> S1[Stage 1: REACH]
  S1 --> S2[Stage 2: GRASP]
  S2 --> S3[Stage 3: TRANSPORT]
  S3 --> S4[Stage 4: PLACE]
  S1 -.dense reward.-> R[Stage-specific reward signal]
  S2 -.dense reward.-> R
  S3 -.dense reward.-> R
  S4 -.dense reward.-> R
  R --> RL[Stable RL training<br/>offline or online]
```

## Problem
Naive RL on manipulation suffers from **sparse rewards** and **credit-assignment ambiguity**: the policy only learns which actions mattered at the end, and gradient signal for intermediate actions is noisy. Reward shaping helps but is typically task-specific.

## Method
Decompose manipulation into four canonical semantic stages: **Reach → Grasp → Transport → Place**. Each stage has its own dense reward criterion. Policy receives **stage-level rewards** during training → clear per-stage credit assignment. Works with both offline and online RL.

## Results
Stable RL training on tasks where sparse-reward RL fails outright; competitive performance with fewer training samples.

## Significance
Practical contribution that makes RL **tractable for generic manipulation** without requiring task-specific reward engineering. The Reach/Grasp/Transport/Place decomposition is generic enough to apply across most pick-and-place — the majority of benchmark manipulation.

## Links
- ICLR 2026 listing

## Related pages
- [[PLD|ICLR-2026-PLD]] (residual-RL alternative)
- [[VITA|ICLR-2026-VITA]] (reward modeling alternative)

← Back to [[ICLR-2026]] · Topic: [[RL]]
