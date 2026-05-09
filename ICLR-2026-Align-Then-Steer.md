# Align-Then-stEer — Unified Latent Guidance for VLA Adaptation

> **Venue:** ICLR 2026
> **Category:** VLA Training — Adaptation / fine-tuning
> **Trend tag:** Cross-embodiment / data efficiency

## Approach diagram

```mermaid
flowchart LR
  Adapt[Adaptation actions] --> VAE[VAE with reverse-KL<br/>→ unified latent space]
  PT[Pre-training action distribution] --> VAE
  VAE --> ALIGN[Aligned latent modes]
  ALIGN --> STEER[Guidance during fine-tuning<br/>steers diffusion/flow VLA]
  STEER --> POL[Adapted VLA]
```

## Problem
Pre-trained VLAs are hard to adapt to **new tasks or embodiments** — direct fine-tuning on small target datasets either overfits or drifts from the pre-training prior, and diffusion/flow-based VLAs are particularly sensitive because their output is a distribution over actions, not a point.

## Method
Two-stage adaptation:
1. **Align** — train a VAE with a reverse-KL constraint that embeds adaptation-domain actions into modes of the pre-training action distribution, building a unified latent space.
2. **Steer** — apply a guidance mechanism during fine-tuning that pushes the diffusion/flow VLA's output distribution toward the target domain through the aligned latents.

The result is a generic, lightweight fine-tuning recipe for diffusion- and flow-matching-based VLAs.

## Results
- **+9.8%** average multi-task success rate over direct fine-tuning in simulation.
- **+32%** success rate gain on real-world cross-embodiment transfer vs. baselines.

## Significance
A principled answer to "how do you fine-tune a generative VLA without forgetting?" — instead of regularizing weights (cf. [[Robust Parameter Merging|ICLR-2026-Robust-Param-Merging]]) it regularizes the **action distribution** in latent space. Particularly relevant for cross-embodiment deployment, where the action space shifts but the underlying skill manifold should not.

## Links
- OpenReview: https://openreview.net/forum?id=T3i7Ifeatk

## Related pages
- [[Robust Parameter Merging|ICLR-2026-Robust-Param-Merging]] — weight-space alternative
- [[UniVLA|ICLR-2026-UniVLA]] — cross-embodiment latent action space
- [[X-VLA|ICLR-2026-X-VLA]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
