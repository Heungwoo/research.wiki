# AutoQVLA — Channel-Aware Quantization

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Efficiency
> **Trend tag:** Efficiency

## Approach diagram

```mermaid
flowchart LR
  W[VLA weights] --> S[Per-channel<br/>sensitivity analysis]
  S --> H[High-sensitivity channels]
  S --> L[Low-sensitivity channels]
  H --> HK[Keep in high precision]
  L --> LQ[Aggressively quantize]
  HK --> M[Mixed-precision VLA<br/>~70% VRAM reduction]
  LQ --> M
```

## Problem
Naive uniform quantization (e.g., INT8 across all weights) causes a disproportionate accuracy drop on manipulation. Some channels carry significantly more information about action precision than others, and uniform quantization treats them identically.

## Method
**Selective quantization** based on per-channel sensitivity analysis:
- High-sensitivity channels stay in high precision
- Redundant / low-sensitivity channels get aggressive compression

The "not all channels are equal" framing is supported by empirical analysis of where quantization damage localizes inside a trained VLA.

## Results
**~70% VRAM reduction** with negligible drop in downstream manipulation success rate, significantly outperforming uniform quantization at the same compression budget.

## Significance
Makes larger VLAs deployable on commodity GPUs and opens the door to on-device inference. The empirical channel-sensitivity map is itself a useful artifact for future efficient-VLA work.

## Links
- ICLR 2026 listing

## Related pages
- [[HyperVLA|ICLR-2026-HyperVLA]]
- [[π0.6|ICLR-2026-pi06]]

← Back to [[ICLR-2026]]
