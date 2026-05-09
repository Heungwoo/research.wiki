# ReflectDrive — Discrete Diffusion VLA for Driving

> **Venue:** ICLR 2026 / **Category:** VLA Architecture — Discrete diffusion / **Trend tag:** Diffusion / autonomous driving

## Approach diagram

```mermaid
flowchart LR
  Obs[Driving observation + goal] --> DLM[Discrete Diffusion LM<br/>action codebook over 2D space]
  DLM --> Traj[Candidate trajectory tokens]
  Traj --> Reflect[Safety-aware reflection<br/>local search, no gradients]
  Reflect --> Anchor[Safe anchors] --> Inpaint[Inpainting regeneration] --> Out[Final trajectory]
```

## Problem
End-to-end driving stacks struggle to encode physical/safety rules during training. Existing fixes are either rule-based post-processing or RL with limited simulation, and gradient-based diffusion guidance is expensive and brittle for safety constraints.

## Method
ReflectDrive discretizes the 2D driving space into an action codebook so a pretrained Diffusion Language Model can generate trajectory tokens. A safety-aware reflection mechanism then performs iterative self-correction without gradient computation: local search flags unsafe tokens, identifies feasible "safe anchors," and regenerates the unsafe regions via inpainting. Goal-conditioning supports multi-modal behavior.

## Results
On NAVSIM, reports significant advantages in safety-critical trajectory generation versus rule-based post-processing and simulation-limited RL approaches. Specific NAVSIM scores (not stated in abstract).

## Significance
Important provenance note: this is the only "discrete-diffusion VLA" actually at **ICLR 2026** — distinct from the manipulation-focused **DDVLA** paper at NeurIPS 2025, which the community sometimes conflates with it. ReflectDrive's contribution is not just discrete diffusion, but the **gradient-free reflection / inpainting** loop for safety, which is a different motivation (driving safety constraints) than DDVLA's manipulation efficiency story.

## Links
- OpenReview: https://openreview.net/forum?id=XJxXSMLDoZ

## Related pages
- [[ICLR-2026]]

← Back to [[ICLR-2026]]
