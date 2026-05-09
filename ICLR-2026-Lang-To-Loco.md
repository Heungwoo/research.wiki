# Lang-To-Loco (RoboGhost) — Retargeting-free Humanoid Control via Motion Latent Guidance

> **Venue:** ICLR 2026
> **Category:** Humanoid Control — Language-Conditioned
> **Trend tag:** Multimodal / motion latents

## Approach diagram

```mermaid
flowchart LR
  Lang[Language / image / audio / music] --> Latent[Language-grounded motion latent]
  Latent --> Hybrid[Causal transformer + diffusion policy]
  Hybrid --> Act[Executable humanoid actions<br/>denoised from noise]
```

## Problem
Standard language-to-humanoid pipelines decode human motion, retarget it to the robot, then track it with a low-level controller. Each stage adds latency and compounding error, and retargeting frequently produces dynamically infeasible references.

## Method
RoboGhost conditions humanoid policies directly on language-grounded motion latents, eliminating explicit retargeting. The policy is a hybrid causal transformer–diffusion design: the transformer maintains long-horizon consistency over latents, while the diffusion head denoises executable actions from noise. The same conditioning interface extends beyond text to images, audio, and music.

## Results
Reports improved deployment latency, higher success rates and tracking accuracy, and smooth, semantically aligned locomotion on real humanoids. (Specific numbers not stated in abstract.)

## Significance
Removes the retargeting bottleneck that has long separated motion generation from humanoid control, and argues that motion latents — rather than joint trajectories — are the right shared interface between language and embodied control. Sits alongside [[BFM-Zero|ICLR-2026-BFM-Zero]] in the move toward general-purpose, promptable humanoid policies, with [[HWC-Loco|ICLR-2026-HWC-Loco]] addressing the orthogonal robustness axis.

## Links
- OpenReview: https://openreview.net/forum?id=k3Cyx3Uets

## Related pages
- [[BFM-Zero|ICLR-2026-BFM-Zero]]
- [[HWC-Loco|ICLR-2026-HWC-Loco]]
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]

← Back to [[ICLR-2026]]
