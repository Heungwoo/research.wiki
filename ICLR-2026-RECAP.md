# π*0.6 + RECAP — A VLA That Learns From Experience

> **Venue:** Physical Intelligence · **arXiv:** 2511.14759 (Nov 2025)
> **Category:** Baseline (RL for VLA)
> **Trend tag:** Trend 3

## Approach diagram

```mermaid
flowchart TB
  subgraph Train[Training]
    R[Rollouts] --> O{Outcome label}
    O -- success --> POS[Action labeled as POSITIVE]
    O -- failure --> NEG[Action labeled as NEGATIVE]
    POS --> M[Model: generate action<br/>conditioned on label]
    NEG --> M
  end
  subgraph Deploy[Deployment]
    Cond[Always condition on POSITIVE] --> Pol[π*0.6 policy]
    Pol --> Good[Improved behavior<br/>steered away from past failures]
  end
```

## Problem
Standard policy-gradient RL needs **action log-probabilities**. Flow-matching action experts (like the one in [[π0.6|ICLR-2026-pi06]]) learn a deterministic vector field — they don't expose log-probs. So you cannot apply the standard RL toolkit to improve a shipped flow-matching VLA from its own experience.

## Method
**RECAP** (Reinforcement learning with Experience and Corrections via Advantage-conditioned Policies) sidesteps the log-prob problem:
1. During training, label actions as **positive** (good outcome) or **negative** (bad outcome) by reward / success.
2. Train the model to generate **both** positive and negative actions, conditioned on this label.
3. At deployment, **always** condition on "positive."

This is a supervised-style reformulation of advantage-weighted policy improvement that doesn't need explicit log-probs.

## Results
π*0.6 demonstrates experience-driven improvement on real-robot tasks, recovering from corner cases π0.6 used to fail on. Simple enough to drop into any flow-matching policy.

## Significance
Unblocks RL for flow-matching VLAs. Combined with [[PLD|ICLR-2026-PLD]] (residual RL) and [[VLA-RFT|ICLR-2026-VLA-RFT]] (world-model RFT), RECAP closes the "RL for VLA is impractical" objection. It also defines an axis on which discrete-diffusion VLAs could have a structural edge — they expose log-probs natively — but RECAP removes the need to switch architectures purely for RL access.

## Links
- arXiv: https://arxiv.org/html/2511.14759v1
- Project PDF: https://www.pi.website/download/pistar06.pdf
- Independent explainer (Federico Sarrocco): https://federicosarrocco.com/blog/pi-star-06-recap

## Related pages
- [[π0.6|ICLR-2026-pi06]] (the base policy)
- [[PLD|ICLR-2026-PLD]] (residual RL alternative)
- [[VLA-RFT|ICLR-2026-VLA-RFT]] (world-model RFT alternative)

← Back to [[ICLR-2026]] · Topic: [[RL]]
