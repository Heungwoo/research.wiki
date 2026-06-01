# Action-aware Dynamic Pruning (ADP) — Trajectory-Gated Token Pruning for VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Efficiency
> **Trend tag:** Efficiency

## Approach diagram

```mermaid
flowchart LR
  Img[Visual tokens] --> TXT[Text-driven token selection]
  Hist[Recent action history] --> GATE[Action-aware<br/>trajectory gate]
  TXT --> GATE
  GATE --> KEEP[Adaptive keep ratio<br/>coarse: prune more · fine: prune less]
  KEEP --> POL[VLA policy]
```

## Problem
Static token pruning ignores that **visual redundancy varies across manipulation phases**: it is high during coarse approach motions and low during fine-grained contact phases. A fixed keep-ratio either over-prunes during precision steps or under-prunes during transit, capping the achievable speed/accuracy frontier.

## Method
ADP combines two signals:
- **Text-driven token selection** filters visual tokens by relevance to the language instruction.
- **Action-aware trajectory gating** uses recent motion history to dynamically tune the keep ratio — pruning aggressively during coarse motion, retaining detail during precise operations. The gating signal is a **windowed trajectory distance computed from end-effector pose changes**.

The result is a phase-adaptive pruning schedule that is **training-free / plug-and-play**, layered onto an existing VLA without retraining the backbone.

## Results
- **1.35× speedup** on OpenVLA-OFT (at a 30% visual-token keep ratio, FLOPs ↓ to 5.85).
- LIBERO per-suite success at 30% keep ratio on OpenVLA-OFT: **Spatial 97.6 / Object 98.4 / Goal 97.4 / Long 84.2** (≈94.4% average), competitive with the unpruned baseline.
- **+25.8% success-rate improvement with OpenVLA** vs. its baseline, in addition to the latency/FLOPs savings.
- Reduces FLOPs and action-inference latency while maintaining competitive success rate vs. baselines on LIBERO suites and real-world tasks.

## Significance
Reframes token pruning as a **task-phase-conditioned** problem rather than a static compression problem, exploiting an empirical structure (coarse vs. fine phases have different visual demands). Plug-in compatible with existing policies, complementing weight-side acceleration like [[AutoQVLA|ICLR-2026-AutoQVLA]] and joint scheduling work like [[SP-VLA|ICLR-2026-SP-VLA]].

## Links
- OpenReview: https://openreview.net/forum?id=ea6j8k8Rnw
- arXiv: https://arxiv.org/abs/2509.22093
- Code: https://github.com/chen7086/VLA-ADP

## Related pages
- [[SP-VLA|ICLR-2026-SP-VLA]] — joint scheduling + pruning
- [[AutoQVLA|ICLR-2026-AutoQVLA]] — quantization
- [[FASTER|ICLR-2026-FASTER]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
