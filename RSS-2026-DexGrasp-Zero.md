# DexGrasp-Zero — Morphology-Aligned Policy for Zero-Shot Cross-Embodiment Dexterous Grasping

> **Venue:** RSS 2026 (Manipulation session) · **Authors:** Yuliang Wu, Yanhan Lin, Wengkit Lao, Yuhao Lin, Yi-Lin Wei, Wei-Shi Zheng, Ancong Wu (Sun Yat-sen)
> **Category:** Cross-embodiment dexterous grasping
> **Trend tag:** RSS 2026 thread 5 — hands go cross-embodiment

*Compiled from the verified RSS 2026 abstract.*

## Problem
Every new dexterous hand currently means re-learning grasping from scratch. Retargeting-based transfer (predict intermediate motion targets, map per-embodiment) introduces errors and violates embodiment-specific joint limits.

## Method
- **Morphology-aligned graph representation:** each hand's kinematic keypoints map to **anatomically grounded nodes**, each equipped with **tri-axial orthogonal motion primitives** — structural + semantic alignment across morphologies without retargeting.
- **MAGCN (Morphology-Aligned Graph Convolutional Network)** encodes the graph for policy learning, with a **Physical Property Injection** mechanism fusing hand-specific constraints (link lengths, actuation limits) into node features for adaptive compensation.

## Results (as reported)
- Jointly trained on four heterogeneous hands (Allegro, Shadow, Schunk, Ability); **85% zero-shot success on unseen hardware (LEAP, Inspire)** on YCB — **+59.5% over the prior SOTA**.
- Real-world: **82% average success on unseen objects** across three platforms (LEAP, Inspire, Revo2).

## Significance
With [[One Hand to Rule Them All|RSS-2026-One-Hand]], forms RSS 2026's cross-embodiment-hand pair — two independent answers (graph anatomy vs canonical URDF parameterization) to the same question the arm-level field settled via canonical action tensors ([[Qwen-RobotManip|Review-Qwen-RobotManip]], [[GR00T|Review-GR00T-Series]]). The 85% zero-shot number is the strongest cross-hand transfer result on record and moves [[Review-Cross-Embodiment]]'s agenda into the 20+ DoF regime.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
