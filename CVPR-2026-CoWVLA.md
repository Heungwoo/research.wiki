# CoWVLA — Chain of World: World Model Thinking in Latent Motion

> **Venue:** CVPR 2026
> **Category:** Goal-Image / world-model-as-prompt VLA
> **Trend tag:** Trend 3
> **Affiliations:** HIT + Li Auto + BAAI + UNSW + PKU

## Approach diagram

```mermaid
flowchart LR
  OBS["current obs"] --> VAE["pretrained video VAE"]
  VAE --> S["structure latent"]
  VAE --> M["motion latent"]
  S --> COW["Chain of World<br/>predict motion chain"]
  M --> COW
  COW --> TERMS["terminal latent frame"]
  TERMS --> POL["VLA policy"]
  OBS --> POL
  POL --> ACT["action"]
```

## Problem

[[π0.7|Review-pi07]] introduces subgoal-image-as-prompt with BAGEL-14B but operates in **pixel space** (a 14 B generator). Pixel-space is expensive and lossy — most of the bits encode appearance, not motion. Can the same benefit be had in a **latent motion space**?

## Method

Use a pretrained **video-VAE** to factorize clips into **structure latents** (appearance) and **motion latents** (dynamics). The VLA "thinks" by predicting a **chain of motion latents** culminating in a **terminal latent frame** — i.e., a sequence of latent subgoals rather than pixel-space subgoals. The policy conditions on the predicted latent chain.

## Results

Reports gains over pixel-space subgoal baselines (CoT-VLA, π0.7-style) at a fraction of the generator cost. Details on project page.

## Significance

CoWVLA is the **latent-space dual** of [[π0.7|Review-pi07]]'s pixel-space subgoals. Both bet that future-state prediction helps action prediction; CoWVLA bets it can be done without the 14 B pixel-space generator. Sits cleanly in cluster E of the [[Goal-Image Conditioning review|Review-Goal-Image-Conditioning]] (foundation-model-as-prompt) but routes the "prompt" through a latent space.

## Links

- arXiv: [2603.03195](https://arxiv.org/abs/2603.03195)
- Project: `fx-hit.github.io/cowvla-io`

## Related pages

- [[Goal-Image Conditioning review|Review-Goal-Image-Conditioning]] cluster E
- [[π0.7|Review-pi07]] · [[CoT-VLA|CVPR-2025-VLA-Manipulation-Survey]] · [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
