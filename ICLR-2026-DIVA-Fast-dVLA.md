# DIVA & Fast-dVLA — Accelerating Discrete-Diffusion VLAs

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Efficiency
> **Trend tag:** Trend 1

## Approach diagram

```mermaid
flowchart LR
  subgraph Naive[Naive denoising]
    N0[Mask] --> N1[Denoise step 1] --> N2[Step 2] --> N3[...] --> Nout[Out]
  end
  subgraph DIVA
    D0[Mask] --> D1[Denoise step 1<br/>+ TOKEN SUBSTITUTION on low-conf]
    D1 --> Dout[Out, fewer steps]
  end
  subgraph FastdVLA[Fast-dVLA]
    F0[Mask] --> Fopt[Jointly optimize<br/>step count + schedule]
    Fopt --> Fout[Out, real-time latency]
  end
```

## Problem
First-generation discrete-diffusion VLAs ([[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]], [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]]) match or beat flow matching on accuracy but still lag on **wall-clock latency** vs the heavily optimized [[π0.6|ICLR-2026-pi06]] action expert. Closing this gap is necessary before discrete diffusion can be a drop-in production replacement.

## Method
Two complementary attacks:
- **DIVA** introduces an inference-time **token substitution** scheme — instead of re-running full denoising passes, low-confidence tokens are substituted in-place from an alternative distribution, parallelizing what would otherwise be sequential refinement.
- **Fast-dVLA** jointly optimizes the **number of denoising steps** and the **sampling schedule**, pushing discrete-diffusion VLAs into the real-time regime.

Both preserve the single-transformer, cross-entropy-trained design.

## Results
Both report large wall-clock speedups at comparable accuracy. Fast-dVLA explicitly targets parity with π0.6-class latency on standard hardware.

## Significance
Addresses the final obstacle to widespread discrete-diffusion VLA adoption. If latency parity holds in production, discrete diffusion has no remaining cost disadvantage relative to flow matching — and the unification argument (single transformer, single objective) becomes decisive.

## Links
- Fast-dVLA arXiv: https://arxiv.org/html/2603.25661v1
- (DIVA listing — to be added)

## Related pages
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]
- [[π0.6|ICLR-2026-pi06]] (latency target)

← Back to [[ICLR-2026]]
