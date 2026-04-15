# HiMoE-VLA — Hierarchical Mixture-of-Experts for Generalist VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Cross-Embodiment
> **Trend tag:** Trend 4

## Approach diagram

```mermaid
flowchart TB
  In[Input] --> R1[Top-level router<br/>category: arm-like vs hand-like]
  R1 --> AB[Arm-balancing experts]
  R1 --> HB[Hand-balancing experts]
  AB --> R2a[Fine router]
  HB --> R2h[Fine router]
  R2a --> Ea[Specialized expert<br/>e.g., 6-DoF Franka]
  R2h --> Eh[Specialized expert<br/>e.g., 16-DoF hand]
  Ea --> A[Action]
  Eh --> A
```

## Problem
A single dense backbone trained jointly on heterogeneous robots and action spaces suffers from **negative transfer**: learning to control a 6-DoF arm and a 16-DoF hand with the same weights forces compromises that hurt both. Per-robot fine-tuning sacrifices the generalist benefit.

## Method
**Hierarchical Mixture-of-Experts:** different experts specialize for different action spaces and embodiments. A higher-level router balances **categories** of action space first, then routes to the fine-grained expert. Hierarchy prevents router collapse and maintains expert diversity during training.

## Results
Strong cross-embodiment performance without per-robot fine-tuning. Expert specialization is interpretable and aligns with natural action-space groupings.

## Significance
The MoE-based counterpart to [[X-VLA|ICLR-2026-X-VLA]] (soft prompts) and [[XR-1|ICLR-2026-XR-1]] (UVMC). All three are bets on **where** in the architecture embodiment heterogeneity should be handled — HiMoE places it in the feed-forward layers, X-VLA in the input prompt, XR-1 in the tokenizer / shared codebook.

## Links
- ICLR 2026 listing

## Related pages
- [[X-VLA|ICLR-2026-X-VLA]]
- [[XR-1|ICLR-2026-XR-1]]
- [[OmniSAT|ICLR-2026-OmniSAT]]

← Back to [[ICLR-2026]]
