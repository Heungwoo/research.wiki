# ECoT-Lite — Training Strategies for Efficient Embodied Reasoning

> **Venue:** CoRL 2025 · **Authors:** Pertsch, Mees, Levine et al. — Berkeley · **arXiv:** [2505.08243](https://arxiv.org/abs/2505.08243)
> **Category:** Training Approach
> **Trend tag:** Lightweight embodied chain-of-thought

## Approach diagram

```mermaid
flowchart LR
  I[Image + instruction] --> VLA[VLA]
  VLA -- optional traces --> PLAN[Plan]
  VLA -- optional --> SUB[Subtask]
  VLA -- optional --> GRIP[Gripper pose]
  VLA -- optional --> BBOX[Object bbox]
  VLA --> ACT[Action]
  note[Ablation: which CoT<br/>pieces actually matter?] -.-> PLAN & SUB & GRIP & BBOX
```

## Problem
Full embodied chain-of-thought (ECoT) supervision — plan + subtask + gripper pose + bounding box + action — *works*, but training and inference costs balloon. Nobody had cleanly decomposed **which CoT components actually drive the downstream gains** and which are decorative.

## Method
Systematic ablation over ECoT sub-components on a fixed VLA recipe. Isolates the contribution of each CoT step to success rate and generalization.

## Results
A lightweight ECoT recipe preserving most of the benefits of full ECoT at a fraction of the cost. Identifies which supervisory signals are load-bearing.

## Significance
**Makes embodied reasoning cheap enough to be default.** Threads directly into the ICLR 2026 reasoning-augmented VLA wave:
- [[Embodied-R1|ICLR-2026-Embodied-R1]]
- [[Actions as Language|ICLR-2026-Actions-as-Language]]
- [[InstructVLA|ICLR-2026-InstructVLA]]
- [[Hybrid Training|ICLR-2026-Hybrid-Training]]

## Links
- arXiv: https://arxiv.org/abs/2505.08243

## Related pages
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
