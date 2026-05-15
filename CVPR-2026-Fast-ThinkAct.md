# Fast-ThinkAct — Efficient VLA Reasoning via Verbalizable Latent Planning

> **Venue:** CVPR 2026
> **Category:** Reasoning / CoT VLA
> **Trend tag:** Trend 4 (action-CoT vs. sketch-CoT)
> **Affiliations:** NVIDIA Research Taiwan

## Approach diagram

```mermaid
flowchart LR
  OBS["obs + instruction"] --> TEACHER["teacher VLA<br/>explicit text CoT"]
  TEACHER --> SLOW["slow chain-of-thought<br/>many tokens"]
  SLOW --> DISTILL["distillation"]
  OBS --> STUDENT["student VLA<br/>latent-CoT tokens"]
  DISTILL --> STUDENT
  STUDENT --> LATENT["verbalizable latent CoT<br/>compressed, decodable"]
  LATENT --> ACT["action head"]
```

## Problem

Reasoning VLAs (CoT-VLA, [[ThinkAct|NeurIPS-2025-ThinkAct]], [[ECoT-Lite|CoRL-2025-ECoT-Lite]]) emit explicit text reasoning before producing actions. That text **adds 10–100× tokens to the inference path**, which kills real-time control. The trade-off looks forced: keep CoT (slow) or drop it (less robust).

## Method

Distill the explicit text CoT into a **verbalizable latent CoT** — a small set of latent tokens that compress the reasoning trace while remaining *decodable* (you can recover the text post-hoc for interpretability). The student VLA matches the teacher's action distribution while running with a fraction of the token budget.

## Results

**89.3 % inference-latency reduction** vs. ThinkAct-style explicit CoT at matched task accuracy. The latent-CoT tokens remain decodable into approximately the same text reasoning that the teacher produced.

## Significance

The latency-vs-interpretability trade-off in reasoning VLAs has been the main blocker to deploying CoT VLAs in production. Fast-ThinkAct shows the trade-off is **not Pareto-binding** — most of the CoT benefit can be recovered with a small, decodable latent. Likely to be adopted into NVIDIA's own [[GR00T series|Review-GR00T-Series]] and into production releases generally. Cousin recipe: π0.7's metadata + CFG (also compresses an interpretable signal into a few tokens).

## Links

- arXiv: [2601.09708](https://arxiv.org/abs/2601.09708)
- Project: NVIDIA Research Taiwan publications page

## Related pages

- [[ThinkAct|NeurIPS-2025-ThinkAct]] · [[ECoT-Lite|CoRL-2025-ECoT-Lite]] · [[ACoT-VLA|CVPR-2026-ACoT-VLA]] (sister action-CoT paper at CVPR 2026)
- [[VLA Architecture review|Review-VLA-Architecture]] §G (reasoning-augmented)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
