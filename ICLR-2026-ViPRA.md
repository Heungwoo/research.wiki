# ViPRA — Video Prediction for Robot Actions

> **Venue:** ICLR 2026
> **Category:** Video-for-Actions / Pretraining
> **Trend tag:** Trend 8 (video-as-pretraining for control)

## Approach diagram

```mermaid
flowchart LR
  Vid[Actionless video] --> VLM[Video-language model<br/>predicts future obs +<br/>motion-centric latent actions]
  VLM --> Lat[Latent actions<br/>perceptual + optical-flow loss]
  Lat --> FM[Flow-matching chunked decoder<br/>100-200 teleop demos]
  FM --> Act[Continuous robot actions @ 22 Hz]
```

## Problem
Most internet and teleop videos are **actionless** but contain rich physical information. Treating video pretraining as autoregressive policy learning collapses "what changes in the world" and "how the robot moves" into a single objective, which wastes the video signal and demands large action-labeled datasets.

## Method
Two-stage pretraining-finetuning:
- **Pretraining:** a video-language model jointly predicts future visual observations and **motion-centric latent actions** as an intermediate dynamics representation. Latent actions are supervised with **perceptual losses + optical-flow consistency** to keep them physically grounded.
- **Finetuning:** a **chunked flow-matching decoder** maps latent actions to continuous robot-specific action sequences using only **100-200 teleoperated demonstrations**, supporting smooth control up to **22 Hz**.

## Results
- **SIMPLER benchmark:** +16% over baselines.
- **Real-world manipulation:** +13% across tasks.
- Operates at high control frequency with minimal labeled data.

## Significance
Cleanly separates "what changes" (video dynamics) from "how the robot moves" (action decoding), so action-label scarcity bottlenecks only the small finetuning stage. A complement to dream/imagination-style approaches: rather than imagining frames at rollout, ViPRA distills video into latent action representations usable by a small action head.

## Links
- OpenReview: https://openreview.net/forum?id=w3Ik8HUyTT

## Related pages
- [[Genie Envisioner|ICLR-2026-Genie-Envisioner]]
- [[Vid2World|ICLR-2026-Vid2World]]
- [[Human Video Pretraining|ICLR-2026-Human-Video-Pretraining]]
- [[DreamGen|CoRL-2025-DreamGen]]

← Back to [[ICLR-2026]]
