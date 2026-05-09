# RobustVLA — VLA Robustness Against Multi-Modal Perturbations

> **Venue:** ICLR 2026
> **Category:** VLA Training — Robustness
> **Trend tag:** Robustness / safety

## Approach diagram

```mermaid
flowchart LR
  PERT[17 perturbations<br/>action · instruction · env · obs] --> EVAL[Robustness benchmark]
  EVAL --> METHOD[RobustVLA]
  METHOD --> OUT[Output robustness:<br/>worst-case action noise in flow matching]
  METHOD --> IN[Input robustness:<br/>action consistency under semantic-preserving variations]
  METHOD --> MAB[Multi-armed bandit / UCB<br/>across perturbation types]
```

## Problem
Prior VLA-robustness studies focus on visual perturbations and ignore the other modalities at play in deployment: **actions, instructions, environments, observations**. The paper systematically evaluates all four and finds that **actions are the most fragile modality**, while existing visual-robust methods do not transfer across modality types. π₀ shows the strongest baseline robustness.

## Method
RobustVLA combines three ingredients:
- **Output robustness** via offline optimization against worst-case action noise in the flow-matching head.
- **Input robustness** via enforcing action consistency across semantic-preserving input variations.
- A **multi-armed bandit with UCB** that adaptively allocates training effort across the perturbation types it must defend against.

## Results
On a **LIBERO-based benchmark with 17 perturbations across four modalities**:
- **+12.6%** on the π₀ backbone.
- **+10.4%** on the OpenVLA backbone.
- **50.6×** faster inference than the visual-robust baseline BYOVLA.
- Real **FR5** robot: **+65.6% success** over π₀ with limited data (25 demonstrations).

## Significance
Reframes VLA robustness from a vision-only problem to a **four-modality** problem and identifies actions as the unexpectedly weak link. The benchmark of 17 perturbations is itself a contribution. Practical because it stays cheap at inference time (50× faster than BYOVLA) — robustness without sacrificing the deployment speed gains being chased by [[SP-VLA|ICLR-2026-SP-VLA]] and [[Action-aware Dynamic Pruning|ICLR-2026-Action-Aware-Pruning]].

## Links
- OpenReview: https://openreview.net/forum?id=cS6xizdYD5

## Related pages
- [[Robust Parameter Merging|ICLR-2026-Robust-Param-Merging]] — robustness via weight interpolation
- [[π0.6|ICLR-2026-pi06]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
