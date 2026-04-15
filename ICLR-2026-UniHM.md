# UniHM — Unified Dexterous Hand Manipulation with VLM

> **Venue:** ICLR 2026
> **Category:** Dexterous Manipulation
> **Trend tag:** Trend 6

## Approach diagram

```mermaid
flowchart LR
  Inst[Natural language instruction] --> VLM[VLM]
  Img[Image] --> VLM
  VLM --> Cond[Task conditioning]
  Cond --> Ctrl[Single VLM-conditioned controller]
  H1[6-finger hand A] --> Norm[Normalized action representation]
  H2[16-DoF hand B] --> Norm
  H3[Anthropomorphic hand C] --> Norm
  Norm --> Ctrl
  Ctrl --> Act[Hand-specific action]
```

## Problem
Dexterous manipulation has historically used **per-task, per-hand** pipelines. Each new task or new hand required retraining. A **generalist** dexterous-hand policy driven by natural language had not previously existed at credible quality.

## Method
A single **VLM-conditioned controller** trained across **multiple dexterous hands** (different DOF counts, different morphologies) and **multiple tasks**. Cross-hand generalization enabled by a normalized action representation (similar in spirit to [[OmniSAT|ICLR-2026-OmniSAT]]); task conditioning from a VLM that interprets natural-language instructions.

## Results
Strong **zero-shot or few-shot** generalization to new dexterous tasks and hand morphologies, where prior work required per-case training.

## Significance
The first credibly **"generalist" dexterous manipulation policy** — the dexterous analog to π0 for tabletop manipulation. Strongest evidence that dexterous manipulation can be treated as a **data problem** rather than a specialized research area.

## Links
- ICLR 2026 listing

## Related pages
- [[EgoDex|ICLR-2026-EgoDex]] (data substrate)
- [[DexNDM|ICLR-2026-DexNDM]] (sim-to-real)
- [[RFS|ICLR-2026-RFS]] (residual RL on top)
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] (humanoid extension)

← Back to [[ICLR-2026]]
