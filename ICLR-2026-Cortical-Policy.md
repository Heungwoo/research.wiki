# Cortical Policy — Dual-Stream View Transformer

> **Venue:** ICLR 2026
> **Category:** VLA architecture · View transformer
> **Trend tag:** Dual-stream perception

## Approach diagram

```mermaid
flowchart LR
  Views[Multi-view obs] --> S[Static-view stream<br/>3D-foundation keypoint alignment]
  Views --> D[Dynamic-view stream<br/>egocentric gaze pretraining]
  S --> Fuse[Fuse + language conditioning]
  D --> Fuse
  Fuse --> Act[Action]
```

## Problem
Existing view-transformer policies extract features in a view-specific way, leading to weak spatial reasoning and poor adaptation when the manipulation context shifts. The paper attributes this to the lack of separate mechanisms for stable geometric understanding versus dynamic, gaze-like attention.

## Method
A biologically-inspired **dual-stream** view transformer:
- **Static-view stream** — aligns keypoint geometric features derived from a pretrained 3D foundation model.
- **Dynamic-view stream** — pretrained on **egocentric gaze estimation** for position-aware adaptive attention, mirroring the cortical dorsal pathway.

The two streams are fused and conditioned on language to predict actions for spatially complex tasks.

## Results
Evaluated on **RLBench**, **COLOSSEUM** (described as challenging), and real-world tasks; reported to substantially outperform SOTA baselines (specific numbers not stated in abstract).

## Significance
A neuroscience-motivated decomposition of perception in robot policies: separate the "what/where" geometric channel from the dynamic gaze-like channel. Sits alongside other 2026 work that questions monolithic visual encoders for manipulation and provides a concrete fusion recipe.

## Links
- OpenReview: <https://openreview.net/forum?id=eWe8zqGvs5>

## Related pages
- [[RoboInter|ICLR-2026-RoboInter]]
- [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]

← Back to [[ICLR-2026]]
