# HapticVLA — Contact-Rich Manipulation via VLA *without* Inference-Time Tactile Sensing

> **Venue:** CVPR 2026 *(likely — pending CVF virtual-page confirmation)*
> **Category:** Tactile / Haptic Manipulation
> **Trend tag:** Trend 1
> **Affiliations:** Skoltech

## Approach diagram

```mermaid
flowchart LR
  TRAIN["training time"] --> TVLA["tactile-aware VLA<br/>vision + tactile inputs"]
  TVLA --> REW["safety-aware tactile rewards"]
  REW --> DISTILL["distillation"]
  DISTILL --> VLA["vision-only VLA<br/>no tactile at deploy"]
  DEPLOY["deployment"] --> VLA
  VLA --> ACT["contact-rich action"]
```

## Problem

Tactile sensing is invaluable for contact-rich manipulation, but tactile sensors are **expensive, fragile, and not always available** in deployment. Existing tactile VLAs (Tactile-VLA, VLA-Touch) require tactile inputs at inference. The question: can the tactile knowledge be learned but **not required** at deploy time?

## Method

Two-stage training:

- **Stage 1.** Train a **tactile-aware VLA** with vision + tactile inputs, shaping the reward to include safety-aware tactile signals (contact-force ranges, slip detection).
- **Stage 2.** **Distill** the tactile-aware VLA into a **vision-only student** — the student learns to *predict* the tactile-informed behavior without seeing the tactile inputs.

## Results

**~87 % real-world success** on contact-rich tasks, with **no tactile sensor at deploy time**. (Details on project page.)

## Significance

If the distillation works as claimed, this is a major practical win: tactile-quality manipulation behavior without the tactile-sensor cost or fragility. Closest sibling: the **"privileged-information distillation"** pattern common in sim-to-real (VIRAL, et al.) — but here the privileged information is tactile, not state.

## Links

- arXiv: [2603.15257](https://arxiv.org/abs/2603.15257)

## Related pages

- [[Dexterous Manipulation review|Review-Dexterous-Manipulation]] (tactile cluster)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
