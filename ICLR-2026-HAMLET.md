# HAMLET — Switch Your VLA into a History-Aware Policy

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Memory
> **Trend tag:** Memory / long horizon

## Approach diagram

```mermaid
flowchart LR
  Obs[Per-step observation] --> VLA[Pretrained VLA<br/>FROZEN]
  Past[Past observations] --> Mem[Light attention module<br/>HAMLET]
  Mem --> MT[Moment tokens<br/>compressed event summaries]
  MT --> VLA
  VLA --> A[Action]
```

## Problem
Most VLAs are trained on tasks short enough to fit the backbone's context window. Long-horizon tasks (fold this laundry pile; assemble this kit) require memory of events from many seconds ago. Naive trajectory concatenation either explodes context or causes the model to memorize specific trajectories.

## Method
**Plug-and-play memory module** on top of any pretrained VLA. Maintains a small set of **"moment tokens"** that summarize key events, updated by a lightweight attention mechanism. At each control step the VLA attends to moment tokens as additional context. The base VLA is **not** retrained — only the memory module is.

## Results
Improved success rates on long-horizon manipulation without memorization of specific trajectories, validated by held-out scene configurations.

## Significance
Plug-and-play design makes long-horizon capability a cheap add-on, not a reason to retrain the whole model. Introduces a principled distinction between **context** (raw window) and **memory** (compressed past-but-relevant info).

## Links
- ICLR 2026 listing

## 📖 In-depth cross-paper review
For a comparison with all major VLA memory architectures (MEM, MemoryVLA, MemER, SAM2Act+, etc.) — categorized into 6 groups with pros/cons: **[[VLA Memory Architectures Review|Review-VLA-Memory]]**.

## Related pages
- [[MemoryVLA|ICLR-2026-MemoryVLA]] (perceptual + cognitive memory bank)

← Back to [[ICLR-2026]]
