# MG-Select — Verifier-free Test-Time Sampling for VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Inference / Test-time scaling
> **Trend tag:** Test-time scaling / inference

## Approach diagram

```mermaid
flowchart LR
  Obs[Observation + Instruction] --> VLA[VLA samples N candidates]
  Obs --> REF[Same VLA, masked state/lang<br/>→ reference distribution]
  VLA --> KL[KL divergence to reference<br/>= confidence score]
  REF --> KL
  KL --> PICK[Select highest-confidence action]
```

## Problem
Single-shot VLA inference often fails on high-precision tasks. Existing test-time scaling for VLAs relies on **external verifiers** that need extra training and break on unseen conditions. The paper asks whether action selection can be done using only the VLA's own internals.

## Method
**MG-Select** generates multiple action candidates and scores them by **KL divergence from a reference distribution** produced by running the same VLA with state and language inputs randomly masked. The masked run captures the model's task-agnostic action prior; candidates closer to the conditional output and farther from this unconditional prior are picked. Training applies dropout on state and language conditions so the model learns both conditional and unconditional distributions jointly.

## Results
The abstract reports MG-Select consistently improves base models across simulation and real-world benchmarks. (Specific numbers not stated in abstract.)

## Significance
Brings the **classifier-free-guidance** philosophy from generative modeling into VLA test-time scaling: no auxiliary verifier, no second model, just the policy compared against itself with conditioning ablated. A lightweight alternative to [[RoboMonkey|CoRL-2025-RoboMonkey]]-style external scoring and complementary to action-chunk verifier methods. Interesting precedent for self-confidence-based deployment of VLAs.

## Links
- OpenReview: https://openreview.net/forum?id=UD4Rw8MOEK

## Related pages
- [[RoboMonkey|CoRL-2025-RoboMonkey]] — best-of-N with external scoring
- [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
