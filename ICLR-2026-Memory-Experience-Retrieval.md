# MemER — scaling robot memory via experience retrieval

> **Venue:** ICLR 2026 · **Authors:** Ajay Sridhar, Jennifer Pan, Satvik Sharma, Chelsea Finn · [arXiv:2510.20328](https://arxiv.org/abs/2510.20328) · **Category:** Data / memory / representation for manipulation · **Trend tag:** Memory / long horizon

Official title: *Scaling up Memory for Robotic Control via Experience Retrieval* (a.k.a. MemER).

## Approach diagram

```mermaid
flowchart LR
  Hist[Long observation history] --> HL[High-level policy<br/>Qwen2.5-VL-7B-Instruct]
  HL --> KF[Select + track<br/>relevant keyframes]
  KF --> Instr[Text instruction<br/>keyframes + recent frames]
  Instr --> LL[Low-level policy<br/>π₀.₅ VLA]
  LL --> Act[Action]
```

## Problem
Most robot policies lack memory. Naively conditioning on long observation histories is computationally expensive and brittle under covariate shift, while indiscriminately subsampling history yields irrelevant or redundant context. The challenge is reasoning over minutes-long dependencies without drowning the policy in stale frames.

## Method
MemER is a **hierarchical policy** that learns to retrieve experience:
- The **high-level policy** is trained to **select and track previous task-relevant keyframes** from its own experience.
- It then conditions on those selected keyframes **plus the most recent frames** to generate **text instructions** for a low-level policy.
- The design drops in on top of existing VLA models, enabling efficient long-horizon reasoning.

In experiments the authors fine-tune **Qwen2.5-VL-7B-Instruct** as the high-level policy and **π₀.₅** as the low-level policy, using demonstrations supplemented with minimal language annotations.

## Results
MemER **outperforms prior methods on three real-world long-horizon manipulation tasks that require minutes of memory**. (Per-task success numbers are reported on the project page / paper and omitted here pending confirmation.)

## Significance
Instead of widening the context window, MemER learns *which* past frames matter and retrieves only those — a learned-retrieval view of robot memory that is cheaper and more robust than dense history conditioning, and that layers cleanly onto off-the-shelf VLAs. Contrasts with bank-style latent memory in [[MemoryVLA|ICLR-2026-MemoryVLA]] and history-aware attention in [[HAMLET|ICLR-2026-HAMLET]].

## Links
- [arXiv:2510.20328](https://arxiv.org/abs/2510.20328)
- [Project page](https://jen-pan.github.io/memer/)
- [OpenReview (ICLR 2026)](https://openreview.net/forum?id=1dH4ARGdwD)

## Related pages
- [[ICLR 2026 Survey|ICLR-2026-VLA-Manipulation-Survey]]
- [[VLA Memory review|Review-VLA-Memory]]

← Back to [[ICLR-2026]]
