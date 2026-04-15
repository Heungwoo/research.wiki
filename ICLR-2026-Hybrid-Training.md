# Hybrid Training for Vision-Language-Action Models

> **Venue:** ICLR 2026
> **Category:** Training Approach
> **Trend tag:** Trend 2

## Approach diagram

```mermaid
flowchart LR
  subgraph Train[Training time]
    Cur[Curriculum:<br/>early — emphasize ECoT<br/>late — taper off]
    Cur --> CoT[With reasoning tokens]
    Cur --> NoCoT[Without reasoning tokens]
    CoT --> M[Single model, both modes]
    NoCoT --> M
  end
  subgraph Deploy[Deployment]
    M --> SkipOrCompress[Skip or compress reasoning<br/>at inference]
    SkipOrCompress --> Fast[Fast policy<br/>retains generalization gain]
  end
```

## Problem
Embodied chain-of-thought (ECoT) improves generalization but **destroys inference latency** — emitting hundreds of reasoning tokens before every action is incompatible with real-time control. Prior work either paid the cost or dropped ECoT at deployment (losing the training benefit).

## Method
Decompose ECoT into subtasks. Co-train the model **with** and **without** reasoning tokens using a curriculum that emphasizes reasoning early and tapers off. At inference, the model can produce actions directly while having **internalized** the reasoning structure.

## Results
Maintains the generalization gain of ECoT-trained models while matching the inference latency of non-reasoning baselines.

## Significance
Resolves the **latency vs generalization** trade-off for ECoT that had been unresolved through 2025. Combined with [[dVLA|ICLR-2026-dVLA]] (which makes ECoT cheap via parallel discrete diffusion), this paper closes the practical objections to reasoning-augmented VLAs.

## Links
- ICLR 2026 listing

## Related pages
- [[dVLA|ICLR-2026-dVLA]] (parallel-decoding alternative)
- [[Embodied-R1|ICLR-2026-Embodied-R1]] (RL-trained reasoning)
- [[Actions as Language|ICLR-2026-Actions-as-Language]] (subtask relabeling)

← Back to [[ICLR-2026]]
