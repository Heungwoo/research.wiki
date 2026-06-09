# DECO: Decoupled Multimodal Diffusion Transformer for Bimanual Dexterous Manipulation — with a plugin tactile adapter

> **Venue:** ICML 2026 (Poster)
> **Category:** Dexterous
> **Affiliations:** BAAI; TU Munich
> **Traction (2026-06-09):** ★28 GitHub · preprint, no citation metric yet

## Problem
Bimanual dexterous manipulation depends on integrating multimodal inputs — vision, proprioception, and tactile signals — to perform complex real-world tasks. Effectively combining these modalities is challenging, and naive fusion makes it hard to inject additional signals (like touch) in a structured, controllable way.

## Method
- Proposes **DECO**, a decoupled multimodal diffusion transformer that disentangles vision, proprioception, and tactile signals through **specialized conditioning pathways**, enabling structured and controllable multimodal integration.
- Adds a **lightweight tactile adapter** for parameter-efficient injection of additional signals (tuning less than 10% of model parameters).
- Releases **DECO-50**, a bimanual dexterous manipulation dataset with tactile sensing: 50 hours of data, over 5M frames, collected via teleoperation on real dual-arm robots.
- Evaluated extensively in the real world with over 2,000 robot rollouts.

## Results
DECO achieves the best performance across all tasks, with a **72.25% average success rate and a 21% improvement over the baseline**. The tactile adapter adds a further 10.25% average success rate across all tasks and a 20% gain on complex contact-rich tasks while tuning under 10% of parameters.

## Significance
DECO shows that decoupling modalities into dedicated conditioning pathways — rather than concatenating them — yields controllable, plug-in extensibility, with tactile sensing delivering its largest gains exactly where it should: contact-rich tasks. Coupled with the 50-hour real-robot tactile DECO-50 release, it is a substantive contribution to the data-scarce area of bimanual dexterous manipulation in the 2026 VLA landscape.

## Links
- arXiv: [2602.05513](https://arxiv.org/abs/2602.05513)
- ICML 2026: https://icml.cc/virtual/2026/poster/66358
- Code: [BAAI-Humanoid/DECO](https://github.com/BAAI-Humanoid/DECO)

← Back to [[ICML-2026]]
