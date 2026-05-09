# BFM-Zero — Promptable Behavioral Foundation Model for Humanoids

> **Venue:** ICLR 2026
> **Category:** Humanoid Control — Foundation Model
> **Trend tag:** Unsupervised RL / promptable policies

## Approach diagram

```mermaid
flowchart LR
  URL[Unsupervised RL<br/>Forward-Backward model] --> Z[Shared latent over<br/>motions · goals · rewards]
  Z --> Track[Zero-shot motion tracking]
  Z --> Goal[Goal reaching]
  Z --> Rew[Reward inference]
  Z --> Few[Few-shot adaptation]
```

## Problem
Humanoid controllers are typically trained per task with on-policy RL, requiring re-training for each new motion or goal. A unified policy that can be prompted with motions, goals, or rewards — and deployed on real hardware — has been missing.

## Method
BFM-Zero uses unsupervised RL based on Forward-Backward (FB) representations to learn an objective-centric, smooth latent space jointly encoding motions, goals, and rewards. At inference the same policy supports zero-shot motion tracking, goal reaching, reward inference, and few-shot optimization-based adaptation without retraining. Sim-to-real transfer to a Unitree G1 uses critical reward shaping, domain randomization, and history-dependent asymmetric learning.

## Results
Demonstrates zero-shot motion tracking and goal reaching on a real Unitree G1 humanoid; design choices are quantitatively ablated in simulation. (Specific numbers not stated in abstract.)

## Significance
Brings the "behavioral foundation model" paradigm — pretrain once with unsupervised RL, prompt for any downstream task — into real-world humanoid control. A counterweight to the on-policy + reward-engineering norm in legged robotics, and complementary to instruction-conditioned humanoid policies like [[Lang-To-Loco|ICLR-2026-Lang-To-Loco]].

## Links
- OpenReview: https://openreview.net/forum?id=jkhl2oI0g5

## Related pages
- [[HWC-Loco|ICLR-2026-HWC-Loco]]
- [[Lang-To-Loco|ICLR-2026-Lang-To-Loco]]
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]

← Back to [[ICLR-2026]]
