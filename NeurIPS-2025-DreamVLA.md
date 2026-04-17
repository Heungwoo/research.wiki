# DreamVLA — A VLA Dreamed with Comprehensive World Knowledge

> **Venue:** NeurIPS 2025 · **Authors:** SJTU / EIT / Tsinghua / Galbot / PKU / UIUC / USTC · **arXiv:** [2507.04447](https://arxiv.org/abs/2507.04447)
> **Category:** World Models / VLA Architecture

## Approach diagram

```mermaid
flowchart LR
  V[Obs + language] --> VLM[VLA backbone]
  VLM --> F[Forecast heads]
  F --> DR[Dynamic region mask]
  F --> D[Depth]
  F --> G[Geometry]
  F --> S[Semantics / Seg]
  DR & D & G & S --> IDM[Inverse-dynamics loop]
  IDM --> A[Actions]
```

## Problem
Predicting just the next action gives a weak supervision signal — the model doesn't explicitly learn "what's about to change in the scene." Prior world-model-augmented VLAs (DreamGen, WorldVLA) predict future RGB frames, but RGB is expensive and noisy. What the policy actually needs is **structured world knowledge**: what moves, how far, what's behind it.

## Method
**Forecast multi-modal world-knowledge cues** as auxiliary losses alongside action prediction:
- **Dynamic region mask** — where in the scene will motion happen?
- **Depth** — how far?
- **Geometric / segmentation cues** — what are the objects and their shapes?
- **Semantics** — what categories?

Each forecast is conditioned on current observation + language; the policy head consumes these as an **inverse-dynamics loop** — given current state and forecast future state, infer the action that produces it.

## Results
- **76.7% real-robot success** on manipulation tasks.
- **4.44 average task length** on CALVIN ABC-D (competitive with SOTA).
- Generalizes across held-out scenes better than RGB-only world-model baselines.

## Significance
Extends the [[DreamGen|CoRL-2025-DreamGen]] / video-world-model line into **structured forecasting**. The multi-modal forecast idea is adopted in **[[VideoVLA|NeurIPS-2025-VideoVLA]]** and — in a different form — in [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] and [[Ctrl-World|ICLR-2026-Ctrl-World]]. Listed as Category E (World-Model / VAM backbones) in [[Review-VLA-Architecture]].

## Links
- arXiv: https://arxiv.org/abs/2507.04447
- NeurIPS virtual page: https://neurips.cc/virtual/2025/poster/118226
- GitHub: https://github.com/Zhangwenyao1/DreamVLA

## Related pages
- [[DreamGen|CoRL-2025-DreamGen]] (CoRL 2025 ancestor)
- [[VideoVLA|NeurIPS-2025-VideoVLA]] (joint action + video sibling)
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] · [[Ctrl-World|ICLR-2026-Ctrl-World]] (ICLR 2026 descendants)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.E

← Back to [[NeurIPS-2025]]
