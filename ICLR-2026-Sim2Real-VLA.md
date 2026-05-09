# Sim2Real VLA — Zero-Shot Transfer of Synthesized Skills

> **Venue:** ICLR 2026
> **Category:** VLA Architecture / Sim2Real
> **Trend tag:** Trend 8 (synthesized data + world models for transfer)

## Approach diagram

```mermaid
flowchart LR
  Sim[Synthesized manipulation skills] --> Plan[High-level planner<br/>object-centered chains-of-affordances]
  Plan --> Act[Low-level actor<br/>tokenized action space]
  Act --> Real[Real-world execution + validation]
```

## Problem
Synthetic manipulation data is cheap but transfers poorly: policies overfit to task-irrelevant simulator visuals and miss the motion-critical dynamics that actually matter on real hardware. Closing this sim-to-real gap without manual per-task fine-tuning is a key bottleneck for generalist VLAs.

## Method
Dual-system architecture:
- **High-level planner** that infers **object-centered chains-of-affordances** to structure the task.
- **Low-level actor** that executes and validates plans in real time using a **tokenized action space**.

The split is designed to prioritize motion-critical dynamics and filter out task-irrelevant visual features, easing domain transfer. An automated data-generation pipeline produces manipulation skills, removing the need for manual fine-tuning.

## Results
Reported to "consistently outperform previous VLA baselines under diverse real-world environments and domain shifts" across **bimanual, dexterous, and long-horizon** manipulation tasks. (Specific benchmark numbers not stated in abstract.)

## Significance
A counterpoint to "scale real teleop data" approaches: leans on **synthesis + structural priors (affordance chains, tokenized actions)** to get sim-trained skills working zero-shot on real hardware. Sits next to [[X-Sim|CoRL-2025-X-Sim]] and [[DreamGen|CoRL-2025-DreamGen]] in the synthesized-data-for-VLA cluster.

## Links
- OpenReview: https://openreview.net/forum?id=H4SyKHjd4c

## Related pages
- [[X-Sim|CoRL-2025-X-Sim]]
- [[DreamGen|CoRL-2025-DreamGen]]
- [[Genie Envisioner|ICLR-2026-Genie-Envisioner]]
- [[OneTwoVLA|ICLR-2026-OneTwoVLA]]

← Back to [[ICLR-2026]]
