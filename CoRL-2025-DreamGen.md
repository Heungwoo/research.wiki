# DreamGen — Policy Training Inside a Video World Model

> **Venue:** CoRL 2025 · **Author:** NVIDIA · **arXiv:** [2505.12705](https://arxiv.org/abs/2505.12705)
> **Category:** World Models for Policy
> **Trend tag:** World models inside training

## Approach diagram

```mermaid
flowchart LR
  D[Real robot data] --> WM[Video world model]
  WM -- imagined rollouts --> POL[Policy trained in imagination]
  POL -- deploy --> REAL[Real robot]
```

## Problem
Real-world data is expensive and sim-to-real has a gap. Video world models are now good enough (Sora, Cosmos, VEO-class) that we can imagine *visually plausible* rollouts — if we could train a policy entirely inside those rollouts, we'd scale beyond teleoperation.

## Method
**DreamGen** trains robot policies *inside* a video-world-model's rollouts at scale. The world model is conditioned on actions and produces consistent multi-step video predictions; the policy is optimized on imagined trajectories.

## Results
Policies trained in DreamGen rollouts show unexpected generalization beyond the real-data distribution.

## Significance
Together with **Isaac GR00T N1.6**, **Newton** physics engine, and **Cosmos** (all announced by NVIDIA at CoRL 2025), DreamGen is the production-scale signal that video world models move *inside* the training pipeline. Threads into ICLR 2026 via [[Ctrl-World|ICLR-2026-Ctrl-World]], [[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[WorldGym|ICLR-2026-WorldGym]], and [[VLA-RFT|ICLR-2026-VLA-RFT]] (RL-in-world-model).

## Links
- arXiv: https://arxiv.org/abs/2505.12705
- NVIDIA CoRL 2025: https://www.nvidia.com/en-us/events/corl/

## Related pages
- [[Ctrl-World|ICLR-2026-Ctrl-World]] · [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] · [[WorldGym|ICLR-2026-WorldGym]]
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
