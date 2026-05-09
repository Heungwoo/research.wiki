# RoboInter — Holistic Intermediate Representation Suite

> **Venue:** ICLR 2026
> **Category:** Data · Intermediate representations
> **Trend tag:** Plan-then-execute supervision

## Approach diagram

```mermaid
flowchart LR
  Vid[Manip videos] --> Tool[RoboInter-Tool<br/>semi-auto annotation]
  Tool --> Data[RoboInter-Data<br/>230k episodes / 571 scenes / 10+ IR categories]
  Data --> VLA[RoboInter-VLA<br/>modular or end-to-end]
  Data --> VQA[RoboInter-VQA<br/>9 spatial + 20 temporal QA]
```

## Problem
Plan-then-execute manipulation needs **intermediate-representation (IR)** supervision — keypoints, sub-goals, affordances, etc. — that current robot datasets do not provide at scale. Existing datasets are expensive, robot-specific, and narrow in coverage, blocking generalizable VLA development.

## Method
A four-component suite:
- **RoboInter-Tool** — semi-automated annotation interface for diverse IR labels on manipulation videos.
- **RoboInter-Data** — 230k+ episodes across 571 scenes with **dense per-frame** annotations spanning **10+ IR categories**.
- **RoboInter-VLA** — modular and end-to-end variants that bridge high-level planning to low-level execution via IR supervision.
- **RoboInter-VQA** — embodied QA benchmark with **9 spatial** and **20 temporal** categories for VLM reasoning evaluation.

## Results
The suite is positioned as a foundation rather than a single benchmark; specific RoboInter-VLA success rates are not stated in the abstract. The datasets substantially exceed prior IR-annotated robot datasets in scale and category coverage.

## Significance
Treats intermediate representations as a **first-class data product** rather than ad-hoc labels per paper. Complements pointing-style ([[Embodied-R1|ICLR-2026-Embodied-R1]]) and spatial-CoT ([[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]) work by providing the dense supervision they implicitly need.

## Links
- OpenReview: <https://openreview.net/forum?id=PGUC3mmMoi>

## Related pages
- [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]
- [[OmniEVA|ICLR-2026-OmniEVA]]
- [[Embodied-R1|ICLR-2026-Embodied-R1]]

← Back to [[ICLR-2026]]
