# RoboMonkey — Test-Time Scaling for VLAs

> **Venue:** CoRL 2025 · **Authors:** Kwok, Agia, Sinha, Foutter, Li, Stoica, Mirhoseini, Pavone — Stanford / Berkeley · **arXiv:** [2506.17811](https://arxiv.org/abs/2506.17811)
> **Category:** Inference Recipe
> **Trend tag:** Test-time scaling

## Approach diagram

```mermaid
flowchart LR
  O[Observation] --> VLA[VLA base policy]
  VLA -- N samples --> A1[Candidate 1]
  VLA --> A2[Candidate 2]
  VLA --> AN[Candidate N]
  A1 & A2 & AN --> V[Verifier model<br/>learned]
  V -- best --> EXEC[Execute]
```

## Problem
VLAs spend all their compute in one forward pass, deterministically. LLMs at the same scale routinely use **best-of-N sampling with a reward model** to gain quality at inference time — this idea hadn't transferred to VLAs.

## Method
**RoboMonkey** samples many action proposals from a base VLA, then scores each with a **learned verifier** and executes the highest-scoring one. The verifier is trained on preference data so it can rank candidates without needing ground-truth rewards.

## Results
Consistent quality gains over the base VLA at controllable inference cost. Demonstrates that **test-time scaling translates to manipulation** — not just language.

## Significance
Brings LLM inference-scaling lore (best-of-N, verifier-guided decoding) to robotics. Together with **Streaming Flow Policy** and **DemoSpeedup**, RoboMonkey establishes CoRL 2025's trend of **cheap inference-time levers** that work without retraining the base model.

## Links
- arXiv: https://arxiv.org/abs/2506.17811

## Related pages
- [[Streaming Flow Policy|CoRL-2025-Streaming-Flow-Policy]]
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
