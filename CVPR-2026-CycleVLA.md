# CycleVLA — Proactive Self-Correcting VLA via Subtask Backtracking and Minimum Bayes Risk Decoding

> **Venue:** CVPR 2026
> **Category:** VLA Inference / self-correction
> **Trend tag:** Trend 4
> **Affiliations:** Oxford + Cambridge

## Approach diagram

```mermaid
flowchart LR
  OBS["obs + instruction"] --> POL["VLA policy"]
  POL --> PROG["progress estimator"]
  PROG --> BOUNDARY["subtask boundary detected?"]
  BOUNDARY -- yes --> FAIL_PRED["VLM failure predictor"]
  FAIL_PRED -- failure likely --> BACK["backtrack to prior subtask"]
  FAIL_PRED -- ok --> NEXT["continue"]
  POL --> CANDS["sample N action candidates"]
  CANDS --> MBR["Minimum Bayes Risk decoding"]
  MBR --> ACT["select robust action"]
```

## Problem

VLAs fail mostly at subtask boundaries — transitions between "approach", "grasp", "lift", etc. — because that is where the policy must commit to a discrete decision. Once committed, a wrong decision compounds. Standard inference does not detect this and does not recover.

## Method

Two complementary mechanisms:

- **Progress-aware subtask backtracking** — a progress estimator detects subtask boundaries; at each boundary, a VLM failure predictor scores how likely the just-completed subtask succeeded. If failure is likely, the policy **backtracks** to the prior subtask and retries.
- **Minimum Bayes Risk (MBR) decoding** — at each step, the policy samples N candidate actions and selects the one that minimizes expected risk over the sample distribution. Test-time scaling — more samples → better selection.

## Results

Improvements on long-horizon manipulation suites where failure recovery is the main bottleneck. The backtracking + MBR combination is shown to be complementary; either alone is weaker.

## Significance

CycleVLA is the most explicit **inference-time failure recovery** mechanism for VLAs published to date. Most prior work treats VLA inference as a single forward pass; CycleVLA explicitly models the *episode* as a recoverable Markov process with backtracking. Closest sibling: [[Latent Policy Barrier|NeurIPS-2025-Latent-Policy-Barrier]] (which prevents bad actions before they happen rather than recovering from them).

## Links

- arXiv: [2601.02295](https://arxiv.org/abs/2601.02295)

## Related pages

- [[Latent Policy Barrier|NeurIPS-2025-Latent-Policy-Barrier]] · [[SafeVLA|NeurIPS-2025-SafeVLA]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
