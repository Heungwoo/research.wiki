# OmniSAT — Compact Action Token via B-Spline Encoder

> **Venue:** ICLR 2026
> **Category:** Action Tokenizer
> **Trend tag:** Trend 4

## Approach diagram

```mermaid
flowchart LR
  A6[6-DoF arm action chunk] --> N[B-Spline normalization<br/>DOF-independent]
  A16[16-DoF hand action chunk] --> N
  N --> Q[Vector quantization<br/>SHARED vocabulary]
  Q --> T[Cross-embodiment tokens<br/>arms and hands speak the same language]
```

## Problem
Different robots have different DOF, control frequencies, and workspaces. A 6-DoF arm and a 16-DoF dexterous hand emit incompatible raw action streams. Existing tokenizers either bin per-platform (no sharing) or naively concat across platforms (artificial heterogeneity).

## Method
Two-stage encoding:
1. Raw action chunks normalized via **B-Spline parametrization** that captures smooth trajectories independent of DOF count
2. B-Spline coefficients quantized into a **shared compact token vocabulary**

Result: arms and hands emit comparable token streams in the same vocabulary.

## Results
Strong cross-embodiment transfer with a single action vocabulary, at comparable per-embodiment accuracy to specialized tokenizers.

## Significance
Complements [[X-VLA|ICLR-2026-X-VLA]] (soft prompts) and [[XR-1|ICLR-2026-XR-1]] (UVMC) — all three solve cross-embodiment scaling at the **tokenizer / interface** level rather than the backbone level. B-Spline normalization is the first tokenizer to explicitly exploit the smooth-trajectory prior of robot actions.

## Links
- ICLR 2026 listing

## Related pages
- [[FASTER|ICLR-2026-FASTER]]
- [[X-VLA|ICLR-2026-X-VLA]]
- [[XR-1|ICLR-2026-XR-1]]

← Back to [[ICLR-2026]]
