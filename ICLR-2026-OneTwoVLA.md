# OneTwoVLA — Unified VLA with Adaptive Reasoning

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Reasoning / Dual-System
> **Trend tag:** Adaptive reasoning · System-1/System-2 unification

## Approach diagram

```mermaid
flowchart LR
  Obs[Vision + language] --> M[Single unified VLA]
  M -- critical moment --> R[System-2: explicit reasoning]
  M -- otherwise --> A[System-1: action from last reasoning]
  R --> A
  A --> Act[Action]
```

*See Figure 1 of the original paper for the authors' own architecture diagram (link below).*

## Problem
Most "dual-system" VLAs split reasoning and acting across two separate models, which forces a fixed cadence and complicates training. OneTwoVLA argues both modes should live in **one** model that decides on its own when to reason explicitly and when to act on the most recent reasoning.

## Method
A single VLA backbone trained to **adaptively switch** between two modes: it generates explicit reasoning traces at critical moments (e.g., subgoal transitions, error states) and emits actions conditioned on the most recent reasoning otherwise. Training relies on a **scalable synthesis pipeline** for embodied reasoning–centric vision-language data, co-trained with robot demonstrations.

## Results
Demonstrates four capabilities on long-horizon dexterous tasks (e.g., making hotpot, mixing cocktails): long-horizon planning, error detection/recovery, natural human-robot interaction, and visual-grounding generalization. Specific success-rate numbers are (not stated in abstract).

## Significance
Pushes back against rigid dual-system designs (e.g., π0.5/Helix-style splits) by showing one transformer can host both modes if the data is right. Aligns with the broader 2026 trend of **reasoning-augmented VLAs** ([[Vlaser|ICLR-2026-Vlaser]], [[InstructVLA|ICLR-2026-InstructVLA]], [[Embodied R1|ICLR-2026-Embodied-R1]]) but distinguishes itself by making the System-1/System-2 boundary *learned and adaptive* rather than architectural.

## Links
- OpenReview: https://openreview.net/forum?id=tWMfhoP3as

## Related pages
- [[Vlaser|ICLR-2026-Vlaser]] (synergistic embodied reasoning)
- [[InstructVLA|ICLR-2026-InstructVLA]]
- [[Embodied R1|ICLR-2026-Embodied-R1]]
- [[HybridVLA|ICLR-2026-HybridVLA]] (different "unified" angle: AR + diffusion)

← Back to [[ICLR-2026]]
