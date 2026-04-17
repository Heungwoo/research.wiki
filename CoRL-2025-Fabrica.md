# Fabrica — Dual-Arm Assembly of General Multi-Part Objects

> **Venue:** CoRL 2025 **(Best Paper)** · **Authors:** Tian et al., MIT CSAIL + collaborators (incl. Autodesk)
> **Category:** Dexterous / Bimanual Manipulation
> **Trend tag:** Integrated planning + learning for contact-rich dual-arm

## Approach diagram

```mermaid
flowchart TB
  CAD[Multi-part<br/>object CAD] --> P[Task & motion planner<br/>assembly sequence]
  P --> SK[Learned manipulation skills<br/>insertion / alignment /<br/>hand-off]
  SK --> EXEC[Two-arm execution<br/>coordinated]
```

## Problem
Robotic assembly research is usually a single benchmark object. Real assembly involves many parts, contact-rich insertions, and coordination between two arms — a problem where pure learning lacks structure and pure planning lacks dexterity.

## Method
**Fabrica** integrates:
- **Task-and-motion planning** over the assembly graph (which parts, in what order, with which grasp).
- **Learned manipulation skills** for the contact-rich primitives (insertion, alignment, hand-off).
- **Dual-arm coordination** that the planner schedules between the two learned controllers.

The core contribution is that the pipeline generalizes **across object families**, not just one benchmark.

## Results
CoRL 2025 Best Paper award. Demonstrates end-to-end assembly of diverse multi-part objects that neither planning nor learning alone could handle.

## Significance
A marker that the "planning + learning" integration — which had fallen out of fashion vs. end-to-end policies — still wins on truly contact-rich, combinatorial tasks. Complements the end-to-end VLA thread by showing where structure still pays.

## Links
- CoRL 2025 awards page: https://2025.corl.org/program/awards

## Related pages
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
