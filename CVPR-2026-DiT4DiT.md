# DiT4DiT — Jointly Modeling Video Dynamics and Actions for Generalizable Robot Control

> **Venue:** CVPR 2026
> **Category:** VLA Architecture (cascaded video+action DiT)
> **Trend tag:** Trend 3 (world-model + RL)

## Approach diagram

```mermaid
flowchart LR
  OBS["current obs"] --> VIDEO_DIT["Video-DiT<br/>flow-match video frames"]
  VIDEO_DIT --> FRAMES["predicted future frames"]
  FRAMES --> ACT_DIT["Action-DiT<br/>flow-match action chunks"]
  OBS --> ACT_DIT
  ACT_DIT --> ACT["action chunk"]
```

## Problem

Most VLAs predict actions directly; world-model VLAs ([[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[VideoVLA|NeurIPS-2025-VideoVLA]]) predict frames and actions jointly. The latter helps generalization but adds a heavy generator on the critical path. The question: can the **video predictor be small** and still help?

## Method

A **cascaded two-stage DiT**: (a) a video-DiT that flow-matches a short prediction of future frames, then (b) an action-DiT that flow-matches the action chunk conditioned on both observation and the predicted frames. The video predictor is small and trained jointly with the action head via dual flow-matching losses.

## Results

**98.6 % on LIBERO** — among the strongest reported on the standard suite. Demonstrates transfer to Unitree G1 humanoid (not on training distribution). (Full table on project page.)

## Significance

DiT4DiT shows the video predictor does **not** need to be a foundation-scale model — a small, jointly-trained video-DiT is enough to provide the world-model signal that helps action prediction. Sits adjacent to [[π0.7|Review-pi07]]'s BAGEL-14B (huge separate world model) and [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]] (one network, co-denoised). DiT4DiT is the middle position: separate but small.

## Links

- arXiv: [2603.10448](https://arxiv.org/abs/2603.10448)

## Related pages

- [[Goal-Image Conditioning review|Review-Goal-Image-Conditioning]]
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] · [[VideoVLA|NeurIPS-2025-VideoVLA]] · [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
