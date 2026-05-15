# DM0 — An Embodied-Native VLA towards Physical AI

> **Venue:** CVPR 2026
> **Category:** VLA Architecture (Embodied-native pretraining)
> **Trend tag:** Trend 1

## Approach diagram

```mermaid
flowchart TB
  subgraph Pre["Pretraining mix"]
    WEB["web text"]
    DRIVE["driving data"]
    EMBO["embodied robot data"]
  end
  Pre --> BB["DM0 backbone"]
  BB --> ESS["Embodied Spatial Scaffolding<br/>CoT constraints on the action space"]
  ESS --> ACT["action prediction"]
```

## Problem

Most VLAs are **language-pretrained then fine-tuned on robot data**. This means the backbone learned its world prior from text and image data that has *no embodied structure* — no notion of contact, force, kinematics, or spatial scaffolding. The resulting models are good at language, weak at embodied reasoning.

## Method

DM0 trains a backbone with a **mixed pretraining diet** that includes (a) web text + image, (b) **driving data** (autonomous-driving trajectories with rich spatial structure), and (c) **embodied robot data** from the start — not as a fine-tune. The training objective is augmented with **Embodied Spatial Scaffolding**, a CoT-style constraint that forces intermediate reasoning to respect 3D spatial structure before emitting actions.

## Results

Reports improved performance over web-pretrained-then-fine-tuned VLA baselines, especially on spatial-reasoning-heavy manipulation tasks. (Full numbers on the project page.)

## Significance

DM0 is the most explicit "**embodiment-from-day-one**" pretraining recipe published to date. Sits philosophically opposite to the standard "freeze a web VLM, bolt on an action head" pattern ([[GR00T series|Review-GR00T-Series]], [[π0.7|Review-pi07]]). If the trend holds, expect a 2026–2027 split between *web-pretrained → robot-fine-tuned* (current dominant paradigm) and *jointly embodiment-pretrained* (DM0's bet).

## Links

- arXiv: [2602.14974](https://arxiv.org/abs/2602.14974)

## Related pages

- [[VLA Architecture review|Review-VLA-Architecture]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
