# LIBERO-Plus — Progressive Robustness Benchmark for Visual-Language-Action Models

> **Venue:** CVPR 2026 (Poster #38735)
> **Category:** Benchmark / Robustness
> **Trend tag:** Trend 6 (robustness backlash)
> **Affiliations:** Fudan + Shanghai AI Lab

## Approach diagram

```mermaid
flowchart LR
  LIB["LIBERO base benchmark"] --> PERT["7-axis perturbation framework"]
  PERT --> AX1["lighting"]
  PERT --> AX2["camera pose"]
  PERT --> AX3["object texture"]
  PERT --> AX4["distractor objects"]
  PERT --> AX5["language paraphrase"]
  PERT --> AX6["scene clutter"]
  PERT --> AX7["physics parameter"]
  AX1 --> EVAL["evaluate top VLAs"]
  AX2 --> EVAL
  AX3 --> EVAL
  AX4 --> EVAL
  AX5 --> EVAL
  AX6 --> EVAL
  AX7 --> EVAL
  EVAL --> RES["95% → less than 30%"]
```

## Problem

Standard LIBERO numbers are at saturation — top VLAs all report **95 %+**. But the benchmark conditions are nearly identical to training. The question: how brittle are these models under modest, realistic perturbations?

## Method

An **automated 7-axis perturbation framework** that systematically varies lighting, camera pose, object texture, distractors, language paraphrasing, scene clutter, and physics parameters in LIBERO. Each axis can be scaled independently, producing a "**progressive robustness**" suite.

## Results

**Top VLAs drop from 95 %+ to under 30 %** under modest perturbations. The exact axes that hurt most vary by model.

## Significance

LIBERO-Plus is the **single most important benchmark paper at CVPR 2026** for the practical state of VLAs. It calls out benchmark inflation explicitly and provides the tooling to re-evaluate every 2024–2026 paper. Expect a wave of follow-up work re-reporting numbers on the perturbed version. The clearest 2026 echo of [[RoboArena|ICLR-2026-RoboArena]]-style honest evaluation.

## Links

- CVPR Poster: #38735

## Related pages

- [[RoboArena ∞|ICLR-2026-RoboArena]] · [[ManipBench|CoRL-2025-ManipBench]] · [[WorldGym|ICLR-2026-WorldGym]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
