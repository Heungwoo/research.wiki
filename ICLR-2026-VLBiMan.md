# VLBiMan — Vision-Language Anchored One-Shot Bimanual Manipulation

> **Venue:** ICLR 2026
> **Category:** Bimanual Manipulation — One-Shot Demonstration
> **Trend tag:** Data efficiency / generalization

## Approach diagram

```mermaid
flowchart LR
  Demo[Single human demo] --> Decomp[Task-aware spatiotemporal decomposition]
  Decomp --> Anchors[Invariant primitives as anchors]
  VL[Vision-language grounding] --> Adapt[Per-component adaptation]
  Anchors --> Adapt
  Adapt --> Exec[Mixed sync/async bimanual execution]
```

## Problem
Bimanual manipulation policies typically require large teleoperation datasets and degrade under scene variation. Prior one-shot or imitation approaches cannot easily handle background changes, object repositioning, or cross-embodiment transfer without retraining.

## Method
VLBiMan decomposes a single demonstration into invariant primitives ("anchors") plus adaptable components, then uses vision-language grounding (semantic parsing + geometric feasibility constraints) to re-bind anchors to new scenes. The framework supports mixed synchronous/asynchronous arm coordination and is training-free at deployment for visual variations.

## Results
Reports drastically reduced demonstration requirements vs. imitation baselines, compositional generalization through atomic-skill splicing for long-horizon tasks, robustness to novel semantically similar objects and disturbances, and cross-embodiment transfer without retraining. (Specific success-rate numbers not stated in abstract.)

## Significance
Pushes one-shot demonstration learning into the bimanual regime by leveraging VLM grounding as the adaptation layer rather than scaling data. Aligns with the broader 2026 trend of using VLM priors to amortize the demonstration burden in contact-rich, multi-arm settings.

## Links
- OpenReview: https://openreview.net/forum?id=he86smZzRk

## Related pages
- [[MoMaGen|ICLR-2026-MoMaGen]]
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]

← Back to [[ICLR-2026]]
