# ACoT-VLA — Action Chain-of-Thought for Vision-Language-Action Models

> **Venue:** CVPR 2026
> **Category:** Reasoning / CoT VLA (action-space reasoning)
> **Trend tag:** Trend 4
> **Affiliations:** AgiBot + BUAA

## Approach diagram

```mermaid
flowchart LR
  OBS["obs + instruction"] --> BB["VLA backbone"]
  BB --> EAR["Explicit Action Reasoner<br/>coarse trajectory intent"]
  BB --> IAR["Implicit Action Reasoner<br/>latent action patterns"]
  EAR --> FUSE["fuse"]
  IAR --> FUSE
  FUSE --> AH["action head"]
  AH --> ACT["fine action chunk"]
```

## Problem

Chain-of-thought has been bolted onto VLAs by emitting **text** (CoT-VLA, ECoT) or **visual frames** (CoT-VLA, [[dVLA|ICLR-2026-dVLA]]). Both add tokens to the inference path and require the model to think *outside the action space* before re-entering it. The question: **can CoT happen entirely inside the action space**?

## Method

Two reasoners side-by-side:

- **Explicit Action Reasoner (EAR)** — emits a coarse trajectory intent in the action space (e.g., approximate end-effector waypoints).
- **Implicit Action Reasoner (IAR)** — extracts latent action patterns (e.g., motion primitives learned across the dataset).

Both reasoners' outputs are fused and used to condition the final action head, which emits a fine-grained action chunk. Reasoning never leaves the action manifold.

## Results

Improvements over standard VLA baselines on AgiBot internal evaluations and standard suites. (Full numbers on project page.)

## Significance

ACoT-VLA's bet: **the action space is rich enough to encode reasoning** if you give it a coarse-to-fine decomposition. Sister paper to [[Fast-ThinkAct|CVPR-2026-Fast-ThinkAct]] (which compresses *text* CoT into a latent), and predecessor-style to it (which compresses *the same* reasoning into the *same* space). Likely to influence how production VLAs structure their action heads.

## Links

- arXiv: [2601.11404](https://arxiv.org/abs/2601.11404)
- Code: `AgibotTech/ACoT-VLA`

## Related pages

- [[VLA Architecture review|Review-VLA-Architecture]] §G (reasoning-augmented)
- [[Fast-ThinkAct|CVPR-2026-Fast-ThinkAct]] · [[CoT-VLA|CVPR-2025-VLA-Manipulation-Survey]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
