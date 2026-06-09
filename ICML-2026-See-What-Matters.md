# See What Matters: Differentiable Grid Sample Pruning for Generalizable VLA — geometry-aware visual-token resampling

> **Venue:** ICML 2026 (Poster)
> **Category:** Efficiency
> **Affiliations:** University of Sydney (Sydney AI Centre / School of Computer Science) — authors Yixu Feng, Zinan Zhao, Yanxiang Ma, Chenghao Xia, Chengbin Du, Yunke Wang, Chang Xu
> **Traction (2026-06-09):** ★62 GitHub · 1 citation (arXiv preprint)

## Problem
Vision-Language-Action (VLA) models are promising for manipulation but their high compute cost blocks real-time deployment. Existing visual-token pruning methods face a fundamental trade-off: aggressive compression discards critical geometric details such as contact points, causing severe performance degradation. This caps the achievable compression rate and therefore the achievable speedup.

## Method
- Reframes compression not as discrete pruning but as **geometry-aware, continuous token resampling** inside the vision encoder.
- Proposes the **Differentiable Grid Sampler (GridS)**, a plug-and-play module that performs task-aware continuous resampling of visual tokens.
- Adaptively predicts a **minimal set of salient coordinates** and extracts features at those coordinates via **differentiable interpolation**, keeping the whole pipeline trainable end-to-end.
- Preserves essential spatial information while operating with **fewer than 10% of the original visual tokens**.

## Results
On the LIBERO benchmark and a real robotic platform, GridS achieves a **76% reduction in FLOPs with no degradation in the success rate (fewer than 10% original visual tokens)**. The paper frames this as validating the lowest feasible visual-token count reported to date.

## Significance
GridS reframes VLA efficiency from "which tokens to drop" to "where to sample," turning token reduction into a continuous, differentiable, geometry-preserving operation. By retaining contact-relevant spatial structure at extreme compression, it pushes the Pareto frontier of the efficiency-vs-success trade-off that dominates 2026 VLA acceleration work (alongside speculative and dynamic-pruning approaches). Its plug-and-play form makes it broadly applicable across VLA backbones.

## Links
- arXiv: [2605.11817](https://arxiv.org/abs/2605.11817)
- ICML 2026: https://icml.cc/virtual/2026/poster/65010
- Code: [Fediory/Grid-Sampler](https://github.com/Fediory/Grid-Sampler)

← Back to [[ICML-2026]]
