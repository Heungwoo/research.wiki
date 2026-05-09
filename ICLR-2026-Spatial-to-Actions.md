# FALCON — Grounding VLAs in Spatial Foundation Priors

> **Venue:** ICLR 2026 / **Category:** VLA Architecture — Spatial grounding / **Trend tag:** Spatial / 3D for VLA

## Approach diagram

```mermaid
flowchart LR
  RGB[RGB] --> SFM[Spatial foundation model<br/>3D priors from RGB]
  RGB --> VLM[VL backbone]
  SFM --> Tok[3D spatial tokens]
  VLM --> Head[Spatial-Enhanced Action Head]
  Tok --> Head
  Head --> Act[Action]
  Depth[Optional depth/pose] -.-> ESM[Embodied Spatial Model] -.-> Head
```

## Problem
VLAs act in 3D but read the world through 2D encoders. Prior 3D fusion approaches concatenate geometry into the VL backbone, which can disrupt language reasoning or require retraining when sensor configurations change.

## Method
FALCON injects rich 3D spatial tokens — produced by a spatial foundation model from RGB alone — directly into the action head, leaving the VL backbone untouched. An optional Embodied Spatial Model fuses depth or pose without retraining the backbone, and a Spatial-Enhanced Action Head consumes the spatial tokens.

## Results
Evaluated on three simulation benchmarks and eleven real-world manipulation tasks. Reports state-of-the-art and robustness to clutter, spatial-prompt conditioning, and variations in object scale and height. Specific per-benchmark numbers (not stated in abstract).

## Significance
The "3D enters at the action head, not the backbone" design is the distinguishing claim, complementary to [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] (alignment loss) and [[SP-VLA|ICLR-2026-Spatially-Guided]] (pretraining). The optional depth/pose fusion without retraining is practically attractive for real robots with shifting sensor stacks.

## Links
- OpenReview: https://openreview.net/forum?id=fzmittHfq3

## Related pages
- [[Spatial Forcing|ICLR-2026-Spatial-Forcing]]
- [[SP-VLA|ICLR-2026-Spatially-Guided]]
- [[PA3FF|ICLR-2026-PA3FF]]

← Back to [[ICLR-2026]]
