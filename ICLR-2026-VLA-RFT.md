# VLA-RFT — Reinforcement Fine-Tuning with Verified Rewards in World Simulators

> **Venue:** ICLR 2026 · **OpenReview:** Jaut99EHeu
> **Category:** RL for VLA
> **Trend tag:** Trend 3

## Approach diagram

```mermaid
flowchart LR
  Real[Real robot data] --> WM[Train data-driven<br/>controllable world model]
  Pol[Policy] --> Sim[Rollout INSIDE world model]
  WM --> Sim
  Sim --> Vr[Verified reward function<br/>validated to match real success]
  Vr --> Grad[Policy gradient]
  Grad --> Pol
  note[No real rollouts<br/>No physics simulator<br/>No sim-to-real gap]:::n
  classDef n fill:#fff8e6,stroke:#e0a800
```

## Problem
RL fine-tuning needs rollouts. **Real-robot rollouts** are expensive and slow. **Physics simulator** rollouts are cheap but have a sim-to-real gap. Alternative: roll out in a **learned world model** — but this needs rewards that are actually meaningful inside a generative model.

## Method
Train a **data-driven controllable world model** as the RL environment. The world model is action-conditioned and generative, paired with **verified rewards** — reward functions validated to match real-world success criteria. RL fine-tuning happens **entirely inside the world model**.

## Results
Improvements in downstream policy quality at a **fraction** of the rollout cost of real-robot or heavy-simulator approaches. Verified rewards provide reliability that pure generative-model rewards lack.

## Significance
The cleanest "**model-based RL × VLA**" recipe in 2026. Foreshadows a broader direction: RL environment, evaluation environment ([[WorldGym|ICLR-2026-WorldGym]]), and the policy itself may all share the **same underlying world model**, collapsing three previously separate systems.

## Links
- OpenReview: https://openreview.net/forum?id=Jaut99EHeu

## Related pages
- [[Ctrl-World|ICLR-2026-Ctrl-World]] (world model substrate)
- [[WorldGym|ICLR-2026-WorldGym]] (world-model evaluation)
- [[PLD|ICLR-2026-PLD]] (residual-RL alternative)

← Back to [[ICLR-2026]] · Topic: [[RL]]
