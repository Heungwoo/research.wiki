# X-VLA — Soft-Prompted Transformer as Scalable Cross-Embodiment VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Cross-Embodiment
> **Trend tag:** Trend 4

## Approach diagram

```mermaid
flowchart LR
  D1[Dataset 1: Franka] --> SP1[Soft prompt 1<br/>few learned tokens]
  D2[Dataset 2: UR5] --> SP2[Soft prompt 2]
  D3[Dataset 3: dex hand] --> SP3[Soft prompt 3]
  SP1 --> B[SHARED Transformer Backbone]
  SP2 --> B
  SP3 --> B
  B --> A[Action]
```

## Problem
Joint training on Open-X-Embodiment-style datasets causes **negative transfer**: mixing robots with different dynamics, sensors, and action spaces pulls the backbone in conflicting directions. Naive joint training either loses per-embodiment performance or fails to scale.

## Method
Attach a small set of **learned soft-prompt tokens per dataset / embodiment**. The backbone is **completely shared** across embodiments; only the prompt is swapped at training and inference. This gives the backbone a clean "which robot am I?" signal so it can specialize internal computation without sacrificing shared representations.

## Results
Demonstrates clean **scaling laws** across heterogeneous robot datasets — adding more embodiments and more data **monotonically improves** per-embodiment performance, which naive joint training cannot achieve. Soft-prompted design matches or exceeds per-robot specialized baselines.

## Significance
Converts cross-embodiment scaling from an architecture problem into a **data problem**. Soft prompts are extremely lightweight (a few tokens per embodiment), so adding a new robot to an existing policy is cheap. Probably the cleanest scaling story in 2026 VLA research.

## Links
- ICLR 2026 listing

## 📖 In-depth cross-paper review
For how X-VLA compares to the full cross-embodiment landscape (soft-prompt vs. unified tokens vs. invariant latents vs. human-video bridging vs. morphology-aware vs. scale+prompt vs. world-model): **[[Cross-Embodiment Training Review|Review-Cross-Embodiment]]**.

## Related pages
- [[XR-1|ICLR-2026-XR-1]] (UVMC alternative)
- [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]] (MoE alternative)
- [[OmniSAT|ICLR-2026-OmniSAT]] (tokenizer-level alternative)

← Back to [[ICLR-2026]]
