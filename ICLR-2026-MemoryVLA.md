# MemoryVLA — Perceptual-Cognitive Memory in VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Memory
> **Trend tag:** Memory / long horizon

## Approach diagram

```mermaid
flowchart LR
  Obs[Observation history] --> P[Perceptual memory bank<br/>compressed visual embeddings]
  Obs --> C[Cognitive memory bank<br/>text-valued propositions<br/>from VLM language head]
  P --> Q[Query at each step]
  C --> Q
  Q --> Pol[Policy]
  Pol --> A[Action]
  C --> Dbg[Inspectable for debugging<br/>what did the policy KNOW?]
```

## Problem
Like [[HAMLET|ICLR-2026-HAMLET]]: long-horizon manipulation needs memory beyond a typical attention window. MemoryVLA takes a more ambitious view by distinguishing **perceptual** memory (raw visual features) from **cognitive** memory (higher-level symbolic facts).

## Method
Two memory banks:
- **Perceptual bank:** compressed visual embeddings of recent frames
- **Cognitive bank:** higher-level propositions from the VLM's language head, **text-valued** (not latent) so they are interpretable

Policy queries both at each step.

## Results
Competitive or superior long-horizon performance vs context-only and single-bank baselines, with the added benefit of **introspectable** memory contents.

## Significance
Mirrors human memory architecture (perceptual ↔ cognitive) and bets that interpretable symbolic memory will be more robust at long horizons than raw-embedding memory. A concrete step toward **debuggable** VLAs — you can read the cognitive memory as text.

## Links
- ICLR 2026 listing

## 📖 In-depth cross-paper review
For a comparison with all major VLA memory architectures (MEM, HAMLET, MemER, SAM2Act+, etc.) — categorized into 6 groups with pros/cons: **[[VLA Memory Architectures Review|Review-VLA-Memory]]**.

## Related pages
- [[HAMLET|ICLR-2026-HAMLET]]

← Back to [[ICLR-2026]]
