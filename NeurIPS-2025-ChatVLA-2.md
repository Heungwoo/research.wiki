# ChatVLA-2 — VLA with Open-World Embodied Reasoning

> **Venue:** NeurIPS 2025 · **Authors:** Midea Group + East China Normal University · **arXiv:** [2505.21906](https://arxiv.org/abs/2505.21906)
> **Category:** VLA Architecture / CoT Reasoning

## Approach diagram

```mermaid
flowchart LR
  V[Vision] --> VLM[VLM backbone]
  L[Language] --> VLM
  VLM --> MoE[Dynamic MoE:<br/>reasoning experts ⊕ action experts]
  MoE -- reasoning path --> R[VLM-preserved reasoning output]
  MoE -- action path --> AE[Action decoder]
  AE --> A[Actions]
  note[3-stage pipeline:<br/>1. preserve VLM knowledge<br/>2. add action capability<br/>3. unify via MoE routing]
```

## Problem
Fine-tuning a VLM into a VLA nearly always **destroys open-world reasoning** — the model gets good at its training tasks but loses the broad commonsense / math / language-following that its VLM pretraining provided. [[VLM4VLA|ICLR-2026-VLM4VLA]] documents the phenomenon; ChatVLA-2 attacks the root cause.

## Method
**Dynamic mixture-of-experts** that disentangles **reasoning vs. action** feature conflicts inside a single VLA:
- Some MoE experts specialize on VLM-pretraining-style reasoning;
- Others specialize on low-level manipulation action generation;
- A routing mechanism decides per-token which expert path to use.

Three-stage training pipeline:
1. Pretraining-preservation stage — routes most tokens through the reasoning experts.
2. Action-capability stage — introduces the action experts and trains them on manipulation data.
3. Unification stage — trains the router to mix both on downstream tasks.

## Results
- Beats **OpenVLA / DexVLA / π0** on in-domain manipulation benchmarks.
- On an **open-world math-matching game**, scores **82.7%** vs. single-digit scores for baseline VLAs — evidence that VLM reasoning is genuinely preserved.

## Significance
One of the strongest published demonstrations that **MoE is the right mechanism for reasoning-vs-action feature conflict**. Seeds the ICLR 2026 MoE cluster ([[HiMoE-VLA|ICLR-2026-HiMoE-VLA]], AdaMoE) and the dual-system cluster alongside [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] and [[ThinkAct|NeurIPS-2025-ThinkAct]].

## Links
- arXiv: https://arxiv.org/abs/2505.21906
- NeurIPS virtual page: https://neurips.cc/virtual/2025/poster/120199
- Project: https://chatvla-2.github.io/

## Related pages
- [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] · [[ThinkAct|NeurIPS-2025-ThinkAct]] (dual-system siblings)
- [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]] (ICLR 2026 MoE descendant)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.F Hierarchical / dual-system / MoE

← Back to [[NeurIPS-2025]]
