# RoboArena ∞ — Unlimited Robot Benchmarking via Real-to-Sim Translation

> **Venue:** ICLR 2026
> **Category:** Benchmark
> **Trend tag:** Trend 8 (evaluation)

## Approach diagram

```mermaid
flowchart LR
  Real[Real environment<br/>image / scan] --> Auto[Auto real-to-sim translation<br/>physics engine]
  Auto --> Sim[Simulated counterpart]
  Pol[Test policy] --> Sim
  Sim --> Roll[Rollout]
  Roll --> VLM[VLM judge<br/>tracks task progression]
  VLM --> Score[Benchmark score]
  Score -. unbounded — generate more on demand .-> Auto
```

## Problem
LIBERO, CALVIN, SIMPLER are **saturating** — methods like [[PLD|ICLR-2026-PLD]] push success into the high 90s — and were never designed for cross-embodiment, long-horizon, or reasoning-style evaluation. The field needs benchmarks that can be generated on demand from real environments.

## Method
**Real-to-sim translation pipeline:** given an image or scan of a real environment, automatically construct a simulated counterpart using physics engines. A **VLM** then inspects simulated rollouts to track task progression and reward. Pipeline is automated → benchmarks are **unbounded**.

## Results
Successfully generates simulated counterparts of diverse real kitchens, offices, and labs. Produces ranking scores for tested policies that are **consistent with human evaluation**.

## Significance
Breaks the "fixed benchmark suite" paradigm. Generative benchmarks become necessary once RL fine-tuning saturates fixed ones (Trend 3). RoboArena ∞ is the first credible such system. **Validity** against real-robot rankings remains the main open question.

## Links
- ICLR 2026 listing

## Related pages
- [[WorldGym|ICLR-2026-WorldGym]] (world-model-based alternative)
- [[PLD|ICLR-2026-PLD]] (one of the LIBERO saturators)

← Back to [[ICLR-2026]]
