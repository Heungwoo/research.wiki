# FASTER — Powerful and Efficient AR VLAs with Learnable Action Tokenizer

> **Venue:** ICLR 2026
> **Category:** Action Tokenizer
> **Trend tag:** Trend 4 (cross-embodiment / efficiency)

## Approach diagram

```mermaid
flowchart LR
  A[Raw action chunk] --> R[RVQ encoder<br/>residual vector quantization]
  R --> T[Discrete action tokens<br/>higher compression than FAST]
  T --> Loss{Loss}
  Loss --> CE[Token cross-entropy]
  Loss --> DCT[DCT-based L1<br/>weights low-frequency error more]
```

## Problem
The FAST action tokenizer (2025) compressed action chunks into discrete tokens for AR or diffusion-based VLAs, but its compression ratio was modest and it treated all action dimensions equally. Higher compression directly reduces the number of tokens generated per control step.

## Method
- **Residual Vector Quantization (RVQ):** layered quantization for higher capacity in the same vocabulary size
- **DCT-based L1 reconstruction loss:** penalizes errors in low-frequency components more heavily, matching the natural spectral structure of robot actions (smooth trajectories matter most)
- **Block-wise decoding** so multiple tokens are generated per forward pass

## Results
Higher compression ratios than FAST at comparable or better downstream task success rates. Enables larger backbones to be used at the same inference compute budget.

## Significance
Action tokenizer design is becoming a competitive sub-area. FASTER establishes that **domain-specific priors** (DCT on trajectories) meaningfully improve tokenizer quality, and that tokenizer choice interacts with decoder architecture (block-wise decoding only pays off when tokens are compressed enough).

## Links
- ICLR 2026 listing

## Related pages
- [[OmniSAT|ICLR-2026-OmniSAT]] (B-Spline tokenizer alternative)
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] (consumer of tokenized actions)

← Back to [[ICLR-2026]]
