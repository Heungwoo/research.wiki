# Opening the Sim-to-Real Door for Humanoid Pixel-to-Action Policy Transfer

> **Venue:** CVPR 2026
> **Category:** Humanoid Loco-Manipulation / Sim-to-Real
> **Trend tag:** Trend 2
> **Affiliations:** NVIDIA + UC Berkeley + CMU + CUHK

## Approach diagram

```mermaid
flowchart LR
  SIM["sim with articulated objects"] --> EXP["staged-reset exploration<br/>curriculum"]
  EXP --> RL["RL fine-tune<br/>GRPO"]
  RL --> POL["pixel-to-action policy<br/>pure RGB"]
  POL --> HUMANOID["humanoid robot"]
  HUMANOID --> RES["+31.7 % over<br/>human teleop"]
```

## Problem

Humanoid manipulation of articulated objects (doors, drawers, levers) from **pure RGB pixels** is one of the hardest sim-to-real benchmarks. RL exploration in sim is sparse; conventional resets miss the long-tail of failure modes.

## Method

Two contributions:

- **Staged-reset exploration** — curriculum-style reset distribution that gradually expands the difficulty of the initial state, ensuring the RL agent sees rare failure-recovery situations.
- **GRPO fine-tune** — Group Relative Policy Optimization (the algorithm popularized in LLM RL contexts) applied to the manipulation policy.

The result is a **pure RGB → action policy** on a humanoid that operates articulated objects in the real world.

## Results

**+31.7 % over human teleoperation** on the articulated-object loco-manipulation suite. Substantial real-world deployment evidence.

## Significance

Pure-pixel humanoid manipulation that *beats* human teleop is a striking result. Suggests that for articulated objects, **visual policies have a precision ceiling above human teleop** when trained with enough diversity. Companion to [[VIRAL|CVPR-2026-VIRAL]] (same labs, infrastructure-focused). Closest sibling: [[Visual Imitation → Humanoid|CoRL-2025-Visual-Imitation-Humanoid]] (CoRL 2025 best student paper).

## Links

- arXiv: [2512.01061](https://arxiv.org/abs/2512.01061)

## Related pages

- [[VIRAL|CVPR-2026-VIRAL]] (companion) · [[Visual Imitation → Humanoid|CoRL-2025-Visual-Imitation-Humanoid]] · [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]
- [[RL for VLA|RL]] · [[Cross-Embodiment review|Review-Cross-Embodiment]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
