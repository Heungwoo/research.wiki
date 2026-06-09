# VLANeXt: Recipes for Building Strong VLA Models — a unified 12-finding design-space study

> **Venue:** ICML 2026 (Poster)
> **Category:** Analysis-Insight
> **Affiliations:** S-Lab NTU; SYSU; ACE Robotics
> **Traction (2026-06-09):** ★196 GitHub · 5 citations (arXiv preprint)

## Problem
After the rise of foundation models, VLAs emerged by leveraging strong visual and language understanding for general-purpose policy learning. But the landscape remains **fragmented and exploratory**: inconsistent training protocols and evaluation settings across the many proposed VLA models make it hard to identify which design choices truly matter.

## Method
- Reexamines the VLA design space under a **single unified framework and evaluation setup**.
- Starts from a **simple VLA baseline similar to RT-2** (the origin of VLA) and systematically dissects design choices along three dimensions: **foundational components, perception essentials, and action modelling**.
- Distills **12 key findings** that together form a practical recipe for building strong VLA models.
- Materializes the recipe as **VLANeXt**, a simple yet effective model, and releases a unified, easy-to-use codebase to reproduce findings, explore the design space, and build new variants on a shared foundation.

## Results
VLANeXt **outperforms prior state-of-the-art methods on the LIBERO and LIBERO-plus benchmarks** and shows strong performance in real-world experiments. The abstract reports these comparative results qualitatively rather than as a single headline number.

## Significance
VLANeXt is a consolidation paper for a field saturated with one-off architectures: by holding training and evaluation fixed and ablating choices end-to-end, it converts scattered intuitions into a reproducible recipe. The 12 findings plus an open codebase make it a likely reference baseline and starting point for 2026 VLA research, lowering the barrier to fair, controlled comparison.

## Links
- arXiv: [2602.18532](https://arxiv.org/abs/2602.18532)
- ICML 2026: https://icml.cc/virtual/2026/poster/64465
- Code: [DravenALG/VLANeXt](https://github.com/DravenALG/VLANeXt)

← Back to [[ICML-2026]]
