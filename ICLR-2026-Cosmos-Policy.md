# Cosmos Policy — Fine-Tuning Video Foundation Models for Visuomotor Control

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Video Foundation Model
> **Trend tag:** Trend 5 (data) / Trend 1 (architecture)

## Approach diagram

```mermaid
flowchart LR
  V[Video frames] --> Cosmos[NVIDIA Cosmos<br/>video foundation model<br/>pretrained on massive video]
  CT[Latent control tokens<br/>injected] --> Cosmos
  Cosmos --> NF[Predicted next frame]
  Cosmos --> Act[Predicted action]
  Cosmos --> Val[Value function head<br/>for reward-based fine-tuning]
```

## Problem
Video foundation models (NVIDIA Cosmos, etc.) are trained on **orders of magnitude more video** than any robot dataset and have strong world priors. But they are not directly controllable — they generate video, not actions — and their latents are optimized for generation, not decision-making.

## Method
Fine-tune Cosmos by injecting **latent control tokens** alongside video latents, then train to predict both next-frame video **and** actions. A **value-function estimation head** is integrated to support both imitation and reward-based fine-tuning. Cosmos's world-prior capabilities are preserved.

## Results
Competitive visuomotor control performance + the bonus of generating predicted future frames for interpretability. Video foundation model world priors transfer usefully to manipulation.

## Significance
Validates the hypothesis that **video foundation models** are a useful substrate for robot control, and establishes a concrete fine-tuning recipe. Brings industrial-scale video models (not just LLMs) into the VLA conversation.

## Links
- ICLR 2026 listing

## Related pages
- [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]] (also predicts future frames)
- [[Ctrl-World|ICLR-2026-Ctrl-World]] (world model for RL)
- [[WorldGym|ICLR-2026-WorldGym]] (world model for evaluation)

← Back to [[ICLR-2026]]
