# Unified Diffusion VLA — Joint Discrete Denoising Diffusion of Frames + Actions

> **Venue:** ICLR 2026 · **OpenReview:** PklMD8PwUy
> **Category:** VLA Architecture
> **Trend tag:** Trend 1

## Approach diagram

```mermaid
flowchart LR
  Cur[Current observation tokens] --> T[Single Transformer<br/>block-wise causal mask]
  L[Language] --> T
  Mf[Masked future image tokens] --> T
  Ma[Masked action tokens] --> T
  T --> Df[Denoised future frames]
  T --> Da[Denoised action chunk]
  Da -. attends to .-> Df
```

## Problem
Even with discrete diffusion action decoding (cf. [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]), **visual prediction and action prediction** are typically separate subsystems. To reason about "what will the world look like after my action" in a single forward pass, you need to denoise future image tokens and action tokens together.

## Method
Apply **joint discrete denoising diffusion** to both future image tokens and action tokens, using **block-wise causal masking** so action tokens may attend to the still-being-generated future image tokens. The same transformer handles understanding (current observation), generation (future frames), and action — three projections of one denoising loop.

## Results
Strong performance on standard manipulation benchmarks. Predicted future frames also serve as **interpretability output** (you can see what the policy is "imagining").

## Significance
Operationalizes "world-model-as-policy" inside a single network — no separate learned dynamics model needed. The clearest demonstration that discrete diffusion's natural fit with image tokens enables tight visual-prediction ↔ control coupling, which is awkward to express in flow matching.

## Links
- OpenReview: https://openreview.net/forum?id=PklMD8PwUy
- ICLR poster page: https://iclr.cc/virtual/2026/poster/10009185

## Related pages
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] (foundational design)
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] (different take on world-model-as-policy)
- [[WorldGym|ICLR-2026-WorldGym]] (world-model-as-environment)

← Back to [[ICLR-2026]]
