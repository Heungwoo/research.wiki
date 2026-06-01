# CVPR 2025 — VLA & Manipulation Survey

> Compiled April 2026 (in retrospect). Focus: CVPR 2025 VLA / manipulation papers, with a CVPR 2025 → CoRL 2025 / NeurIPS 2025 / ICLR 2026 lineage map.

## TL;DR

CVPR 2025 (Nashville, June 10–17) accepted **2,878 of 13,008 submissions (22.1%)**. **No VLA / manipulation paper won a top award** — the Best Paper was VGGT (3D reconstruction), Best Student Paper was Neural Inverse Rendering. Closest VLA distinctions: **RoboSpatial** (Oral), **OmniManip** (Highlight), **DexGrasp Anything** (Highlight).

CVPR 2025's contribution to VLA is **perception-first**, distinct from CoRL 2025 (action structure) and ICLR 2026 (decoders). Five distinguishing trends:

1. **Perception-first VLAs** — spatial reasoning (RoboSpatial, PhysVLM), grounding masks (RoboGround), object primitives (OmniManip), semantic flow (G3Flow), visual prompts (CrayonRobo).
2. **3D is CVPR's signature contribution.** 3D-MVP, Lift3D, G3Flow, RoboSpatial, VidBot all work in the 3D/point-cloud regime. CoRL 2025 and ICLR 2026 are more 2D-token dominated.
3. **Visual chain-of-thought rather than language CoT.** CoT-VLA's subgoal-image CoT, Magma's Trace-of-Mark, OmniManip's rendered primitives — CVPR's CoT is *pixel-side*, not text-side.
4. **Human video as manipulation data + digital-twin sim.** VidBot, ManipTrans, GenManip push sim-asset + human-video scaling rather than real-robot teleop.
5. **No flagship generalist baseline.** CVPR 2025 has no π0.5-class headline release. The closest are Magma (generalist multimodal agent) and UniAct (cross-embodiment universal action space). The production-baseline lane was claimed by CoRL / arXiv releases (π0.5, GR00T N1.x, Gemini Robotics).

**Strongest cross-venue seed:** CoT-VLA → ICLR 2026 **[[dVLA|ICLR-2026-dVLA]]** (explicit multimodal-CoT → discrete-diffusion action decoding).

## Flagship: CoT-VLA

```mermaid
flowchart LR
  O[Obs + instruction] --> V[VILA-U 7B]
  V -- AR --> SG[Subgoal image<br/>generated visually]
  SG --> V2[VLA continues]
  V2 --> A[Action chunk]
```

**[[CoT-VLA|#cot-vla]]** (Zhao et al., NVIDIA + Stanford + MIT, CVPR 2025, [2503.22020](https://arxiv.org/abs/2503.22020)) is the highest-impact CVPR 2025 VLA for this wiki's purposes. A 7B VLA built on VILA-U **autoregressively generates a subgoal image before emitting an action chunk** — the first visual CoT as an explicit generated frame inside a VLA. +17% real / +6% sim over prior SOTA. Its multimodal-CoT idea is directly generalized in ICLR 2026 [[dVLA|ICLR-2026-dVLA]] (*Diffusion VLA with Multimodal Chain-of-Thought*) and adjacent to NeurIPS 2025 [[DreamVLA|NeurIPS-2025-DreamVLA]] and [[ThinkAct|NeurIPS-2025-ThinkAct]].

## Section index

1. [VLA Architecture & Backbones](#1-vla-architecture--backbones)
2. [Reasoning / CoT / Planning VLAs](#2-reasoning--cot--planning-vlas)
3. [3D / Point-Cloud VLAs](#3-3d--point-cloud-vlas)
4. [Object-Centric / Affordance / Grounded](#4-object-centric--affordance--grounded)
5. [Diffusion / Flow-Matching Policies](#5-diffusion--flow-matching-policies)
6. [Dexterous / Bimanual / Humanoid](#6-dexterous--bimanual--humanoid)
7. [Data / Benchmarks / Simulation](#7-data--benchmarks--simulation)
8. [CVPR 2025 → later venues lineage](#8-lineage)

---

## 1. VLA Architecture & Backbones

| Paper | Novelty |
|---|---|
| **[Magma](https://arxiv.org/abs/2502.13130)** (Microsoft) | Unified agent foundation model across **GUI + robot manipulation** via Set-of-Mark / Trace-of-Mark pretraining on heterogeneous VL data |
| **[UniAct](https://arxiv.org/abs/2501.10105)** (Tsinghua AIR/SenseTime/PKU) | **VQ codebook of universal actions** + per-embodiment decoder. 0.5B UniAct beats models 14× larger on cross-embodiment evals |
| **[MoManipVLA](https://arxiv.org/abs/2503.13446)** (BIT) | Adaptation framework to lift **fixed-base pretrained VLAs to mobile-base** settings; +4.2% vs prior mobile-manip SOTA |
| **[RoboGround](https://arxiv.org/abs/2504.21530)** (Shanghai AI Lab) | **Grounding masks as intermediate modality** between VLM and low-level policy; auto-generated simulator corpus |
| **[CrayonRobo](https://arxiv.org/abs/2505.02166)** (Tencent/THU) | 2D visual prompts (**arrows, points** overlaid on RGB) drive end-to-end SE(3) policy |

---

## 2. Reasoning / CoT / Planning VLAs

| Paper | Novelty |
|---|---|
| **[CoT-VLA](https://arxiv.org/abs/2503.22020)** (NVIDIA/Stanford/MIT) | **Visual chain-of-thought**: autoregressively generate a subgoal image *before* emitting an action chunk. +17% real / +6% sim |
| **[RoboBrain](https://arxiv.org/abs/2502.21257)** (BAAI) | Unified MLLM producing plans + affordances + end-effector trajectories; new ShareRobot dataset |
| **PhysVLM** (CAS) | Adds **Space-Physical Reachability Map (S-P Map)** to VLM inputs; +14% over GPT-4o on EQA-phys |
| **[Code-as-Monitor](https://arxiv.org/abs/2412.04455)** | VLM failure detection via code constraints (monitoring, not policy) |

---

## 3. 3D / Point-Cloud VLAs (CVPR's signature)

| Paper | Novelty |
|---|---|
| **[RoboSpatial](https://arxiv.org/abs/2411.16537)** *(Oral)* (OSU + NVIDIA) | **1M images + 5k 3D scans + 3M spatial annotations** — trains VLMs that lift spatial affordance + relation prediction + manipulation |
| **[3D-MVP](https://arxiv.org/abs/2406.18158)** (CMU/NVIDIA) | **Masked autoencoding on Objaverse** pretrains a multi-view transformer for gripper-pose prediction |
| **[Lift3D Policy](https://arxiv.org/abs/2411.18623)** (PKU) | **Cheaply lift 2D foundation models** (DINOv2, SigLIP) to point-cloud policies via task-aware MAE + positional lift |
| **[G3Flow](https://arxiv.org/abs/2411.18369)** (CUHK) | **Live 3D semantic flow** (digital-twin + VFM + pose tracking) feeds a diffusion policy; robust to occlusion |

---

## 4. Object-Centric / Affordance / Grounded

| Paper | Novelty |
|---|---|
| **[OmniManip](https://arxiv.org/abs/2501.03841)** *(Highlight)* (PKU/BAAI) | Dual closed-loop: VLM reasons over **object-centric interaction primitives**; 6D pose tracker executes. **68.3% rigid / 61.7% articulated zero-shot** |
| **[CrayonRobo](https://arxiv.org/abs/2505.02166)** (Tencent/THU) | Sketch-style 2D visual prompts drive action generation |
| **[AffordDP](https://arxiv.org/abs/2412.03142)** | Affordance-guided diffusion policy |

---

## 5. Diffusion / Flow-Matching Policies

| Paper | Novelty |
|---|---|
| **[KStar Diffuser](https://arxiv.org/abs/2503.10743)** (CUHK/Tencent) | Bimanual diffusion with **kinematic-aware dynamic graph** over both arms + differentiable kinematics regularizer |
| **FlowRAM** (CAS) | Flow-matching policy with **Mamba-based region-aware encoding** + dynamic-radius perception schedule |
| **[DexGrasp Anything](https://arxiv.org/abs/2503.08257)** *(Highlight)* (ShanghaiTech) | Diffusion grasp generator with **physics-in-the-loop guidance** (surface-pull + penetration-repulsion); 3.4M grasps / 15k objects |
| **[AffordDP](https://arxiv.org/abs/2412.03142)** | Affordance-guided diffusion policy |
| **[G3Flow](https://arxiv.org/abs/2411.18369)** | (also 3D) 3D semantic flow → diffusion policy |

---

## 6. Dexterous / Bimanual / Humanoid

| Paper | Novelty |
|---|---|
| **[ManipTrans](https://arxiv.org/abs/2503.21860)** (Tsinghua/BAAI) | Two-stage (generalist trajectory imitator + residual FT) **transfer from human MoCap to dex robots**; releases DexManipNet (3.3k episodes) |
| **[DexGrasp Anything](https://arxiv.org/abs/2503.08257)** *(Highlight)* | Physics-aware universal dex grasp synthesis |
| **[DexHandDiff](https://arxiv.org/abs/2411.18562)** | Diffusion for dex hand manipulation |
| **[UniGraspTransformer](https://arxiv.org/abs/2412.02699)** | Universal grasp transformer |
| **[MobileH2R](https://arxiv.org/abs/2501.04595)** | Human-to-robot transfer for mobile manipulation |
| **ManiVideo** | Dex hand-object video generation |
| **Let Humanoid Robots Go Hiking** | Humanoid outdoor locomotion |

---

## 7. Data / Benchmarks / Simulation

| Paper | Novelty |
|---|---|
| **[RoboSpatial](https://arxiv.org/abs/2411.16537)** *(Oral)* | 1M images + 5k 3D scans + 3M spatial annotations |
| **[GenManip](https://arxiv.org/abs/2506.10966)** (Shanghai AI Lab) | **LLM-driven task-oriented scene graph** sim; 10k rigid + 100 articulated assets + 200 curated scenarios |
| **[VidBot](https://arxiv.org/abs/2503.07135)** (ETH Zürich) | Monocular human video → depth + SfM → **metric 3D hand trajectories** → coarse-to-fine diffusion policy. +20% zero-shot across 13 tasks |
| **RoboBrain's ShareRobot** | Multi-capability MLLM training dataset |
| **ManipTrans's DexManipNet** | 3.3k-episode dex bimanual dataset |
| **RoboTwin Dual-Arm Challenge** (MEIS workshop) | 64 teams, 17 bimanual tasks; [tech report](https://arxiv.org/abs/2506.23351) |

---

## 8. Lineage

### CVPR 2025 → CoRL 2025 / NeurIPS 2025 / ICLR 2026

| CVPR 2025 seed | Descendant |
|---|---|
| **CoT-VLA** (subgoal-image CoT) | **[[dVLA\|ICLR-2026-dVLA]]** (ICLR 2026 — multimodal CoT in discrete diffusion), **[[ThinkAct\|NeurIPS-2025-ThinkAct]]** (NeurIPS 2025 — RL reward-shaped MLLM plans), **[[DreamVLA\|NeurIPS-2025-DreamVLA]]** (NeurIPS 2025 — multi-modal world-knowledge forecasting) |
| **Magma** (Trace-of-Mark, unified agent) | **[[X-VLA\|ICLR-2026-X-VLA]]**, **[[UniVLA\|ICLR-2026-UniVLA]]**, **[[XR-1\|ICLR-2026-XR-1]]** (cross-embodiment / cross-domain generalists) |
| **UniAct** (VQ universal action space) | **[[Discrete Diffusion VLA\|ICLR-2026-Discrete-Diffusion-VLA]]**, **[[DIVA & Fast-dVLA\|ICLR-2026-DIVA-Fast-dVLA]]**, **[[FASTER\|ICLR-2026-FASTER]]**, **[[OmniSAT\|ICLR-2026-OmniSAT]]** (tokenized action families) |
| **RoboBrain** | RoboBrain 2.0 technical report (arXiv 2507.02029, July 2025) |
| **RoboSpatial / PhysVLM / RoboGround** (spatial + grounding) | **[[VLM4VLA\|ICLR-2026-VLM4VLA]]** (VLM-benchmark analysis) + **[[Embodied-R1\|ICLR-2026-Embodied-R1]]** (keypoint-grounded RL) |
| **3D-MVP / Lift3D / G3Flow** (3D-pretrain) | CoRL 2025 **3DS-VLA**; NeurIPS 2025 **BridgeVLA** (2D-heatmap unification) |
| **VidBot** (human-video → 3D affordance) | CoRL 2025 **[[DexUMI\|CoRL-2025-DexUMI]]**, **[[Visual Imitation → Humanoid\|CoRL-2025-Visual-Imitation-Humanoid]]**, **[[X-Sim\|CoRL-2025-X-Sim]]**; ICLR 2026 **[[EgoDex\|ICLR-2026-EgoDex]]**, **[[Human-Video Pretraining\|ICLR-2026-Human-Video-Pretraining]]** |
| **ManipTrans / DexGrasp Anything / DexHandDiff** | CoRL 2025 **[[DexUMI\|CoRL-2025-DexUMI]]**, **[[ClutterDexGrasp\|CoRL-2025-ClutterDexGrasp]]**; ICLR 2026 **[[DexNDM\|ICLR-2026-DexNDM]]**, **[[UniHM\|ICLR-2026-UniHM]]**, **[[RFS\|ICLR-2026-RFS]]** |
| **GenManip** (LLM-driven scene graph sim) | NeurIPS 2025 **HumanoidGen**, **DexFlyWheel**; ICLR 2026 **[[RoboCasa365\|ICLR-2026-RoboCasa365]]**, **[[WorldGym\|ICLR-2026-WorldGym]]** |
| **FlowRAM / KStar Diffuser** (flow/diffusion policies) | CoRL 2025 **[[DSRL\|CoRL-2025-DSRL]]**, **[[Streaming Flow Policy\|CoRL-2025-Streaming-Flow-Policy]]**; NeurIPS 2025 **[[ReinFlow\|NeurIPS-2025-ReinFlow]]**, **[[Real-Time Chunking\|NeurIPS-2025-Real-Time-Chunking]]** |

### Validation notes (common CVPR 2025 miscitations)

- **CoT-VLA's arXiv is [2503.22020](https://arxiv.org/abs/2503.22020)** — not 2403.09631 (that's 3D-VLA by Zhen et al., ICML 2024).
- **CoA-VLA ([2412.20451](https://arxiv.org/abs/2412.20451))** is **ICCV 2025**, not CVPR 2025.
- **SpatialVLA ([2501.15830](https://arxiv.org/abs/2501.15830))** is **RSS 2025**, not CVPR.
- **DexVLA ([2502.05855](https://arxiv.org/abs/2502.05855))** is **CoRL 2025** — see [[DexVLA|CoRL-2025-DexVLA]].
- **MolmoAct ([2508.07917](https://arxiv.org/abs/2508.07917))** is **Ai2 arXiv-only**, Aug 2025.

---

## Sources

- [CVPR 2025 accepted papers](https://cvpr.thecvf.com/Conferences/2025/AcceptedPapers) · [Awards press](https://cvpr.thecvf.com/Conferences/2025/News/Awards_Press) · [OpenAccess](https://openaccess.thecvf.com/CVPR2025)
- [Paper Copilot — CVPR 2025 statistics](https://papercopilot.com/statistics/cvpr-statistics/cvpr-2025-statistics/)
- [Embodied AI Workshop CVPR 2025](https://embodied-ai.org/cvpr2025/)
- [52CV/CVPR-2025-Papers](https://github.com/52CV/CVPR-2025-Papers) · [Psi-Robot Awesome VLA](https://github.com/Psi-Robot/Awesome-VLA-Papers) · [jonyzhang2023 awesome-embodied-vla](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln)

← Back to [[CVPR-2025]] · [[CVPR]] · [[Home]]
