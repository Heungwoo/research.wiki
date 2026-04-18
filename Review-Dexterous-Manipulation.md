# In-Depth Review — Dexterous 5-Finger Manipulation (2018 → 2026)

> Compiled April 2026 · Focus: **multi-finger humanoid hands** (Shadow, Allegro, LEAP, Ability, Inspire, D'Claw, TriFinger) across RL, imitation, VLA, and foundation-grasp approaches. Companion reviews: [[VLA Architectures|Review-VLA-Architecture]] · [[RL for VLA|RL]] · [[Cross-Embodiment|Review-Cross-Embodiment]].

Dex manipulation is the single domain where **pure RL never stopped winning** even as VLA took over tabletop pick-and-place. The 2025–2026 literature shows convergence: VLA policies now enter dex, but they almost always sit on top of, or distill from, an RL/sim core. This review spans the 2018 OpenAI-Shadow line through 2026's foundation-grasp VLAs, organized by approach family.

---

## 1. Why dex is its own problem

Parallel-gripper manipulation is a ≤7-DoF planning problem with discrete contact modes. A dex hand is 16-24 DoF, contacts are sliding/rolling/re-grasping, and sub-mm precision in finger placement changes whether the object stays in hand. This breaks three common VLA assumptions:

1. **Action chunks are short and smooth.** Dex in-hand re-orientation runs for 30-90 s with hundreds of contact transitions — no action chunk captures it.
2. **Sparse reward from task success is trainable.** Dex tasks almost all need stage-aware / contact-based shaping ([[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]], DextrAH, AnyRotate).
3. **Sim-to-real is solvable by vanilla domain randomization.** It isn't — the 2026 trend is **per-joint learned corrections** ([[DexNDM|ICLR-2026-DexNDM]]) and **real-to-sim tuning** (Lin et al. 2025) replacing brute DR.

The problem therefore still looks much more like "hard RL with a really good simulator" than "scale imitation until it works."

---

## 2. The seven approach families

```mermaid
flowchart TB
  A[A. Pure RL + DR<br/>sim-to-real]
  B[B. Demo-augmented RL<br/>DAPG lineage]
  C[C. Imitation from<br/>human video / MoCap]
  D[D. Generalist VLA<br/>with dex support]
  E[E. Dex-specific<br/>foundation grasp]
  F[F. Tactile-heavy dex]
  G[G. Diffusion / flow<br/>policies for dex]

  Q{What's your constraint?}
  Q -- need real in-hand reorient --> A
  Q -- have demos, want fast --> B
  Q -- only have videos --> C
  Q -- want language-conditioned pick --> D
  Q -- open-vocab grasp anything --> E
  Q -- contact-rich, fingertip-critical --> F
  Q -- multimodal grasp distribution --> G
```

§4-§10 describe each family.

---

## 3. Canonical RL-for-dex lineage (the gap you asked about)

This is the backbone for almost every family below. Keep it chronological.

| Year | Paper | Hand | Core mechanism | Link |
|---|---|---|---|---|
| 2017 | **DAPG** — Learning Complex Dex Manip with RL + Demos (Rajeswaran et al., RSS 2018) | ADROIT 24-DoF | NPG initialized from 25 human demos + auxiliary trajectory-tracking reward; the canonical "demos accelerate PG" recipe | [arXiv 1709.10087](https://arxiv.org/abs/1709.10087) · [code](https://github.com/aravindr93/hand_dapg) |
| 2018 | **OpenAI Dactyl** — Learning Dex In-Hand Manipulation | Shadow Hand | PPO with LSTM + massive domain randomization (friction, mass, lighting, latency); first real-robot cube reorient from pure sim | [arXiv 1808.00177](https://arxiv.org/abs/1808.00177) · [blog](https://openai.com/index/learning-dexterity/) |
| 2019 | **OpenAI Rubik's Cube** (Akkaya et al.) | Shadow Hand | **Automatic Domain Randomization (ADR)** — randomizer range grows with success; solved a real Rubik's cube | [arXiv 1910.07113](https://arxiv.org/abs/1910.07113) |
| 2019 | **ROBEL / D'Claw** (Ahn, Zhu, Gupta, Levine, Kumar) | D'Claw (3-finger $3.5k) | Low-cost hardware suite + baseline RL on-hardware — 14,000+ training hours; turn/pose/screw tasks | [arXiv 1909.11639](https://arxiv.org/abs/1909.11639) |
| 2021 | **Isaac Gym** (Makoviychuk et al., NeurIPS D&B) | Shadow / Allegro / TriFinger | **GPU-parallel physics**; 2-3 orders-of-magnitude speedup; the backbone for nearly every modern dex RL paper | [arXiv 2108.10470](https://arxiv.org/abs/2108.10470) |
| 2022 | **DexPoint** (Qin et al., CoRL) | Allegro | Point-cloud-conditioned RL with **imagined hand point clouds** + contact-based rewards; first sim-to-real with point-cloud inputs for dex | [arXiv 2211.09423](https://arxiv.org/abs/2211.09423) · [site](https://yzqin.github.io/dexpoint/) |
| 2022 | **HORA** — In-Hand Rotation via Rapid Motor Adaptation (Qi, Kumar, Calandra, Ma, Malik, CoRL) | Allegro | Teacher-student with **online adaptation module** from proprioception history; natural finger gaits emerge from RL | [arXiv 2210.04887](https://arxiv.org/abs/2210.04887) |
| 2022 | **Visual Dexterity** (Chen, Tippur, Agrawal et al.) | Allegro (open-source <$5k) | Depth-camera RL for arbitrary-rotation reorient of novel shapes, incl. hand-down gravity-fighting case | [arXiv 2211.11744](https://arxiv.org/abs/2211.11744) |
| 2023 | **DexArt** (Bao, Xu, Qin, Wang, CVPR) | Allegro | Benchmark of **articulated-object** dex tasks + point-cloud 3D-repr RL; studies how 3D encoders affect RL decisions | [arXiv 2305.05706](https://arxiv.org/abs/2305.05706) |
| 2023 | **Rotating Without Seeing / Touch Dexterity** (Qi et al.) | Allegro + tactile | **Vision-free** in-hand rotation using only touch — pure tactile RL | [arXiv 2303.10880](https://arxiv.org/abs/2303.10880) |
| 2023 | **Dexterous Functional Grasping** (Agarwal, Shaw, Uppal, Pathak, CoRL) | LEAP | Eigengrasps as a reduced action space + RL; real-world tools (hammer, drill, saucepan) | [arXiv 2312.02975](https://arxiv.org/abs/2312.02975) · [site](https://dexfunc.github.io/) |
| 2023 | **RoboHive** (Kumar, Shah, Zhou et al., NeurIPS D&B) | Shadow + others | Unified framework + ADROIT / in-hand benchmarks used by most modern dex RL papers | [arXiv 2310.06828](https://arxiv.org/abs/2310.06828) |
| 2024 | **DextrAH-G** (Lum, Matak, Makoviichuk et al., CoRL) | 23-DoF arm+hand | **RL teacher + student distillation** over *vectorized geometric fabrics* → depth-based pixels-to-action grasping anything; zero-shot sim-to-real | [arXiv 2407.02274](https://arxiv.org/abs/2407.02274) · [site](https://sites.google.com/view/dextrah-g) |
| 2024 | **DextrAH-RGB** (follow-up) | same | Same recipe but **RGB** student policy — removes depth-sensor dependency | [arXiv 2412.01791](https://arxiv.org/abs/2412.01791) |
| 2024 | **DemoStart** (Bauza et al., DeepMind) | KUKA + 3-finger | **Auto-curriculum** from sparse reward + handful of demos; 100× fewer demos than BC; zero-shot sim-to-real from pixels | [arXiv 2409.06613](https://arxiv.org/abs/2409.06613) |
| 2024 | **AnyRotate** (Yang, Lepora, CoRL) | 4-finger + tactile fingertips | Goal-conditioned RL with **continuous contact-pose/force** observations; first in-hand rotation under *continuously rotating hand gravity* | [arXiv 2405.07391](https://arxiv.org/abs/2405.07391) |
| 2025 | **Sim-to-Real for Humanoid Dex** (Lin, Sachdev, Fan, Malik, Zhu; CoRL) | humanoid + 5-finger | **Automated real-to-sim tuning** + contact/object-goal rewards + divide-and-conquer distillation; grasp-and-reach, box-lift, bimanual handover | [arXiv 2502.20396](https://arxiv.org/abs/2502.20396) · [site](https://toruowo.github.io/recipe/) |
| 2026 | **[[DexNDM\|ICLR-2026-DexNDM]]** | Shadow / Allegro | **Per-joint neural dynamics correction** from seconds of real data — replaces heavy DR | ICLR 2026 |
| 2026 | **[[UniHM\|ICLR-2026-UniHM]]** | humanoid hands | Universal humanoid manipulation model (RL + imitation) | ICLR 2026 |
| 2026 | **[[RFS — Residual Flow Steering\|ICLR-2026-RFS]]** | Shadow / Allegro | Residual flow-field correction on top of flow-matching base; stabilizes contact-rich dex where pure IL/RL fail | ICLR 2026 |

**If I had to pick the six papers to read to understand 2018→2026 RL for dex:** OpenAI 2018 → HORA 2022 → DexPoint 2022 → Visual Dexterity 2022 → DextrAH-G 2024 → DexNDM 2026. That's the arc from "cube in sim" to "learned-dynamics correction for arbitrary objects."

---

## 4. Family A — Pure RL + sim-to-real

The canonical approach: massive GPU sim, PPO/SAC, heavy randomization, teacher-student distillation to vision.

| Paper | Randomization strategy | Real-world result |
|---|---|---|
| OpenAI Dactyl (2018) | Hand-tuned wide DR over physics + visuals | Cube reorient, 50 consecutive successes |
| OpenAI Rubik (2019) | **ADR** — DR range auto-grows | Solved Rubik's cube on real Shadow Hand |
| HORA (2022) | DR + **online proprioceptive adaptation** | Rotate dozens of novel objects on Allegro, trained only on cylinders |
| DextrAH-G (2024) | DR + **geometric fabrics** as control substrate | 23-DoF arm-hand grasps diverse objects from depth, zero-shot |
| DexNDM (2026) | **Real-data per-joint correction** replaces brute DR | Matches DR performance with far less compute |
| Lin et al. (2025) | **Automated real-to-sim identification** | Humanoid dex grasp-and-reach, bimanual handover |

**Trend:** DR-only is dying. The frontier is *learning the sim-to-real gap* (DexNDM, real-to-sim tuning) rather than averaging across it.

---

## 5. Family B — Demo-augmented RL (DAPG lineage)

Rajeswaran's 2018 DAPG is still the template: human demos provide (a) BC init and (b) an auxiliary tracking reward that guides RL exploration on a 24-DoF hand.

| Paper | Demos come from | What RL adds |
|---|---|---|
| DAPG (2018) | 25 MuJoCo teleop demos (ADROIT hammer/door/pen/relocate) | Auxiliary tracking reward + PG; cuts RL sample cost ~10× |
| DemoStart (2024) | Small sim demos | Auto-curriculum from sparse reward; 100× fewer demos than pure BC, sim-to-real from pixels |
| [[DexUMI\|CoRL-2025-DexUMI]] | Wearable glove → hand retarget | IL backbone; RL often added for contact-rich refinement |
| ManipTrans (CVPR 2025) | Human MoCap retargeted | Trajectory tracking as RL reward |

The DAPG recipe shows up everywhere in modern dex — eigengrasps (DexFunc 2023), demonstration-edited RL, and residual refinement policies are all variants.

---

## 6. Family C — Imitation from human video / MoCap

Human hand data is orders of magnitude cheaper than robot teleop. Two sub-branches:

**Sub-branch 1: MoCap retargeting.** GRAB, ARCTIC, ContactPose, DexYCB give per-frame 3D hand+object contact.

| Dataset | Year | What it offers | Link |
|---|---|---|---|
| ContactPose | ECCV 2020 | 2,306 grasps · 25 objects · contact maps + RGB-D | [arXiv 2007.09545](https://arxiv.org/abs/2007.09545) |
| GRAB | ECCV 2020 | Whole-body grasp MoCap, 10 subj × 51 objects | [arXiv 2008.11200](https://arxiv.org/abs/2008.11200) |
| DexYCB | CVPR 2021 | Hand-grasp benchmark + hand-object pose | [arXiv 2104.04631](https://arxiv.org/abs/2104.04631) |
| ARCTIC | CVPR 2023 | **Bimanual** articulated hand-object, 2.1M frames | [arXiv 2204.13662](https://arxiv.org/abs/2204.13662) |
| [[EgoDex\|ICLR-2026-EgoDex]] | ICLR 2026 | Ego-view dex data at scale | ICLR 2026 |

**Sub-branch 2: Internet video.** No MoCap; hand pose estimated from RGB.

- **VideoDex** (Shaw et al., CoRL 2022) — use human video as action priors, not just visual pretraining. [arXiv 2212.04498](https://arxiv.org/abs/2212.04498)
- **ViViDex** (2024) — vision-based dex from in-the-wild videos. [arXiv 2404.15709](https://arxiv.org/abs/2404.15709)
- **[[ManipTrans\|CVPR-2025]]** (CVPR 2025) — human MoCap → dex policy transfer
- **[[DexUMI\|CoRL-2025-DexUMI]]** — wearable glove bridging human-robot gap

---

## 7. Family D — Generalist VLA with dex support

Most pre-2025 VLAs were gripper-only. The 2025–26 wave adds dex action heads.

| Paper | Dex approach | Hand |
|---|---|---|
| [[DexVLA\|CoRL-2025-DexVLA]] | Dex-specific tokens/action head on top of VLM backbone | Allegro / LEAP |
| [[UniHM\|ICLR-2026-UniHM]] | Universal humanoid manipulation policy incl. dex | humanoid hands |
| [[π0.5 (dex demos)\|CoRL-2025-pi05]] | Flow-matching action expert extended to 5-finger | mixed |
| [[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]] | Full-body VLA including dex actuation | humanoid |
| [[RFS\|ICLR-2026-RFS]] | Residual flow correction on top of generalist flow base | Shadow / Allegro |

**Open question:** no generalist VLA has matched the dex performance of specialist RL stacks on in-hand reorient. RFS + PLD suggest the winning pattern is **VLA for high-level sequencing, RL residual for contact phase.**

---

## 8. Family E — Dex-specific foundation grasp models

| Paper | Pretraining signal | Scale | Link |
|---|---|---|---|
| **GraspVLA** (Galbot) | SynGrasp-1B — billion-frame synthetic grasping | 1B frames | [arXiv 2505.03233](https://arxiv.org/abs/2505.03233) |
| **DexGraspVLA** (Psi-Robot, AAAI'26 Oral) | Dex grasp VLA framework | — | [arXiv 2502.20900](https://arxiv.org/abs/2502.20900) · [code](https://github.com/Psi-Robot/DexGraspVLA) |
| **DexVLG** (ICCV 2025) | Dex vision-language-grasp | — | [arXiv 2507.02747](https://arxiv.org/abs/2507.02747) |
| **[[DexGrasp Anything\|CVPR-2025]]** (CVPR 2025 Highlight) | Physics-aware universal dex grasp synthesis | — | [arXiv 2503.08257](https://arxiv.org/abs/2503.08257) |
| **[[FoundationGrasp\|IROS-2025]]** | Foundation-scale grasp model | — | IROS 2025 |
| **[[UniGraspTransformer\|CVPR-2025]]** | Unified transformer over grasps | — | CVPR 2025 |
| **DexGraspNet 2.0** (2024) | Generative grasping in cluttered scenes | — | [arXiv 2410.23004](https://arxiv.org/abs/2410.23004) |

Grasp datasets powering these: **DexGraspNet** ([arXiv 2210.02697](https://arxiv.org/abs/2210.02697), 1.32M grasps × 5,355 objects) is the most cited.

---

## 9. Family F — Tactile-heavy dex

Tactile is how fingers actually work. The 2024-26 wave finally has production-quality touch.

| Paper | Tactile sensor | Key finding |
|---|---|---|
| Rotating Without Seeing (2023) | vision-based tactile on Allegro | Pure-touch rotation works for seen shapes |
| AnyRotate (2024) | 4-fingertip tactile | Gravity-invariant continuous rotation |
| **[[DexSkin\|CoRL-2025-DexSkin]]** | Full-hand tactile skin | Skin-wide contact map for dex |
| **[[Tactile Beyond Pixels\|CoRL-2025]]** | Multi-modal tactile | Tactile as a *modality*, not a scalar |
| **[[Tactile-VLA\|arxiv]]** | VLA + tactile | Tactile tokens inside VLA |
| **[[VLA-Touch\|arxiv]]** | VLA + dense touch | Tactile for contact-rich refinement |
| **[[OmniVTLA\|arxiv]]** | Vision-tactile-language-action | Unified modality |
| **[[VTAO-BiManip\|IROS-2025]]** | Bimanual + visuotactile | Bimanual dex |
| **[[TaF-VLA\|arxiv]]** | Tactile as feedback | Force-closure style signal |

---

## 10. Family G — Diffusion / flow policies for dex

Multi-modal grasp distributions suit diffusion heads.

| Paper | Where diffusion sits |
|---|---|
| **[[DexHandDiff\|CVPR-2025]]** | Diffusion over dex hand poses |
| **[[DexDiffuser\|IROS-2025]]** | Diffusion grasp generation |
| **[[DexGrasp Anything\|CVPR-2025]]** | Physics-aware diffusion |
| **[[Grasp2Grasp (Schrödinger Bridge)\|NeurIPS-2025]]** | Grasp-to-grasp transport |
| **[[RFS\|ICLR-2026-RFS]]** | Residual *flow* on top of flow-matching base |

---

## 11. Hardware landscape (2018 → 2026)

| Hand | Year | DoF | Cost | Notes |
|---|---|---|---|---|
| **Shadow Hand** | 2003- | 24 | ~$100k | Gold standard, tendon-driven, the OpenAI cube platform |
| **Allegro Hand** (Wonik) | 2013- | 16 | ~$16k | Research workhorse — HORA, DexPoint, DexArt, AnyRotate |
| **D'Claw** (ROBEL) | 2019 | 9 | ~$3.5k | Three-fingered, hardware-robust for on-robot RL |
| **TriFinger** | 2020 | 9 | DIY | Used in RL Challenge; 6-DoF cube repose |
| **Ability Hand** (Psyonic) | 2022- | 6 | ~$20k | Bionic/prosthetic + research variant; 0.2s close time, integrated tactile; used by Meta/Apptronik |
| **LEAP Hand** (CMU, RSS 2023) | 2023- | 16 | $2k | 1/8 cost of Allegro, outperforms it in most sim2real tasks | [arXiv 2309.06440](https://arxiv.org/abs/2309.06440) |
| **LEAP Hand V2** | 2024- | — | — | Hybrid rigid-soft, improved dexterity |
| **Inspire Hand RH56** (FTP) | 2023- | 6 active / 12 joints | ~$9k | China-mass-produced; 17 tactile sensors; **paired with Unitree G1**, democratizing humanoid dex |
| **Figure / 1X / Tesla Bot hands** | 2024- | varies | proprietary | Humanoid OEM hands — details public-NDA; mostly 5-finger underactuated |

**Democratization curve:** LEAP ($2k) and Inspire (~$9k) changed what "research-accessible" means. Papers since 2024 increasingly report LEAP as the primary hand.

---

## 12. Data and simulation landscape

| Layer | Asset | Role |
|---|---|---|
| **Simulators** | Isaac Gym / Isaac Lab, ManiSkill2/3, RoboHive, MuJoCo, SAPIEN | GPU-parallel sim is the reason 2020+ dex RL works at all |
| **Grasp datasets** | DexGraspNet (1.32M grasps), DexGraspNet 2.0 (cluttered), GRAB, ContactPose, DexYCB, ARCTIC (bimanual) | Fuel for imitation / diffusion grasps |
| **Benchmarks** | ADROIT (DAPG 5 tasks: hammer/door/pen/relocate/+), D'Claw pose/turn/screw, TriFinger cube-repose, DexArt articulated, ManiSkill2 dex, RoboHive | Standardized eval suites |
| **Video data** | Ego4D, EPIC-KITCHENS, [[EgoDex\|ICLR-2026-EgoDex]] | Human video priors for VideoDex / ViViDex / ManipTrans |
| **Object libraries** | Objaverse, YCB, ShapeNet, PartNet-Mobility | Asset diversity for generalization |

**Canonical DAPG 5 tasks** (still a reference today): `hammer-v0` (drive nail), `door-v0` (open latched door), `pen-v0` (in-hand reposition), `relocate-v0` (pickup + place ball), `hammer-use`. Living in `mjrl` / RoboHive.

---

## 13. Trends 2018 → 2026

**T1 — Sim-to-real moved from brute DR to learned corrections.** The arc: hand-tuned DR (2018) → ADR (2019) → adaptation modules (HORA 2022) → geometric-fabric priors (DextrAH 2024) → per-joint neural dynamics ([[DexNDM\|ICLR-2026-DexNDM]] 2026) → automated real-to-sim ID (Lin 2025). Each step shrinks the randomization budget you need.

**T2 — RL is still the dex core even in the VLA era.** Almost every 2025-26 dex-capable VLA uses RL inside — as a teacher policy (DextrAH distillation), a residual corrector ([[RFS\|ICLR-2026-RFS]], [[PLD\|ICLR-2026-PLD]]), or an outcome-conditioned step ([[RECAP\|ICLR-2026-RECAP]]). VLA did not absorb dex the way it absorbed tabletop.

**T3 — Vision-free / tactile-first dex is viable.** Rotating Without Seeing (2023) and AnyRotate (2024) showed touch alone can drive continuous rotation. The 2025-26 tactile-VLA line (DexSkin, Tactile-VLA, VLA-Touch) bakes this into generalist policies.

**T4 — Hardware democratization is reshaping benchmarks.** Papers pre-2022 were Shadow (elite) or Allegro (still $16k). Post-LEAP (2023) and Inspire (2024), low-cost 5-finger hands are the default. Expect Shadow-Hand-only benchmarks to lose centrality by 2027.

**T5 — Human-video pretraining is the imitation direction.** VideoDex (2022) was early; ManipTrans, DexUMI, and EgoDex carry it forward. But almost always combined with RL fine-tuning — no one ships pure video-IL dex in production.

**T6 — Dex "foundation models" are split between grasp-only and full manipulation.** GraspVLA / DexGraspVLA / DexGrasp-Anything are **grasp-only foundation** (pick and functional-hold). True full-dex foundation (reorient + manip + tool-use) is still open — DexVLA and UniHM are the closest.

---

## 14. What's solved vs. open

**Solved / near-saturated:**
- In-hand rotation of a single cube on Shadow — **benchmark-saturated** by OpenAI-style PPO+DR since 2019.
- Grasp a novel rigid object from a table (given vision) — GraspVLA / DextrAH-G do this >90% zero-shot.
- Finger gaiting around convex shapes — HORA/Visual-Dexterity solved this on Allegro.

**Open:**
- **Fully autonomous arbitrary-object in-hand reorientation** — still dominated by task-specific policies. No single policy does pen + screwdriver + mug + spoon reorient in hand without retraining.
- **Force control as a bottleneck for contact-rich tasks** — opening a jar, screwing a cap, threading a wire. Tactile-VLA work is promising but not solved.
- **Long-horizon tool use** — grasp-functional-use is split across papers; no integrated pipeline hammers a nail, sets it down, picks up screwdriver, drives a screw autonomously.
- **Cross-hand transfer** — policies trained on Shadow don't zero-shot to LEAP. Embodiment-agnostic dex foundation models (UniHM, X-VLA dex heads) are very early.
- **Bimanual dex coordination** — ARCTIC provides data, [[VTAO-BiManip\|IROS-2025]] shows first systems, but real-world bimanual dex handover remains brittle outside Lin 2025's demo.
- **Sim-to-real for compliant / soft objects** — most dex sim-to-real assumes rigid objects. Soft-object contact (cloth, deformable food, skin-on-skin) is a research gap.

---

## 15. Reading path by goal

```mermaid
flowchart LR
  A[Solve in-hand rotation<br/>benchmark] --> A1[OpenAI 2018/2019<br/>HORA 2022]
  B[Grasp anything from pixels<br/>in real world] --> B1[DextrAH-G/RGB 2024<br/>GraspVLA 2025]
  C[Language-conditioned<br/>dex task] --> C1[DexVLA · UniHM<br/>DexGraspVLA]
  D[Need tactile<br/>contact-rich refine] --> D1[DexSkin · AnyRotate<br/>Tactile-VLA]
  E[Limited demos,<br/>want RL to bridge] --> E1[DAPG 2018<br/>DemoStart 2024]
  F[Need sim-to-real<br/>without huge DR] --> F1[DexNDM 2026<br/>Lin 2025 real-to-sim]
```

---

## 16. Sources (URLs, non-fabricated)

**RL-for-dex foundations**
- OpenAI Dactyl — https://arxiv.org/abs/1808.00177 · https://openai.com/index/learning-dexterity/
- OpenAI Rubik's Cube / ADR — https://arxiv.org/abs/1910.07113
- DAPG — https://arxiv.org/abs/1709.10087 · https://github.com/aravindr93/hand_dapg
- ROBEL / D'Claw — https://arxiv.org/abs/1909.11639 · https://sites.google.com/view/roboticsbenchmarks/
- Isaac Gym — https://arxiv.org/abs/2108.10470
- DexPoint — https://arxiv.org/abs/2211.09423 · https://yzqin.github.io/dexpoint/
- HORA (In-Hand Rotation via RMA) — https://arxiv.org/abs/2210.04887 · https://haozhi.io/hora/
- Visual Dexterity — https://arxiv.org/abs/2211.11744
- DexArt — https://arxiv.org/abs/2305.05706 · https://www.chenbao.tech/dexart/
- Rotating Without Seeing — https://arxiv.org/abs/2303.10880
- Dexterous Functional Grasping — https://arxiv.org/abs/2312.02975 · https://dexfunc.github.io/
- RoboHive — https://arxiv.org/abs/2310.06828
- DextrAH-G — https://arxiv.org/abs/2407.02274 · https://sites.google.com/view/dextrah-g
- DextrAH-RGB — https://arxiv.org/abs/2412.01791
- DemoStart — https://arxiv.org/abs/2409.06613
- AnyRotate — https://arxiv.org/abs/2405.07391 · https://maxyang27896.github.io/anyrotate/
- Sim-to-Real Humanoid Dex (Lin et al.) — https://arxiv.org/abs/2502.20396 · https://toruowo.github.io/recipe/

**VLA / foundation grasp**
- GraspVLA — https://arxiv.org/abs/2505.03233
- DexGraspVLA — https://arxiv.org/abs/2502.20900 · https://github.com/Psi-Robot/DexGraspVLA
- DexVLG — https://arxiv.org/abs/2507.02747
- FunGrasp — https://arxiv.org/abs/2411.16755

**Datasets**
- DexGraspNet — https://arxiv.org/abs/2210.02697 · https://pku-epic.github.io/DexGraspNet/
- DexGraspNet 2.0 — https://arxiv.org/abs/2410.23004
- ContactPose — https://arxiv.org/abs/2007.09545 · https://github.com/facebookresearch/ContactPose
- GRAB — https://arxiv.org/abs/2008.11200 · https://grab.is.tue.mpg.de/
- DexYCB — https://arxiv.org/abs/2104.04631 · https://dex-ycb.github.io/
- ARCTIC — https://arxiv.org/abs/2204.13662 · https://arctic.is.tue.mpg.de/
- ManiSkill2 — https://arxiv.org/abs/2302.04659

**Imitation from video**
- VideoDex — https://arxiv.org/abs/2212.04498 · https://video-dex.github.io/
- ViViDex — https://arxiv.org/abs/2404.15709

**Hardware**
- LEAP Hand — https://arxiv.org/abs/2309.06440 · https://v1.leaphand.com/
- Psyonic Ability Hand — https://www.psyonic.io/ability-hand
- Inspire Hand RH56 — https://en.inspire-robots.com/

---

## 17. Related wiki pages

- Dex papers already covered: [[DexNDM|ICLR-2026-DexNDM]] · [[UniHM|ICLR-2026-UniHM]] · [[RFS|ICLR-2026-RFS]] · [[DexUMI|CoRL-2025-DexUMI]] · [[ClutterDexGrasp|CoRL-2025-ClutterDexGrasp]] · [[DexVLA|CoRL-2025-DexVLA]]
- Methodology companions: [[RL for VLA|RL]] · [[VLA Architectures|Review-VLA-Architecture]] · [[Cross-Embodiment|Review-Cross-Embodiment]]

← Back to [[Home]]
