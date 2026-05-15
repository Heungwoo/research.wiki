# PanoAffordanceNet — Holistic Affordance Grounding in 360° Indoor Environments

> **Venue:** CVPR 2026 *(likely — pending CVF virtual-page confirmation)*
> **Category:** Affordance / Grounding
> **Trend tag:** Trend 1
> **Affiliations:** HNU

## Approach diagram

```mermaid
flowchart LR
  PANO["360° panoramic image"] --> DSM["Distortion-Aware<br/>Spectral Modulator"]
  DSM --> FEAT["distortion-corrected features"]
  FEAT --> OSDH["Omni-Spherical<br/>Densification Head"]
  OSDH --> AFFORD["affordance map<br/>full 360° coverage"]
```

## Problem

Indoor manipulation often happens in scenes where the relevant affordances are **spread across 360°** — a kitchen task may need to grasp something behind, then place it in front. Conventional affordance models work on perspective images and miss the spherical structure.

## Method

- **360-AGD dataset** — 360° affordance ground-truth annotations across indoor scenes.
- **Distortion-Aware Spectral Modulator** — corrects for the panoramic projection's distortion in feature space.
- **Omni-Spherical Densification Head** — produces dense affordance predictions over the full sphere.

## Results

Reports gains over perspective-image baselines on the 360-AGD test set. Details on the project page.

## Significance

The panoramic-affordance angle has been underserved — most affordance work is per-view, which fails for whole-scene manipulation planning. PanoAffordanceNet is the cleanest 360° affordance baseline at the time of writing.

## Links

- arXiv: [2603.09760](https://arxiv.org/abs/2603.09760)

## Related pages

- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]] §6
- [[RealVLG-R1|CVPR-2026-RealVLG-R1]] · [[SaPaVe|CVPR-2026-SaPaVe]]

← Back to [[CVPR-2026]]
