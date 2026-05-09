# Vid2World — Crafting Video Diffusion Models into Interactive World Models

> **Venue:** ICLR 2026
> **Category:** World Model / Video Diffusion
> **Trend tag:** Trend 8 (world models from internet-scale video)

## Approach diagram

```mermaid
flowchart LR
  VD[Pretrained video diffusion model] --> Caus[Video diffusion causalization<br/>autoregressive arch + objective]
  Caus --> CAG[Causal action guidance]
  CAG --> WM[Interactive world model]
```

## Problem
Two camps with complementary weaknesses: domain-specific world models predict accurately but require costly per-domain training and produce low-fidelity rollouts; pretrained video diffusion models generate high-fidelity video at internet scale but are non-interactive (no action conditioning, no autoregressive control).

## Method
Vid2World **repurposes** pretrained video diffusion models into interactive world models via two changes:
1. **Video diffusion causalization** — restructures both architecture and training objective so generation is autoregressive over time.
2. **Causal action guidance** — injects action conditioning so each step of the rollout reflects the chosen action.

## Results
Evaluated across three domains: robot manipulation, 3D game simulation, and open-world navigation. (Specific quantitative numbers not stated in abstract.) Authors frame it as a scalable pathway to convert capable video generators into interactive world models.

## Significance
Directly addresses the "internet video pretraining → world model" gap. Where [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] trains a unified video+action stack from manipulation data, Vid2World shows you can start from a generic video diffusion checkpoint and bolt on interactivity — preserving the pretraining investment.

## Links
- OpenReview: https://openreview.net/forum?id=pFyzqbUiF9

## Related pages
- [[Ctrl-World|ICLR-2026-Ctrl-World]]
- [[Genie Envisioner|ICLR-2026-Genie-Envisioner]]
- [[WMPO|ICLR-2026-WMPO]]
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]]

← Back to [[ICLR-2026]]
