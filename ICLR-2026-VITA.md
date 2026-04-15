# VITA — Zero-Shot Value Functions via Test-Time Adaptation of VLMs

> **Venue:** ICLR 2026
> **Category:** RL for VLA — Reward Modeling
> **Trend tag:** Trend 3

## Approach diagram

```mermaid
flowchart LR
  Task[Task description<br/>+ a few examples] --> TTA[Test-time adaptation<br/>lightweight, no labels]
  VLM[Pretrained VLM] --> TTA
  TTA --> AdaptedVLM[Adapted VLM<br/>= zero-shot value function]
  Obs[Current observation] --> AdaptedVLM
  AdaptedVLM --> R[Estimated task progress<br/>= reward signal]
  R --> RL[RL training of policy]
```

## Problem
RL needs reward functions, but **hand-designing rewards** for each new task is slow and error-prone. Learned rewards typically need lots of labeled data, defeating the purpose of zero-shot deployment.

## Method
Adapt a pretrained **VLM at test time** to serve as a **zero-shot value function**: given a task description and current observation, the adapted VLM estimates how close the robot is to completing the task. Test-time adaptation is **lightweight** — a few examples suffice. The resulting value function provides the reward signal for RL.

## Results
Successfully trains generalist policies with VITA-provided rewards on tasks where no hand-designed reward function was available, validating the hypothesis that VLMs encode enough task-progress structure to serve as reward models.

## Significance
Removes the **reward-design bottleneck** that limited RL-based VLA fine-tuning. Combined with [[VLA-RFT|ICLR-2026-VLA-RFT]] (environment) and [[PLD|ICLR-2026-PLD]] (training loop), VITA provides the missing third component — the **reward**.

## Links
- ICLR 2026 listing

## Related pages
- [[PLD|ICLR-2026-PLD]]
- [[VLA-RFT|ICLR-2026-VLA-RFT]]
- [[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]]

← Back to [[ICLR-2026]] · Topic: [[RL]]
