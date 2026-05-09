# NavFoM — Embodied Navigation Foundation Model

> **Venue:** ICLR 2026 · **OpenReview:** kkBOIsrCXh
> **Category:** Navigation foundation model — cross-embodiment
> **Trend tag:** Foundation models for navigation / multi-embodiment

## Approach diagram

```mermaid
flowchart LR
  Cams[Variable camera rigs<br/>quadruped / drone / wheeled / car] --> Tok[Identifier tokens<br/>view + temporal context]
  Tok --> VLM[Unified VLM backbone<br/>8M navigation samples]
  VLM --> Sample[Dynamic token-budget<br/>sampling]
  Sample --> Act[Navigation action<br/>VLN / search / track / driving]
```

## Problem
Navigation models are typically **embodiment-specific** and **task-specific**: separate stacks for vision-and-language navigation, object search, target tracking, and autonomous driving, each tied to a particular robot's camera rig and horizon. There is no shared foundation that transfers across these settings.

## Method
**NavFoM** is a single VLM-based architecture trained on **8M navigation samples** spanning quadrupeds, drones, wheeled robots, and vehicles. Two key design choices: (1) **identifier tokens** that embed camera-view identity and temporal position so the same backbone handles any rig and history length; (2) a **dynamic sampling strategy** that budgets token length for real-world deployment latency.

## Results
State-of-the-art or highly competitive on **seven public navigation benchmarks** plus real-world experiments, **without task-specific fine-tuning** (specific per-benchmark numbers not stated in abstract).

## Significance
Pushes navigation toward the same **single-model, many-embodiments** regime that VLAs are pursuing for manipulation. The identifier-token + token-budget recipe is a concrete answer to the "how does one model consume arbitrary camera rigs in real time" question that any cross-embodiment navigation system must solve.

## Links
- OpenReview: https://openreview.net/forum?id=kkBOIsrCXh

## Related pages
- [[REI-Bench|ICLR-2026-REI-Bench]] (instruction understanding for embodied agents)
- [[UniVLA|ICLR-2026-UniVLA]] (cross-embodiment manipulation analogue)
- [[X-VLA|ICLR-2026-X-VLA]]

← Back to [[ICLR-2026]]
