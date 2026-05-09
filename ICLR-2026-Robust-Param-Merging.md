# Robust Parameter Merging — Weight-Interpolated VLA Fine-tuning

> **Venue:** ICLR 2026
> **Category:** VLA Training — Adaptation / robustness
> **Trend tag:** Continual learning / robust fine-tuning

## Approach diagram

```mermaid
flowchart LR
  PT[Pretrained VLA weights θ_pre] --> MERGE[Linear interpolation<br/>θ = α·θ_ft + (1-α)·θ_pre]
  FT[Fine-tuned weights θ_ft] --> MERGE
  MERGE --> POL[Merged policy:<br/>new task + retained generalization]
```

## Problem
Generalist VLAs fine-tuned on a small set of new-task demonstrations tend to **overfit and lose pre-training capabilities**. The forgetting is severe enough that the fine-tuned policy underperforms the pre-trained one on out-of-distribution variations of the same new task.

## Method
**Weight interpolation** between the fine-tuned model and its pre-trained predecessor — a linear combination in parameter space (model souping / task-arithmetic style applied to VLA policies). The merged checkpoint inherits new-task skills from the fine-tuned weights and retains broad competencies from the pre-trained weights. Extends to **continual learning** of multiple skills without sacrificing prior ones. (Specific interpolation coefficients and weighting schemes not stated in abstract.)

## Results
- The merged model **outperforms both the pre-trained and fine-tuned models on out-of-distribution variations** of the new task.
- Supports continual addition of skills without sacrificing previously learned generalist abilities. (Specific numbers not stated in abstract.)

## Significance
Brings the well-studied **model-merging** line (model soups, task vectors) into the VLA setting and shows it cleanly addresses the overfitting/forgetting tradeoff that plagues small-demo fine-tuning. A weight-space counterpart to distribution-space methods like [[Align-Then-Steer|ICLR-2026-Align-Then-Steer]] — both target the same problem (adapt without forgetting) but via different mechanisms.

## Links
- OpenReview: https://openreview.net/forum?id=uWJwQ5SZoM

## Related pages
- [[Align-Then-Steer|ICLR-2026-Align-Then-Steer]] — distribution-space adaptation
- [[VLA Robustness|ICLR-2026-VLA-Robustness]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
