# Self-Refining VLM (ARMOR) — Failure Detection and Reasoning

> **Venue:** ICLR 2026
> **Category:** Embodied reasoning · Failure detection
> **Trend tag:** Self-refinement / heterogeneous supervision

## Approach diagram

```mermaid
flowchart LR
  Obs[Robot observation] --> M[VLM]
  M -->|iterate| M2[Predict detection + reasoning<br/>conditioned on past outputs]
  M2 --> Sel[Self-certainty selection<br/>over multiple trajectories]
  Sel --> Out[Failure label + rationale]
```

## Problem
Real-world robot failures are subtle, combinatorial, and hard to enumerate — closed-set classifiers underfit them, and dense reasoning annotations are expensive. The paper targets failure detection **and** natural-language reasoning under heterogeneous, mostly-sparse supervision.

## Method
ARMOR formulates failure detection + reasoning as an iterative **self-refinement** process: at each step the VLM predicts a detection outcome and a natural-language rationale conditioned on its prior outputs. Training mixes large-scale **sparse binary** failure labels with small-scale **rich reasoning** annotations, optimized via offline + online imitation. At inference, multiple refinement trajectories are sampled and a **self-certainty** metric selects the final prediction.

## Results
- Up to **30%** improvement in detection rate over prior methods.
- Up to **100%** improvement on reasoning quality (LLM fuzzy-match score).
- Robust to heterogeneous supervision; reasons beyond predefined failure modes.

## Significance
Two ideas worth noting: (i) treating failure detection as an iterative **language-conditioned** process rather than a one-shot classifier, and (ii) reusing the cheap-but-large pool of binary outcome labels alongside small reasoning sets. A practical complement to VLA introspection systems and a candidate runtime monitor for deployed policies.

## Links
- OpenReview: <https://openreview.net/forum?id=jr9hGWQioP>

## Related pages
- [[Embodied-R1|ICLR-2026-Embodied-R1]]
- [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]

← Back to [[ICLR-2026]]
