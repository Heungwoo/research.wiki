# InstructVLA — Vision-Language-Action Instruction Tuning

> **Venue:** ICLR 2026 · **GitHub:** [InternRobotics/InstructVLA](https://github.com/InternRobotics/InstructVLA)
> **Category:** Training Approach
> **Trend tag:** Trend 2

## Approach diagram

```mermaid
flowchart TB
  Stage1[Stage 1<br/>Teach embodied reasoning<br/>via instruction tuning] --> Stage2[Stage 2<br/>Add manipulation via MoE adapter]
  Stage2 --> MoE{MoE adapter}
  MoE -- reasoning tokens --> ER[Reasoning expert]
  MoE -- action tokens --> EA[Action expert]
  ER --> Out[Decoupled output<br/>no parameter conflict]
  EA --> Out
  Data[VLA-IT 650K dataset<br/>650k QA / instruction pairs] --> Stage1
```

## Problem
Like [[Actions as Language|ICLR-2026-Actions-as-Language]]: avoid catastrophic forgetting when adding manipulation to a VLM. InstructVLA focuses specifically on the **architecture** that **decouples** textual reasoning from action generation so they don't compete for parameters.

## Method
- **Two-stage pipeline:** Stage 1 = embodied reasoning via instruction tuning. Stage 2 = manipulation via MoE adapter.
- **MoE adapter** routes reasoning tokens and action tokens to **separate expert paths** → action fine-tuning cannot overwrite reasoning-relevant weights.
- **VLA-IT 650K**: a new dataset of 650k QA / instruction pairs designed for VLA instruction tuning.

## Results
Matches Actions as Language on avoiding forgetting, with **additional zero-shot generalization** on unseen task instructions thanks to the instruction-tuning corpus.

## Significance
Contributes both a **method** (MoE decoupling) and a **dataset** (VLA-IT 650K) reusable by other groups. Together with Actions as Language, establishes that catastrophic forgetting in VLA fine-tuning is now solved.

## Links
- GitHub: https://github.com/InternRobotics/InstructVLA

## Related pages
- [[Actions as Language|ICLR-2026-Actions-as-Language]] (the data-relabeling counterpart)
- [[Embodied-R1|ICLR-2026-Embodied-R1]] (RL-based reasoning)

← Back to [[ICLR-2026]]
