# WMPO — World Model-based Policy Optimization for VLA

> **Venue:** ICLR 2026
> **Category:** RL for VLA / World Model
> **Trend tag:** Trend 8 (world models as RL substrate)

## Approach diagram

```mermaid
flowchart LR
  VLA[Pretrained VLA policy] --> Imag[Pixel-level world model<br/>imagined rollouts]
  Imag --> GRPO[On-policy GRPO<br/>over imagined trajectories]
  GRPO --> VLA
```

## Problem
VLA models trained from expert demonstrations cannot easily learn from failures or self-correct. Real-robot RL solves that in principle but is sample-inefficient, while latent world models often drift away from the visual distribution the VLA was pretrained on.

## Method
WMPO performs on-policy RL **inside an imagined world** rather than on the real robot. The world model predicts at the **pixel level** — deliberately, so imagined frames stay aligned with the web-scale visual features the VLA was pretrained on. Policy updates use **GRPO** (on-policy) rather than the off-policy methods common in prior VLA RL work.

## Results
Reported gains on both simulation and real-robot settings: substantially better sample efficiency, stronger overall task performance, emergent self-correction behavior, and robust generalization / lifelong learning. (Specific benchmark numbers not stated in abstract.)

## Significance
Stakes out a clear position in the world-model-for-VLA debate: pixel-space imagination keeps the VLA's pretrained vision intact, and on-policy RL can be made tractable when the environment is imagined. Pairs naturally with [[Ctrl-World|ICLR-2026-Ctrl-World]] and [[VLA-RFT|ICLR-2026-VLA-RFT]] in the "world model as universal RL substrate" cluster.

## Links
- OpenReview: https://openreview.net/forum?id=qE2FyvRvuF

## Related pages
- [[Ctrl-World|ICLR-2026-Ctrl-World]] — controllable world model infrastructure
- [[VLA-RFT|ICLR-2026-VLA-RFT]] — RL fine-tuning of VLAs
- [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]]
- [[Genie Envisioner|ICLR-2026-Genie-Envisioner]]

← Back to [[ICLR-2026]]
