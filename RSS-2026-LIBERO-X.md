# LIBERO-X — Robustness Litmus for Vision-Language-Action Models

> **Venue:** RSS 2026 (Datasets & Benchmarks session) · **Authors:** Guodong Wang, Chenkai Zhang, Qingjie Liu, Jinjin Zhang, Jiancheng Cai, Junjie Liu, Xinmin Liu (Beihang lineage)
> **Category:** VLA benchmark
> **Trend tag:** RSS 2026 thread 6 — the evaluation crisis

*Compiled from the verified RSS 2026 abstract.*

## Problem
LIBERO-family benchmarks reward in-distribution pattern matching; existing protocols "provide limited or misleading assessments" because they don't capture real-world distribution shift — the same diagnosis as [[LIBERO-Plus|CVPR-2026-LIBERO-Plus]] and [[RobotManip §6.1|Review-Qwen-RobotManip]].

## Method
1. **Hierarchical evaluation protocol** with progressive difficulty levels targeting three capabilities: **spatial generalization, object recognition, and task-instruction understanding** — enabling fine-grained analysis of *where* performance degrades as complexity compounds.
2. **High-diversity teleoperated training dataset** in which each scene supports multiple fine-grained manipulation objectives, narrowing the train–eval distribution gap by construction rather than by perturbation alone.

## Results (as reported)
- Representative VLAs show **significant performance drops under cumulative perturbations**, exposing persistent weaknesses in scene comprehension and instruction grounding.

## Significance
The third generation of the LIBERO robustness lineage: LIBERO → [[LIBERO-Plus|CVPR-2026-LIBERO-Plus]] (seven perturbation axes) → LIBERO-X (hierarchical capability-targeted protocol + train-side diversity). Its instruction-understanding axis converges with [[RoboTwin-IF|Review-Qwen-RobotManip]]'s language-grounding diagnosis — the field is standardizing on *capability-decomposed* OOD evaluation. Useful companion to [[PolaRiS|RSS-2026-PolaRiS]]: LIBERO-X stresses a fixed sim benchmark correctly; PolaRiS makes new benchmarks from reality.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
