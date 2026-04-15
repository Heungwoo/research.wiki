# HyperVLA — Efficient Inference via Hypernetworks

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Efficiency
> **Trend tag:** Trend 1 / efficiency

## Approach diagram

```mermaid
flowchart LR
  T[Task description + env] --> H[Large VLM<br/>HYPERNETWORK<br/>runs ONCE per task]
  H --> W[Generated weights for<br/>compact task-specific policy]
  W --> P[Compact policy<br/>runs every control step]
  Obs[Observation] --> P
  P --> A[Action]
```

## Problem
Billion-parameter VLAs deliver strong generalization but demand significant inference compute, limiting deployment to high-end hardware. Distillation and quantization help but trade accuracy.

## Method
Use a **hypernetwork**: the large VLM reads the task and environment **once** and generates the weights of a small task-specific policy. At deployment only the compact policy runs per control step; the hypernetwork sits idle. This is structurally different from distillation — the compact policy is **generated per task** rather than learned once.

## Results
Large inference-time FLOPs reduction with minimal accuracy loss; the generated per-task policies are small enough to run on constrained hardware.

## Significance
A third path (alongside distillation and quantization) for deploying large VLAs. Suggests an interesting research direction: if the hypernetwork can condition on more than the task description (specific robot, environment, user preferences), it could produce true **per-deployment specialized policies** without fine-tuning.

## Links
- ICLR 2026 listing

## Related pages
- [[AutoQVLA|ICLR-2026-AutoQVLA]] (alternative efficiency approach)
- [[π0.6|ICLR-2026-pi06]] (target hardware budget)

← Back to [[ICLR-2026]]
