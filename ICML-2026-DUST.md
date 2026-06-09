# DUST: Dual-Stream Diffusion for World-Model Augmented VLA — bridging the state/action modality gap

> **Venue:** ICML 2026 (Poster)
> **Category:** World Model
> **Affiliations:** KAIST (with RLWRLD)
> **Traction (2026-06-09):** 13 citations (arXiv preprint)

## Problem
Augmenting VLA models with world models is promising for robotic policy learning but is hard in practice: jointly predicting future states and actions is complicated by the **modality gap** between vision and action tokens. Naively coupling the two streams degrades both prediction quality and policy performance.

## Method
- Proposes **DUal-STream diffusion (DUST)**, a world-model-augmented VLA framework built on a **multimodal diffusion transformer** that maintains separate modality streams while enabling cross-modal knowledge sharing.
- Uses **independent noise perturbations** and a **decoupled flow-matching loss** to learn cross-modal causal relationships between states and actions.
- Introduces an **asynchronous sampling method** for action and vision tokens that boosts performance via inference-time scaling.
- Supports transfer learning through pretraining on action-free videos and joint training with heterogeneous robot and human datasets.

## Results
On simulated benchmarks RoboCasa and GR-1, DUST achieves **up to 6% gains over state-of-the-art VLA and world-modeling baselines, with inference-time scaling providing an additional 2-5% improvement; real-world Franka Research 3 outperforms baselines by 10% in success rate.**

## Significance
DUST addresses the central difficulty of world-model-augmented VLAs — fusing state prediction and action generation without one harming the other — by keeping modality streams separate yet causally linked through decoupled flow matching. Its asynchronous, inference-time-scalable sampling and demonstrated transfer from action-free video and human data align with the 2026 push to leverage cheap, heterogeneous data for robot policy learning.

## Links
- arXiv: [2510.27607](https://arxiv.org/abs/2510.27607)
- ICML 2026: https://icml.cc/virtual/2026/poster/64447

← Back to [[ICML-2026]]
