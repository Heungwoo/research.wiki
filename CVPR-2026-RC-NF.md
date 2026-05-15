# RC-NF — Robot-Conditioned Normalizing Flow for Real-Time Anomaly Detection in Robotic Manipulation

> **Venue:** CVPR 2026
> **Category:** Anomaly Detection / Robustness
> **Trend tag:** Trend 6
> **Affiliations:** Fudan ITEA + SMU

## Approach diagram

```mermaid
flowchart LR
  OBS["observation"] --> SAM2["SAM2 mask features"]
  SAM2 --> P1["point branch 1"]
  SAM2 --> P2["point branch 2"]
  P1 --> NF["robot-conditioned<br/>coupling normalizing flow"]
  P2 --> NF
  ROBOT["robot identity"] --> NF
  NF --> SCORE["anomaly score"]
  SCORE --> DEC["anomaly? &lt;100 ms"]
```

## Problem

Anomaly detection on top of VLA policies has been slow and policy-specific. A general, real-time detector that can run **on top of** any VLA (π0, OpenVLA, RDT-class) is missing.

## Method

A **task-aware, robot-conditioned coupling normalizing flow** with **dual-branch point features**:

- Use SAM2 to segment objects in the observation, then convert masks to point-set features (two branches, each capturing complementary structure).
- Train a coupling normalizing flow conditioned on the **robot identity** — so the same flow can serve multiple robots with the right conditioning vector.
- Score new observations by their negative log-density under the flow; low density → anomaly.

## Results

**Sub-100 ms** detection latency on commodity hardware, atop existing π0 / OpenVLA-class policies. Reports gains over prior anomaly-detection baselines.

## Significance

The first **general, real-time, plug-in** anomaly detector for VLAs. Critical infrastructure for safe deployment, especially as long-horizon VLAs proliferate. Sister role to [[SafeVLA|NeurIPS-2025-SafeVLA]] and [[Latent Policy Barrier|NeurIPS-2025-Latent-Policy-Barrier]] — both *prevent* unsafe actions; RC-NF *detects* unsafe states.

## Links

- arXiv: [2603.11106](https://arxiv.org/abs/2603.11106)
- Project: `heikaishuizz.github.io/RC-NF`

## Related pages

- [[SafeVLA|NeurIPS-2025-SafeVLA]] · [[Latent Policy Barrier|NeurIPS-2025-Latent-Policy-Barrier]] · [[CycleVLA|CVPR-2026-CycleVLA]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
