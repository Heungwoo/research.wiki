# Ctrl-World — A Controllable Generative World Model for Robot Manipulation

> **Venue:** ICLR 2026
> **Category:** World Model / RL Substrate
> **Trend tag:** Trend 8

## Approach diagram

```mermaid
flowchart LR
  Img[Initial scene] --> WM[Ctrl-World model]
  Act[Action input] --> WM
  WM --> NF[Generated future frame]
  NF --> Loop[Recurrent / attention<br/>long-horizon consistency]
  Loop --> WM
  WM --> Use{Used as}
  Use --> RL[RL environment<br/>e.g., for VLA-RFT]
  Use --> Eval[Evaluation substrate<br/>e.g., for WorldGym]
  Use --> Imag[Policy imagination<br/>e.g., for Unified Diffusion VLA]
```

## Problem
World models for robot manipulation must satisfy partly conflicting requirements: **high visual fidelity, precise action-conditioning, long-horizon consistency, physical plausibility**. Existing video generative models handle the first but struggle with the rest.

## Method
A generative world model explicitly designed to be **controllable**:
- Strongly **action-conditioned** (action tokens tightly coupled to video generation)
- Maintains **long-horizon consistency** via recurrent / attention mechanisms
- Trained on diverse manipulation data to capture physical regularities

Usable as RL environment **or** evaluation substrate.

## Results
Strong controllability — same initial scene + different actions → distinct, physically plausible trajectories. Usable as the environment for RL fine-tuning ([[VLA-RFT|ICLR-2026-VLA-RFT]]-style) and as a substitute for physics simulators.

## Significance
The infrastructure piece for the world-model-based RL and evaluation agenda. Together with [[WorldGym|ICLR-2026-WorldGym]] and [[VLA-RFT|ICLR-2026-VLA-RFT]], completes the **"world model as universal substrate"** story for 2026 VLA research.

## Links
- ICLR 2026 listing

## Related pages
- [[VLA-RFT|ICLR-2026-VLA-RFT]] (RL consumer)
- [[WorldGym|ICLR-2026-WorldGym]] (evaluation consumer)
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] (related video-FM angle)

← Back to [[ICLR-2026]] · Topic: [[RL]]
