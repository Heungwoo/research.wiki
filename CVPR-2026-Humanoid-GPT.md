# Humanoid-GPT — Humanoid Generative Pre-Training for Zero-Shot Motion Tracker

> **Venue:** CVPR 2026 (Poster #39399)
> **Category:** Humanoid Motion / Pretraining
> **Trend tag:** Trend 2
> **Affiliations:** Tsinghua + PKU EPIC + Galbot

## Approach diagram

```mermaid
flowchart LR
  MOCAP["2B-frame mocap corpus"] --> GPT["causal-attention GPT<br/>humanoid motion tokens"]
  GPT --> PRE["pretrained motion prior"]
  PRE --> TRACK["zero-shot motion tracker"]
  TARGET["target trajectory"] --> TRACK
  TRACK --> ACT["humanoid action sequence"]
```

## Problem

Humanoid motion-tracking policies have always been **task-specialist**: train per task, retrain for each new motion. The agility-vs-generalization trade-off is fundamental in conventional designs.

## Method

A causal-attention **GPT-style decoder** trained on a **2 B-frame mocap corpus** — enormous by humanoid standards. The model learns a motion prior; at deployment, conditioning on a target trajectory yields a zero-shot motion tracker.

## Results

Demonstrates **zero-shot motion tracking** across the diversity of the mocap corpus, narrowing the agility-vs-generalization gap that defined prior humanoid work. (Full numbers on project page.)

## Significance

Humanoid-GPT is the cleanest "scale your way out" result for humanoid motion. Sister bet to language-modeling: when the dataset is large enough, a generic causal model with the right architecture beats per-task specialists. Closest predecessor: the **WBVLA** style of [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] but specialized for motion tracking rather than manipulation.

## Links

- CVPR Poster: #39399
- (arXiv ID not yet on project page at write-time)

## Related pages

- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]
- [[Cross-Embodiment review|Review-Cross-Embodiment]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
