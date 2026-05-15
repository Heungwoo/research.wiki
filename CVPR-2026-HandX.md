# HandX — Scaling Bimanual Motion and Interaction Generation

> **Venue:** CVPR 2026
> **Category:** Bimanual / Hand Motion Generation
> **Trend tag:** Trend 1
> **Affiliations:** UIUC + collaborators

## Approach diagram

```mermaid
flowchart LR
  MOCAP["bimanual mocap data"] --> CURATE["consolidated dataset"]
  LLM["LLM-generated descriptions"] --> CURATE
  CURATE --> MODEL["bimanual motion model"]
  MODEL --> GEN["bimanual interaction generation"]
  SCALE["scaling-law study"] -.-> MODEL
```

## Problem

Bimanual motion datasets are fragmented across sources (different mocap setups, sparse text descriptions, inconsistent action representations). There has been no clean scaling-law study of bimanual motion generation, partly because there has been no unified dataset.

## Method

- **Consolidate and re-collect** mocap data for bimanual interactions.
- Generate **LLM-grounded text descriptions** at scale to make the dataset language-conditioned.
- Train motion-generation models at different scales and fit a scaling law.

## Results

The dataset and the scaling-law results — bimanual motion synthesis improves predictably with scale.

## Significance

HandX is the **dataset foundation** for bimanual motion / interaction at CVPR 2026. Sister position to [[ManipTrans|CVPR-2025-VLA-Manipulation-Survey]] (CVPR 2025) for bimanual dexterous manipulation. The clean scaling-law evidence is the most directly comparable to LLM-scaling claims in the bimanual-motion literature.

## Links

- arXiv: [2603.28766](https://arxiv.org/abs/2603.28766)
- Code: `handx-project/HandX`

## Related pages

- [[Dexterous Manipulation review|Review-Dexterous-Manipulation]] (bimanual cluster)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
