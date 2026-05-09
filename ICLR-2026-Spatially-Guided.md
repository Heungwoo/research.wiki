# SP-VLA — Spatially Guided Training for VLAs

> **Venue:** ICLR 2026 / **Category:** VLA Training — Spatial pretraining / **Trend tag:** Spatial / 3D for VLA

## Approach diagram

```mermaid
flowchart LR
  Web[Web + robot data<br/>points / boxes / trajectories] --> Pre[Spatial grounding pre-training<br/>VLM with spatial priors]
  Pre --> Post[Spatially guided action post-training<br/>spatial prompting]
  Post --> Act[Action]
```

## Problem
VLAs lack transferable spatial understanding, and bolting on 3D inputs is brittle. The paper argues a VLM that can natively predict points, boxes, and trajectories will produce richer spatial priors to guide downstream action synthesis.

## Method
Two-stage recipe. (1) **Spatial grounding pre-training:** scale up point / box / trajectory prediction on web-scale and robot-specific data so the VLM acquires general spatial competence. (2) **Spatially guided action post-training:** "spatial prompting" encourages the model to emit spatial priors that the action head consumes during fine-tuning.

## Results
On SimplerEnv: Google Robot 66.1 -> 84.6, WidowX 54.7 -> 73.2. Reports state-of-the-art on SimplerEnv plus stronger generalization to unseen objects, paraphrased instructions, and long-horizon real-world perturbations. Baseline identity (not stated in abstract).

## Significance
Where [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] aligns to a frozen 3D model and [[FALCON|ICLR-2026-Spatial-to-Actions]] injects 3D tokens at the action head, SP-VLA puts the spatial competence inside the VLM itself via pretraining. Together the three papers map out a design space for "where does the 3D signal enter a VLA?".

## Links
- OpenReview: https://openreview.net/forum?id=eKhOrQWAVJ

## Related pages
- [[Spatial Forcing|ICLR-2026-Spatial-Forcing]]
- [[FALCON|ICLR-2026-Spatial-to-Actions]]
- [[MV-RoboBench|ICLR-2026-Seeing-Across-Views]]

← Back to [[ICLR-2026]]
