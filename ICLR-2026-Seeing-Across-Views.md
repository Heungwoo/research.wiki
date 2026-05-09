# MV-RoboBench — Multi-View Spatial Reasoning Benchmark

> **Venue:** ICLR 2026 / **Category:** Benchmark — Spatial reasoning / **Trend tag:** Spatial / 3D for VLA

## Approach diagram

```mermaid
flowchart LR
  Views[Multi-camera robot scenes] --> QA[1.7k curated QA items<br/>8 subtasks: spatial + execution]
  QA --> Eval[VLM eval<br/>open + closed source, CoT variants]
  Eval --> Cmp[Compare to human baseline]
```

## Problem
VLM spatial-reasoning benchmarks are mostly single-image. Real robots use multiple cameras, and strong single-view scores do not predict multi-view robotic competence.

## Method
MV-RoboBench: 1.7k manually curated QA items across 8 subtasks split into spatial-understanding and robotic-execution categories. Evaluates open- and closed-source VLMs, including Chain-of-Thought-inspired variants, and compares to a human baseline with standardized protocols.

## Results
Three headline findings: (1) state-of-the-art VLMs remain far below human performance on multi-view robotic tasks; (2) multi-view spatial-reasoning ability correlates positively with robotic execution performance; (3) single-view benchmark performance does not reliably transfer to multi-view robotic settings. Specific per-model numbers (not stated in abstract).

## Significance
Provides the diagnostic counterpart to method papers like [[Spatial Forcing|ICLR-2026-Spatial-Forcing]], [[SP-VLA|ICLR-2026-Spatially-Guided]], and [[FALCON|ICLR-2026-Spatial-to-Actions]]: a way to measure whether a VLM/VLA actually has the multi-view spatial competence those methods claim to instill, rather than relying on single-image proxies.

## Links
- OpenReview: https://openreview.net/forum?id=jXDZJAfRZB

## Related pages
- [[Spatial Forcing|ICLR-2026-Spatial-Forcing]]
- [[SP-VLA|ICLR-2026-Spatially-Guided]]
- [[FALCON|ICLR-2026-Spatial-to-Actions]]

← Back to [[ICLR-2026]]
