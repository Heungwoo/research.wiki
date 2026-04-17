# VLM4VLA — Revisiting Vision-Language Models in VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Analysis
> **Trend tag:** Surprising finding (Trend 7)

## Approach diagram

```mermaid
flowchart TB
  subgraph Setup[Controlled comparison]
    VLM_A[VLM A<br/>strong VQA score] --> H[Same VLA harness<br/>same hyperparams]
    VLM_B[VLM B<br/>weak VQA score] --> H
    VLM_C[VLM C] --> H
  end
  H --> M[Measure downstream<br/>manipulation success]
  M --> R[Correlation: VQA score ↔ manipulation success]
  R --> F[Result: ≈ ZERO]
```

## Problem
The dominant heuristic in VLA research has been "**use the strongest available VLM backbone**." But there was no published systematic comparison of how VLM choice affects downstream manipulation under matched training conditions. The field has been assuming without evidence.

## Method
Controlled comparison: multiple VLM backbones swapped into the **same VLA training pipeline**, all other hyperparameters held constant. Each backbone's VQA / multimodal reasoning score measured separately, then **correlated** with downstream manipulation success rate.

## Results
**Correlation is near zero.** The strongest VLM by VQA standards is **not** the strongest VLA. Some smaller VLMs outperform much larger ones on robot tasks. The paper analyzes why: VQA-strong VLMs may have learned representations sub-optimal for action grounding (weak 3D priors, over-aligned to text, limited temporal modeling).

## Significance
The most practically consequential "**surprising finding**" in 2026 VLA research. Invalidates the default VLM-selection heuristic and motivates:
- **Action-aware backbone selection**
- **Action-aware VLM pretraining objectives**
- **New proxy benchmarks** that actually predict downstream control performance

## 📖 In-depth review
For a long-form review with all 9 VLMs benchmarked, full ablation tables, and limitations: **[[In-Depth Review of VLM4VLA|Review-VLM4VLA]]**.

## Links
- arXiv: https://arxiv.org/abs/2601.03309
- OpenReview: https://openreview.net/forum?id=tc2UsBeODW
- ICLR 2026 poster: https://iclr.cc/virtual/2026/poster/10006964

## Related pages
- [[π0.6|ICLR-2026-pi06]] (uses Gemma3-4B — informative reference point)
- [[UniVLA|ICLR-2026-UniVLA]] (action-as-first-class-modality alternative)

← Back to [[ICLR-2026]]
