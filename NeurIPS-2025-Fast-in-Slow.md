# Fast-in-Slow (FiS-VLA) — Dual-System Unifying Fast Manipulation within Slow Reasoning

> **Venue:** NeurIPS 2025 · **arXiv:** [2506.01953](https://arxiv.org/abs/2506.01953)
> **Category:** Dual-System VLA

## Approach diagram

```mermaid
flowchart LR
  subgraph S2[System 2: slow VLM]
    VLM[VLM backbone<br/>reasoning, high capacity]
    S1param[⚡ System 1 params<br/>embedded inside]
  end
  Obs1[Visual obs, high-freq] --> S1param
  Obs2[Full multimodal obs, low-freq] --> VLM
  S1param --> A[Actions @ 117.7 Hz]
  VLM -. sparse updates .-> S1param
```

## Problem
Dual-system VLAs (GR00T N1, RoboDual, Hi-Robot) **cascade** System 1 and System 2 — S2 produces a plan/latent, S1 produces actions. But cascading introduces interface latency and requires a hand-designed interface. Can we get the benefits of dual-system (fast control + slow reasoning) in **one unified model**?

## Method
**Embed System-1 inside System-2** via **partial parameter sharing**. A subset of the VLM's parameters double as the fast action head; asynchronous inputs feed different subsets:
- High-frequency visual obs → System-1 parameters (fast path)
- Full multimodal obs → full System-2 (slow path)

This is an **embedded** dual-system — System 1 and System 2 are the same model with different activation patterns, not two separate models.

## Results
- **+8% sim / +11% real avg success** over prior SOTA dual-system baselines.
- **117.7 Hz control rate** — real-time servo loop despite a large VLM in the pipeline.

## Significance
Resolves the "dual-system overhead" problem without giving up dual-system benefits. Together with [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] (MoE separation) and [[ThinkAct|NeurIPS-2025-ThinkAct]] (RL visual plans), it establishes **three distinct architectural patterns** for the dual-system design space that ICLR 2026's WholeBodyVLA / HiMoE-VLA / AdaMoE then pick from.

## Links
- arXiv: https://arxiv.org/abs/2506.01953
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/119931

## 📖 In-depth review
For a long-form review with the paper's architecture figure, RLBench + real-robot accuracy numbers, ablations (shared-block count, 1:4 frequency ratio, loss components), and limitations: **[[In-Depth Review of Fast-in-Slow|Review-Fast-in-Slow]]**.

## Related pages
- [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] · [[ThinkAct|NeurIPS-2025-ThinkAct]] (dual-system siblings)
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] · [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]] (ICLR 2026 descendants)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.F

← Back to [[NeurIPS-2025]]
