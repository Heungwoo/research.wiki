# ThinkAct — VLA Reasoning via Reinforced Visual Latent Planning

> **Venue:** NeurIPS 2025 · **Authors:** NVIDIA + National Taiwan University · **arXiv:** [2507.16815](https://arxiv.org/abs/2507.16815)
> **Category:** RL / CoT Reasoning / Dual-System

## Approach diagram

```mermaid
flowchart LR
  Obs[Observation + instruction] --> MLLM[MLLM reasoner]
  MLLM -- generates plan --> P[Reasoning plan]
  P -- RL reward --> R{Reward:<br/>goal completion +<br/>trajectory consistency}
  MLLM -- plan --> L[Visual latent plan]
  L --> AE[Action model]
  AE --> A[Action]
  R -- action-aligned RL --> MLLM
```

## Problem
Chain-of-thought VLAs emit text reasoning but:
1. Text tokens are slow to decode (autoregressive serial);
2. Reasoning quality is weakly supervised — there's no guarantee it helps actions.
A better signal would be **reinforcement that shapes reasoning toward plans that actually work** in the environment.

## Method
**Two-stage pipeline with RL-shaped visual plans:**
1. **MLLM plans** in language as embodied chain-of-thought.
2. Plan is **rewarded** by RL using goal-completion + trajectory-consistency signals (action-aligned visual rewards).
3. Reinforced plan is **compressed to a visual latent** that conditions a downstream action model (dual-system: System-2 plan, System-1 act).

Trains the MLLM to reason in ways that lead to successful actions, not just fluent text.

## Results
- Few-shot adaptation on novel tasks.
- Strong long-horizon planning capability.
- Self-correction when initial plans fail (the RL reward gradient teaches plan revision).

## Significance
Published NeurIPS version of the **RL-for-reasoning-in-VLA** pattern. Along with [[Chain-of-Action|NeurIPS-2025-Chain-of-Action]] and **Robot-R1**, ThinkAct seeds the ICLR 2026 R1-style VLA cluster:
- [[Embodied-R1|ICLR-2026-Embodied-R1]] — RL on pointing primitives
- [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]] — scaling infrastructure
- [[VLA-RFT|ICLR-2026-VLA-RFT]] — RL in world-model

## Links
- arXiv: https://arxiv.org/abs/2507.16815
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/119747
- Project: https://jasper0314-huang.github.io/thinkact-vla/

## Related pages
- [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] · [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] (dual-system siblings)
- [[Embodied-R1|ICLR-2026-Embodied-R1]] · [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]] (ICLR 2026 descendants)
- [[RL for VLA|RL]] (cross-venue RL topic landing)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.F + §5.G

← Back to [[NeurIPS-2025]]
