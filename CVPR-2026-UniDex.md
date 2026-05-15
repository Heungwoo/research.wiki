# UniDex — Universal Dexterous Hand Control from Egocentric Human Videos

> **Venue:** CVPR 2026
> **Category:** Egocentric + Dexterous VLA
> **Trend tag:** Trend 5 (egocentric → manipulation)

## Approach diagram

```mermaid
flowchart LR
  EGO["50k+ egocentric<br/>human-hand videos"] --> RETARGET["retarget to 8 dex hands"]
  RETARGET --> FAAS["Function-Actuator-Aligned Space"]
  FAAS --> VLA["3D VLA backbone"]
  ROBOT["unseen dex hand"] --> VLA
  VLA --> ACT["action chunk"]
```

## Problem

Dexterous manipulation needs data per-hand because of the actuator-count mismatch (humans: ~20 DoF; robot hands: 4–24 DoF, different topology). Existing dex datasets are tiny relative to web video. Egocentric human-hand video is abundant but cannot be directly used without bridging the actuator gap.

## Method

- Collect / curate **50 000+ retargeted trajectories across 8 dexterous hands**.
- Define the **Function-Actuator-Aligned Space (FAAS)** — a shared representation where similar functional intents map to similar tokens regardless of the underlying actuator topology.
- Train a **3D VLA** on the unified FAAS, with multi-hand training.

## Results

**81 % task progress** with strong **zero-shot transfer to unseen dexterous hands** — the first dex-VLA result of this kind at this scale.

## Significance

UniDex is the dex-hand counterpart to [[X-VLA|ICLR-2026-X-VLA]]'s soft-prompt cross-embodiment thesis: the right factorization (FAAS for dex hands; soft prompts for arms) lets *one* policy generalize across mechanically different end-effectors. Likely to become a baseline for all subsequent dex-VLA work. Companion paper: [[EgoScale|CVPR-2026-EgoScale]] (data scaling for ego video).

## Links

- arXiv: [2603.22264](https://arxiv.org/abs/2603.22264)
- Code: `unidex-ai/UniDex`

## Related pages

- [[Dexterous Manipulation review|Review-Dexterous-Manipulation]] · [[Cross-Embodiment review|Review-Cross-Embodiment]]
- [[DexUMI|CoRL-2025-DexUMI]] · [[EgoDex|ICLR-2026-EgoDex]] · [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
