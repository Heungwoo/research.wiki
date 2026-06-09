# DexMachina: Functional Retargeting for Bimanual Dexterous Manipulation — curriculum with decaying virtual object controllers

> **Venue:** ICML 2026 (Poster)
> **Category:** Dexterous
> **Affiliations:** Stanford University; NVIDIA
> **Traction (2026-06-09):** ★225 GitHub · 31 citations (arXiv preprint)

## Problem
The paper studies **functional retargeting**: learning dexterous manipulation policies to track object states from human hand-object demonstrations. It focuses on long-horizon, bimanual tasks with articulated objects, which are challenging due to the large action space, spatiotemporal discontinuities, and the embodiment gap between human and robot hands.

## Method
- Proposes **DexMachina**, a curriculum-based algorithm whose key idea is to use **virtual object controllers with decaying strength**.
- An object is first driven automatically toward its target states, so the policy can gradually learn to take over under motion and contact guidance as the controller's strength decays.
- Releases a **simulation benchmark** with a diverse set of tasks and dexterous hands.
- The algorithm and benchmark enable a functional comparison across hardware designs, supporting analysis of desirable robot-hand capabilities.

## Results
The abstract states that DexMachina **significantly outperforms baseline methods** on the released benchmark, and presents key findings informed by quantitative and qualitative results, including a functional comparison across hardware designs. No single headline metric is provided in the abstract.

## Significance
DexMachina tackles a core bottleneck in dexterous manipulation — transferring rich bimanual human demonstrations onto robot hands despite the embodiment gap — with an intuitive curriculum that gradually hands control from a virtual assist to the learned policy. By releasing a benchmark spanning multiple dexterous hands, it also offers the community a platform for comparing hardware designs and lowering the barrier to dexterous-manipulation research, aligning with 2026's surge in dexterous hand development.

## Links
- arXiv: [2505.24853](https://arxiv.org/abs/2505.24853)
- ICML 2026: https://icml.cc/virtual/2026/poster/63277
- Code: [MandiZhao/dexmachina](https://github.com/MandiZhao/dexmachina)

← Back to [[ICML-2026]]
