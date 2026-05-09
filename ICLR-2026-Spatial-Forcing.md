# Spatial Forcing — Implicit 3D Alignment for VLAs

> **Venue:** ICLR 2026 / **Category:** VLA Architecture — Spatial grounding / **Trend tag:** Spatial / 3D for VLA

## Approach diagram

```mermaid
flowchart LR
  RGB[RGB observation] --> VLA[VLA backbone<br/>2D-pretrained VLM]
  VLA --> Mid[Intermediate visual embeddings]
  Mid -->|alignment loss| Geo[Pretrained 3D foundation model<br/>geometric features]
  Mid --> Act[Action head]
```

## Problem
VLAs inherit 2D-pretrained VLM backbones and lack spatial awareness. Existing 3D fixes either ingest noisy depth sensors or rely on incomplete depth estimation, which adds engineering cost without fully solving the geometry gap.

## Method
Spatial Forcing aligns the VLA's intermediate visual embeddings with geometric features produced by a pretrained 3D foundation model. The alignment is implicit — no 3D sensor input or explicit depth prediction is added — so the policy is forced to encode spatial structure inside its existing 2D visual stream.

## Results
Reports state-of-the-art over both 2D and 3D-based VLA approaches across simulation and real-world robot tasks, with up to 3.8x training acceleration and improved data efficiency. Specific benchmark numbers (not stated in abstract).

## Significance
Sits in the same 2026 cluster as [[Spatially Guided|ICLR-2026-Spatially-Guided]] and [[FALCON|ICLR-2026-Spatial-to-Actions]] but takes the most lightweight stance: keep the 2D backbone, just add an alignment loss to a frozen 3D foundation model. A useful data-point that "3D awareness" can be a training-time signal rather than an architectural change.

## Links
- OpenReview: https://openreview.net/forum?id=euMVC1DO4k

## Related pages
- [[Spatially Guided Training|ICLR-2026-Spatially-Guided]]
- [[FALCON|ICLR-2026-Spatial-to-Actions]]
- [[PA3FF|ICLR-2026-PA3FF]]

← Back to [[ICLR-2026]]
