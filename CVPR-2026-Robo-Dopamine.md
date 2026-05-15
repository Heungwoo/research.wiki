# Robo-Dopamine — General Process Reward Modeling for High-Precision Robotic Manipulation

> **Venue:** CVPR 2026
> **Category:** RL for VLA / Reward modeling
> **Trend tag:** Trend 3
> **Affiliations:** FlagOpen + BAAI + PKU

## Approach diagram

```mermaid
flowchart LR
  INIT["initial state image"] --> PRM
  GOAL["goal state image"] --> PRM
  CURR["current state image"] --> PRM
  PRM["General Process Reward Model<br/>VLM-based"] --> PROG["task progress estimate"]
  PROG --> RWD["reward signal"]
  RWD --> RL["VLA + RL fine-tune"]
  RL --> POL["improved policy"]
```

## Problem

RL fine-tuning of VLAs needs a **dense reward signal**. Designing reward functions per task is brittle; using sparse success/failure signals is sample-inefficient. Existing process-reward models are task-specific and do not transfer.

## Method

**General Process Reward Model (PRM)** — a vision-language model that takes (initial state, goal state, current state) and predicts task progress as a scalar in [0, 1]. The PRM is **policy-invariant** (it scores states, not actions) and transfers across tasks within a domain. Used as the reward signal in standard RL fine-tuning of a base VLA policy.

## Results

Reports improvements on precision manipulation tasks where dense reward is hard to specify by hand. (Full numbers on project page.)

## Significance

Robo-Dopamine is the first **general** process-reward model for manipulation — analogous to PRMs in the LLM reasoning literature, but grounded in visual state. It decouples RL fine-tuning from per-task reward engineering, which has been the main blocker for RL-for-VLA at scale. Sister paper: [[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]] (stage-conditioned reward shaping).

## Links

- arXiv: [2512.23703](https://arxiv.org/abs/2512.23703)
- Code: `FlagOpen/Robo-Dopamine`

## Related pages

- [[RL for VLA|RL]] · [[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]] · [[GigaBrain-0.5M|CVPR-2026-GigaBrain-0.5M]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
