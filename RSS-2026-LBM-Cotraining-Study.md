# A Systematic Study of Data Modalities and Strategies for Co-training Large Behavior Models

> **Venue:** RSS 2026 (Manipulation session) · **Authors:** Fanqi Lin, Kushal Arora, Jean Mercat, Haruki Nishimura, Paarth Shah, … Jose Barreiros — **Toyota Research Institute**
> **Category:** Empirical co-training study (LBM series)
> **Trend tag:** RSS 2026 cross-cutting anchor — data recipes

*Compiled from the verified RSS 2026 abstract.*

## Problem
LBM generalization is capped by robot-data coverage; co-training with heterogeneous data is the standard workaround — but **which modalities and which training strategies actually help** has never been measured systematically at scale.

## Method
- **Five co-training modalities** tested: (1) standard vision-language data, (2) dense language annotations on robot trajectories, (3) cross-embodiment robot data, (4) human videos, (5) discrete robot action tokens — across **single- and multi-phase training strategies**.
- Scale: **4,000 h** of robot + human manipulation data, **50M** VL samples, **89 trained VLA policies**, evaluated over **58,000 simulation rollouts and 2,835 real-world rollouts**.

## Results (as reported)
- **VL data and cross-embodiment robot data substantially improve** generalization to distribution shifts, unseen tasks, and language following.
- **Discrete action-token variants yield no statistically significant benefit** — replicating the LBM-1 finding at much larger scale.
- Effective modalities **combine cumulatively**, and the combined recipe enables rapid fine-tuning to unseen long-horizon dexterous tasks.

## Significance
The definitive sequel to [[the ICLR LBM co-training study|Review-LBM-Cotraining]] — TRI turning its co-training findings into the field's reference experiment (89 policies is an order of magnitude beyond typical ablation budgets). Three results now stand as near-consensus: **(a)** VL co-training is generalization infrastructure (echoed by [[Qwen-RobotManip|Review-Qwen-RobotManip]]'s +8.2 pp OOD result and the Qwen program's λ-weighted streams), **(b)** cross-embodiment data transfers (the [[Cross-Embodiment|Review-Cross-Embodiment]] agenda), and **(c)** **discrete action tokens don't help** — now triply replicated (LBM-1, this study, and the Qwen program's wholesale omission). Also corroborates human video as a useful modality, bridging to [[H2R emergence|RSS-2026-Human2Robot-Emergence]].

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
