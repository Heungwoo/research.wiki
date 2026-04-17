# Robo2VLM-1 — VQA Dataset from Large-Scale Robot Manipulation Trajectories

> **Venue:** NeurIPS 2025 **(Spotlight, Datasets & Benchmarks track)** · **Authors:** UC Berkeley (Goldberg lab) · **arXiv:** [2505.15517](https://arxiv.org/abs/2505.15517)
> **Category:** Data & Benchmarks

## Approach diagram

```mermaid
flowchart LR
  Data[176k real robot trajectories<br/>3,396 tasks / 463 scenes] --> Extract[Extract non-visual ground-truth:<br/>EE pose · gripper · force]
  Extract --> Q[Auto-generate VQA questions]
  Q --> Types[Spatial / goal / interaction reasoning]
  Types --> Dataset[Robo2VLM-1:<br/>684,710 VQA pairs]
```

## Problem
VLM benchmarks like MMMU measure reasoning on *static images*. But a VLA's real test is **reasoning about actions, forces, contacts, and goals** — concepts that don't show up well in image-only QA. [[ManipBench|CoRL-2025-ManipBench]] was a first step (12,617 questions on manipulation reasoning); Robo2VLM-1 scales it up using **robot proprioception as non-visual ground-truth**.

## Method
Take 176k real robot manipulation trajectories across 463 scenes / 3,396 tasks. Extract per-trajectory:
- **End-effector pose** at each timestep
- **Gripper state** (open/closed + force)
- **Contact forces** from F/T sensors

Use these as **ground truth labels** for auto-generated VQA questions:
- *Spatial:* "Where will the gripper be in 0.5 s?"
- *Goal:* "Is the object in the gripper?"
- *Interaction:* "Is the gripper in contact with the object?"
- And many more.

Output: **684,710 VQA pairs** grounded in real robot physics, not human annotation.

## Results
- Test-of-time dataset — enables principled VLM evaluation on manipulation reasoning.
- Complements the ICLR 2026 [[VLM4VLA|ICLR-2026-VLM4VLA]] finding that VLM scores don't predict manipulation success: Robo2VLM-1 gives a benchmark where they *should* correlate more tightly.

## Significance
**NeurIPS 2025 Spotlight.** The **first large-scale VQA dataset grounded in robot proprioception** — moves VLM evaluation from "does it understand the scene?" to "does it understand what the robot can do?"

Seeds the ICLR 2026 dataset cluster ([[RoboCasa365|ICLR-2026-RoboCasa365]], [[RoboArena ∞|ICLR-2026-RoboArena]], [[EgoDex|ICLR-2026-EgoDex]]) and feeds directly into [[VLM4VLA|ICLR-2026-VLM4VLA]]'s analysis.

## Links
- arXiv: https://arxiv.org/abs/2505.15517
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/121678
- Project: https://berkeleyautomation.github.io/robo2vlm/

## Related pages
- [[ManipBench|CoRL-2025-ManipBench]] (CoRL 2025 ancestor)
- [[VLM4VLA|ICLR-2026-VLM4VLA]] (ICLR 2026 analysis paper)
- [[Review: VLM4VLA|Review-VLM4VLA]]

← Back to [[NeurIPS-2025]]
