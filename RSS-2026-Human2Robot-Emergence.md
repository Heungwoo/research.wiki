# Emergence of Human to Robot Transfer in Vision-Language-Action Models

> **Venue:** RSS 2026 (Imitation Learning session) · **Authors:** Simar Kareer, Karl Pertsch, James Darpinian, Judy Hoffman, Danfei Xu, Sergey Levine, Chelsea Finn, Suraj Nair — **Physical Intelligence × Georgia Tech**
> **Category:** Human-video co-training for VLAs
> **Trend tag:** RSS 2026 thread 2 — human data & cross-embodiment transfer

*Compiled from the verified RSS 2026 abstract.*

## Problem
Human videos are the obvious cheap, diverse data source for VLAs — but training on them requires a human↔robot mapping that has historically demanded manual engineering (retargeting, unified action spaces, domain adaptation). Does it have to?

## Method
- **A deliberately simple co-training recipe**: mix human video into VLA pre-training without hand-crafted cross-embodiment machinery.
- The central question is framed as an **emergence hypothesis**, by analogy to LLMs: does the ability to absorb heterogeneous supervision appear once pre-training is scaled?
- Analysis probes *why*: diverse pre-training produces **embodiment-agnostic representations** under which human and robot data become mutually legible.

## Results (as reported)
- Human-to-robot transfer **emerges once the VLA is pre-trained on sufficient scenes, tasks, and embodiments** — below that diversity threshold, the same recipe fails.
- With sufficiently diverse robot pre-training, the method **nearly doubles performance on generalization settings seen only in human data**.

## Significance
The first-author lineage (Kareer: EgoMimic; Pertsch/Levine/Finn/Nair: the π series) makes this effectively **Physical Intelligence's position paper on human data** — and its answer is the opposite pole from [[Ψ₀|Review-Psi0]] at the same conference: PI says *co-train and let transfer emerge with diversity*; Ψ₀ says *decouple because the action distributions are incompatible*. The synthesis question — whether emergence-at-scale eventually dominates staged decoupling, or only holds for gripper-class embodiments (PI's fleet) vs 36-DoF humanoids (Ψ₀'s) — is the sharpest open question RSS 2026 leaves behind. Relates to [[EgoScale|CVPR-2026-EgoScale]] and the [[LBM co-training study|RSS-2026-LBM-Cotraining-Study]], which independently finds human video helps as a co-training modality.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
