# WholeBodyVLA — Towards Unified Latent VLA for Whole-Body Loco-Manipulation Control

> **Venue:** ICLR 2026 · **arXiv:** [2512.11047](https://arxiv.org/abs/2512.11047) · **GitHub:** [OpenDriveLab/WholebodyVLA](https://github.com/OpenDriveLab/WholebodyVLA) · **Project:** [opendrivelab.com/wholebodyvla](https://opendrivelab.com/wholebodyvla)
> **Authors:** Haoran Jiang, Jin Chen, Qingwen Bu, Li Chen, Modi Shi, Yanjie Zhang, Delong Li, Chuanzhe Suo, Chuang Wang, Zhihui Peng, Hongyang Li (Fudan University; OpenDriveLab & MMLab, HKU; AgiBot; SII)
> **Category:** VLA Architecture — Humanoid
> **Trend tag:** Trend 6
> 📖 **In-depth review with figures:** [[Review-WholeBodyVLA]]

## Approach diagram

```mermaid
flowchart LR
  Vid[Action-free<br/>egocentric video] --> LAM[Latent Action Model<br/>unified latent actions]
  V[Egocentric image] --> VLA[VLA backbone]
  L[Language instruction] --> VLA
  LAM -. supervises .-> VLA
  VLA --> Z[Latent action tokens]
  Z --> Arms[Dual-arm joint actions]
  Z --> Loco[Locomotion commands<br/>advance / turn / squat]
  Loco --> LMO[LMO RL low-level policy]
  Arms --> Coord[Coordinated whole-body<br/>loco-manipulation]
  LMO --> Coord
```

## Problem
Humanoid robots need precise locomotion *and* dexterous manipulation to perform challenging loco-manipulation tasks. Existing approaches (modular or end-to-end) are **deficient in manipulation-aware locomotion**, which confines the robot to a limited workspace and prevents **large-space** loco-manipulation. The paper attributes this to (1) scarcity of humanoid teleoperation data for acquiring loco-manipulation knowledge, and (2) the limited precision/stability of existing RL controllers when executing locomotion commands.

## Method
WholeBodyVLA is a **unified latent learning framework** built from three components:

- **Latent Action Model (LAM):** learns **unified latent actions from low-cost action-free egocentric videos**, letting the VLA acquire loco-manipulation knowledge without large teleoperation datasets. An efficient human data-collection pipeline augments the dataset to scale the benefit.
- **VLA backbone:** encodes egocentric images + language instructions into **latent action tokens**, which are decoded via a dual-stream head into **dual-arm joint actions** and **locomotion commands** (not separate base/leg/hand decoders).
- **Loco-manipulation-oriented (LMO) RL policy:** a low-level controller specifically tailored for accurate, stable core loco-manipulation movements — **advancing, turning, and squatting** — that faithfully executes the high-level locomotion commands.

## Results
Verified via comprehensive experiments on the **AgiBot X2 humanoid**, WholeBodyVLA **outperforms the prior baseline by 21.3%** and demonstrates strong generalization and high extensibility across a broad range of tasks. The authors describe it as, to their knowledge, "one of its kind" enabling large-space humanoid loco-manipulation.

## Significance
Extends the generalist-VLA recipe to whole-body humanoid control — historically a separate sub-field. Its distinctive move is decoupling concerns: a LAM that mines loco-manipulation priors from cheap action-free video, plus a dedicated LMO RL controller for reliable low-level execution, so the VLA can target *large-space* (not fixed-base) operation.

## Links
- arXiv: https://arxiv.org/abs/2512.11047
- OpenReview: https://openreview.net/forum?id=OCJmVjyzN7
- Project page: https://opendrivelab.com/wholebodyvla
- GitHub: https://github.com/OpenDriveLab/WholebodyVLA

## Related pages
- 📖 [[In-depth review (figures + ablations)|Review-WholeBodyVLA]]
- [[Humanoid VLA review|Review-Humanoid-VLA]] (Family F1 — latent-vocabulary whole-body VLA)
- [[UniHM|ICLR-2026-UniHM]] (dexterous-hand counterpart)

← Back to [[ICLR-2026]]
