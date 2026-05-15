# Boost-FAN — Boosting VLA Finetuning with Feasible Action Neighborhood Prior

> **Venue:** CVPR 2026
> **Category:** VLA Training Approach
> **Trend tag:** Trend 1

## Approach diagram

```mermaid
flowchart LR
  DEMO["expert action a*"] --> FAN["Feasible Action<br/>Neighborhood N(a*)"]
  POL["policy proposal a_hat"] --> CHECK["is a_hat in N(a*)?"]
  FAN --> CHECK
  CHECK -- yes --> POS["treat as positive"]
  CHECK -- no --> NEG["treat as negative"]
  POS --> LOSS["SFT-style loss"]
  NEG --> LOSS
```

## Problem

VLAs are trained with supervised fine-tuning (SFT) on demonstration data, but **the expert action is one of many physically equivalent solutions**. SFT treats every non-expert action as a negative, throwing away the signal that *nearby* actions would also have succeeded. Reinforcement fine-tuning (RFT) captures this signal but is unstable and expensive.

## Method

Introduce a **Feasible Action Neighborhood (FAN) prior**: for each expert action $a^*$, define a tolerance neighborhood $\mathcal{N}(a^*)$ in pose/velocity space such that any action inside is physically equivalent. During fine-tuning, treat policy proposals **inside $\mathcal{N}$ as positive** (no gradient penalty) and only those outside as negative. This bridges SFT and RFT by recovering RFT's "many actions are correct" signal with SFT's stable objective.

## Results

Reports gains on standard benchmarks (LIBERO, real-robot suite) over both pure SFT and pure RFT baselines, especially on contact-rich tasks where the tolerance neighborhood is wider.

## Significance

A clean, plug-in modification to the standard VLA fine-tuning loop. Sits adjacent to [[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]] (which insulates the VLM from action gradients) and to RFT-style methods like [[VLA-RFT|ICLR-2026-VLA-RFT]] (which use RL gradients explicitly). Most likely to be adopted as a no-cost upgrade to standard SFT pipelines.

## Links

- arXiv: [2604.01570](https://arxiv.org/abs/2604.01570)

## Related pages

- [[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]]
- [[VLA-RFT|ICLR-2026-VLA-RFT]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
