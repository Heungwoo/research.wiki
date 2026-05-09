# villa-X — Enhanced Latent Action Modeling in VLAs

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Latent action
> **Trend tag:** Latent actions · cross-embodiment

## Approach diagram

```mermaid
flowchart LR
  V[Video frames] --> LA[Latent action encoder<br/>inter-frame motion]
  T[Language] --> VLA[Vision-Language-Latent-Action backbone]
  LA --> VLA
  VLA --> Plan[Latent action plan<br/>zero-shot to new embodiments]
  Plan --> A[Real action decoder]
```

*See Figure 1 of the original paper for the authors' own architecture diagram (link below).*

## Problem
Latent actions — abstract motion representations between video frames — are an attractive way to learn from action-free video. Prior latent-action VLAs underperform when transferred to unseen embodiments or open-vocabulary tasks, because the latent space is poorly integrated with the VLA pretraining objective.

## Method
villa-X is a **Vision-Language-Latent-Action (VLLA)** framework that improves both (i) the latent action representation itself and (ii) how latent actions are integrated into VLA pre-training. The trained model can produce **zero-shot latent action plans** for unseen embodiments and open-vocabulary tasks, then decode them into real actions on a target platform. Specific architectural details (encoder type, codebook, integration mechanism) are (not stated in abstract).

## Results
Improvements demonstrated on **SIMPLER** simulation tasks and on two real-world setups using both **gripper** and **dexterous hand** manipulation. Specific success-rate numbers are (not stated in abstract).

## Significance
Continues the latent-action lineage (LAPA, GR-series) but explicitly targets **cross-embodiment** transfer, including dexterous hands — a gap most VLAs leave open. Complements other 2026 latent-representation work and connects to the broader trend of **action-free video pretraining** for VLA scaling.

## Links
- OpenReview: https://openreview.net/forum?id=y5CaJb17Fn

## Related pages
- [[Human Video Pretraining|ICLR-2026-Human-Video-Pretraining]]
- [[EgoDex|ICLR-2026-EgoDex]]
- [[Actions as Language|ICLR-2026-Actions-as-Language]]

← Back to [[ICLR-2026]]
