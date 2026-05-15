# AnchorVLA — Anchored Diffusion for Efficient End-to-End Mobile Manipulation

> **Venue:** CVPR 2026 *(likely — pending CVF virtual-page confirmation)*
> **Category:** Diffusion Policy / Mobile Manipulation
> **Trend tag:** Trend 1
> **Affiliations:** UQ + CSIRO

## Approach diagram

```mermaid
flowchart LR
  OBS["observation"] --> BB["lightweight VLA backbone"]
  BB --> ANCHOR["nearest expert anchor<br/>trajectory"]
  ANCHOR --> DEN["anchored diffusion<br/>truncated schedule"]
  DEN --> ACT["action proposal"]
  ACT --> RES["residual self-correction<br/>module"]
  RES --> OUT["final action"]
```

## Problem

Mobile manipulation VLAs need a small backbone (compute is constrained on mobile platforms) but standard diffusion action heads need many denoising steps. The combination is too slow for closed-loop mobile control.

## Method

**Anchored diffusion**:

- Find the nearest expert anchor trajectory in the training set.
- Denoise **locally around that anchor** rather than from pure noise. Use a **truncated denoising schedule** — fewer steps suffice because the starting point is already close.
- Add a **residual self-correction module** that refines the result after denoising.

Result: full action chunk in a fraction of standard diffusion-policy steps.

## Results

Reports inference-time gains over standard diffusion policies at comparable quality on mobile manipulation tasks.

## Significance

The "anchored diffusion" trick is generic — any time the policy has access to a retrieved expert example, denoising from local noise around it is dramatically cheaper than denoising from scratch. Likely to migrate from mobile manipulation to other latency-constrained VLA settings.

## Links

- arXiv: [2604.01567](https://arxiv.org/abs/2604.01567)

## Related pages

- [[VLA Architecture review|Review-VLA-Architecture]] §C (continuous diffusion)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
