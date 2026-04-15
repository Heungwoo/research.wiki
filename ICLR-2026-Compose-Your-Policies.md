# Compose Your Policies! — Test-Time Distribution-Level Composition

> **Venue:** ICLR 2026
> **Category:** Training / Test-Time
> **Trend tag:** Training (compositional)

## Approach diagram

```mermaid
flowchart LR
  P1[Policy 1<br/>diffusion or flow] --> S1[Score 1]
  P2[Policy 2] --> S2[Score 2]
  P3[Policy K] --> S3[Score K]
  S1 --> CO[Convex optimization<br/>over score combinations]
  S2 --> CO
  S3 --> CO
  CO --> Best[Best combination<br/>per task / per sample]
  Best --> Out[Composed action<br/>NO retraining]
```

## Problem
Given multiple trained diffusion or flow-matching policies (e.g., one per task or embodiment), how to combine them **without retraining**? Ensembling that averages outputs gives suboptimal combinations; what's needed is principled composition at the **distribution** level.

## Method
Formulate composition as a **convex optimization problem over score functions**: given K policies, solve for a combination of their scores that optimizes a task-specific criterion. A **test-time search** finds the combination. Both diffusion and flow-based policies supported.

## Results
Consistent performance improvements over any single base policy on standard manipulation benchmarks — **without additional training**.

## Significance
Opens a third axis for improving policies (beyond "train more" and "train differently"): squeeze gains out of policies you already have by **composing at inference**. Practical for deployment too — keep a library of specialized policies and compose per task.

## Links
- ICLR 2026 listing

## Related pages
- [[π0.6|ICLR-2026-pi06]] (flow-based policy candidate)
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] (diffusion-based policy candidate)

← Back to [[ICLR-2026]] · Topic: [[RL]] *(adjacent — test-time composition)*
