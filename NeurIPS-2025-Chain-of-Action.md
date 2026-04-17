# Chain-of-Action (CoA) — Trajectory Autoregressive Modeling

> **Venue:** NeurIPS 2025 · **Author:** ByteDance Seed · **arXiv:** [2506.09990](https://arxiv.org/abs/2506.09990)
> **Category:** VLA Architecture / CoT

## Approach diagram

```mermaid
flowchart RL
  Goal[Goal keyframe] --> KT[Token at t+H]
  KT --> KTm1[Token at t+H-1]
  KTm1 --> Dots[...]
  Dots --> Kt1[Token at t+1]
  Kt1 --> Kt[Token at t]
  Kt --> Exec[Execute]
  note[Generation is BACKWARD:<br/>goal → current, not current → goal]
```

## Problem
Standard AR VLAs generate actions **forward in time** (t → t+H). But manipulation tasks are often defined by their **end state** (goal keyframe). Forward AR has the model reason "what do I do first?" — a harder question than "what's the last step before the goal?"

## Method
**Generate the trajectory backward** — from a predicted goal keyframe to the current state — in a single autoregressive model. This is **action-level CoT**: each step is "what action would produce the next keyframe on the path from goal to current?"

At inference, the model:
1. Predicts the goal keyframe.
2. Autoregressively generates trajectory tokens *backward* from the goal.
3. Executes the earliest (current-time) action first.

## Results
- **SOTA on 60 RLBench tasks + 8 real tasks.**
- Backward AR beats forward AR + single-step flow baselines on long-horizon tasks.

## Significance
A conceptually simple change (flip the AR direction) with large empirical impact. Feeds into the ICLR 2026 action-CoT cluster alongside [[ThinkAct|NeurIPS-2025-ThinkAct]] and Robot-R1, informing [[Embodied-R1|ICLR-2026-Embodied-R1]]'s pointing primitives and [[Actions as Language|ICLR-2026-Actions-as-Language]]'s framing.

## Links
- arXiv: https://arxiv.org/abs/2506.09990
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/116620
- GitHub: https://github.com/ByteDance-Seed/Chain-of-Action

## Related pages
- [[ECoT-Lite|CoRL-2025-ECoT-Lite]] (CoRL 2025 ancestor)
- [[ThinkAct|NeurIPS-2025-ThinkAct]] (RL-for-reasoning sibling)
- [[Embodied-R1|ICLR-2026-Embodied-R1]] (ICLR 2026 descendant)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.G

← Back to [[NeurIPS-2025]]
