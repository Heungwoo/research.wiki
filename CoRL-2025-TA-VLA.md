# TA-VLA — Torque-Aware VLA

> **Venue:** CoRL 2025 · **arXiv:** [2509.07962](https://arxiv.org/abs/2509.07962)
> **Category:** VLA Architecture
> **Trend tag:** Force as first-class policy signal

## Approach diagram

```mermaid
flowchart LR
  V[Vision] --> VLM[VLM]
  L[Language] --> VLM
  VLM --> DEC[Action decoder]
  T[Joint torque history] --> TOK[Summarize as<br/>SINGLE token]
  TOK --> DEC
  DEC --> A[Actions]
```

## Problem
Most VLAs are vision-and-language only. Contact-rich tasks (wiping, insertion, pushing doors) quietly fail because the model can't tell success from failure until it sees a visual cue — far too late. Joint **torque** is the natural early signal, but naive injection (e.g., per-timestep torque tokens) destabilizes training and regresses non-contact tasks.

## Method
Systematic study of *where* to inject torque into a pretrained VLA. Key finding: place torque in the **decoder** as a **single history-summary token** (not per-timestep, not in the encoder). Minimal, surgical addition.

## Results
Raises contact-rich task success from ≤25% to **85–90%** with no regression on non-contact tasks.

## Significance
Part of CoRL 2025's **force-as-first-class** trend alongside [[UniFP|CoRL-2025-UniFP]] (Best Paper), DexSkin, and Tactile Beyond Pixels. Delivers a clean, composable recipe that any existing VLA can adopt.

## Links
- arXiv: https://arxiv.org/abs/2509.07962

## Related pages
- [[UniFP|CoRL-2025-UniFP]]
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
