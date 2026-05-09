# Flow Matching Policy Gradients — On-Policy RL with Flow-Matching Actors

> **Venue:** ICLR 2026 · **OpenReview:** eoEmoKoQpJ
> **Category:** RL for VLA — Policy parameterization
> **Trend tag:** Flow-matching policies / on-policy RL

## Approach diagram

```mermaid
flowchart LR
  Pol[Flow-matching policy<br/>multimodal actions] --> Roll[On-policy rollouts]
  Roll --> Adv[Advantage-weighted<br/>conditional flow-matching loss]
  Adv --> Clip[PPO-clip surrogate<br/>no exact likelihood]
  Clip --> Pol
```

## Problem
Standard policy-gradient methods (PPO) parameterize actions as Gaussians, which struggle with **multimodal** action distributions and under-conditioned tasks. Flow / diffusion policies capture multimodality well but lack exact likelihoods, making them awkward to plug into the PPO-clip ratio.

## Method
**Flow Policy Optimization (FPO)** recasts policy improvement as maximizing an **advantage-weighted ratio computed from the conditional flow-matching loss**, in a form compatible with PPO-clip. The construction sidesteps exact log-likelihood evaluation and is **sampling-method agnostic** at both training and inference, so the same flow actor can be trained on-policy without giving up multi-step or arbitrary integrators.

## Results
On continuous-control benchmarks, flow-based policies trained with FPO outperform Gaussian policies, with the gap most visible in **multimodal / under-conditioned** settings (specific benchmarks and numbers not stated in abstract).

## Significance
Closes a missing piece for the 2026 trend of flow / diffusion VLA actors: an **on-policy** RL recipe that does not require approximating likelihoods. Sits alongside [[VLA-RFT|ICLR-2026-VLA-RFT]] and [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]] as flow-native RL fine-tuning options, and pairs naturally with flow / diffusion VLAs like [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]] and [[dVLA|ICLR-2026-dVLA]].

## Links
- OpenReview: https://openreview.net/forum?id=eoEmoKoQpJ

## Related pages
- [[Guided Flow Policy|ICLR-2026-Guided-Flow-Policy]] (offline-RL counterpart)
- [[Flow-To-Policy|ICLR-2026-Flow-To-Policy]] (flow-as-planner alternative)
- [[VLA-RFT|ICLR-2026-VLA-RFT]] (RL fine-tuning in world model)
- [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]]

← Back to [[ICLR-2026]] · Topic: [[RL]]
