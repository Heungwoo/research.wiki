# ICLR 2026 — VLA & Manipulation Survey

> Compiled April 2026 · **Rebuilt May 2026** against the official accepted-paper list at <https://iclr.cc/virtual/2026/papers.html> (5,355 accepted; ~211 VLA / robot-manipulation related).

## TL;DR

ICLR 2026 accepted **5,355 papers out of 19,525 submissions (27.4% acceptance — the lowest in three years)**. By keyword filter on the official list, **~211 papers** are VLA / robot-manipulation / embodied-AI / dexterous / humanoid / navigation related — the largest VLA cohort in ICLR history. Five threads stand out:

1. **VLA architecture proliferates beyond π-style flow matching** — unified diffusion (Unified Diffusion VLA), AR + diffusion hybrids (HybridVLA), adaptive-reasoning unified models (OneTwoVLA), reasoning-augmented (Vlaser), latent-action (villa-X), bimanual specialists (TwinVLA), pixel-grounded (PixelVLA), efficient-meta-cotraining (MetaVLA).
2. **Spatial / 3D grounding becomes a first-class lever**: Spatial Forcing aligns implicit 3D representations, *From Spatial to Actions* uses spatial-foundation priors, *Spatially Guided Training* injects 3D supervision, *Seeing Across Views* benchmarks the gap.
3. **Reinforcement fine-tuning closes the SFT gap** — PLD's residual RL with self-generated data hits ~99% LIBERO; SARM's stage-aware reward modeling for long-horizon; SimpleVLA-RL beats π0 on RoboTwin and discovers the "pushcut" phenomenon; VITA uses VLMs as zero-shot reward models.
4. **Robustness, safety, and efficiency** — *On Robustness of VLA against Multi-Modal Perturbations*, *Robust Fine-tuning via Parameter Merging*, *Verifier-free Test-Time Sampling*, *Action-aware Dynamic Pruning*, SP-VLA token pruning, AutoQVLA channel-aware quantization.
5. **Egocentric / synthetic data continues to push the pretraining ceiling**: EgoDex (829h), RoboCasa365 (~2,200h), Embodied-Points-200K (Embodied-R1), VLA-IT 650K (InstructVLA), RoboArena ∞ for unbounded eval, WorldGym for closed-loop world-model evaluation.

The **production reference** for nearly every ICLR 2026 paper is **PI's π0.6 / π*0.6 / π0.7 lineage** — these are PI technical reports, not ICLR 2026 papers, but they are the empirical baselines that submitted methods compete against.

---

## What changed in this rebuild (vs. April 2026 draft)

The April draft cross-listed several papers we later confirmed are **not at ICLR 2026**: π0.6 / π0.7 / π*0.6 + RECAP / RL Tokens (Physical Intelligence technical reports), the Feb-2026 arXiv preprints LBM Co-training (TRI), AsyncVLA (Levine lab) and Steerable Policies (Berkeley + PI), and several wiki pages whose paper title couldn't be matched in the official accepted list (DDVLA-manipulation, dVLA, DIVA & Fast-dVLA, HiMoE-VLA, HyperVLA, OmniSAT, VLA-RFT, XR-1, Human-Video Pretraining). Those analyses remain valuable as preprint references and have been relocated to a separate section in the [[ICLR-2026]] index.

The survey below has been re-anchored on the verified accepted set, with newly-identified ICLR 2026 papers added per category.

---

## Production baseline (referenced — not at ICLR 2026)

```mermaid
flowchart LR
  V[Vision] --> B[Gemma3-4B<br/>VLM Backbone]
  L[Language Instruction] --> B
  B --> H[High-Level<br/>Subtask Predictor]
  B --> AE[~860M Flow-Matching<br/>Action Expert]
  H --> AE
  AE -- 5 Euler steps --> A[Action Chunk<br/>~63 ms on H100]
```

The current production reference is **[[π0.6|PI-pi06]]** (Physical Intelligence, Nov 2025): hierarchical VLA, Gemma3-4B backbone, ~860M flow-matching action expert, 5 denoising steps, 63 ms / chunk on H100. Successor **[[π*0.6 + RECAP|PI-RECAP]]** adds RL-from-experience via positive/negative outcome conditioning. **[[π0.7|PI-pi07]]** (Apr 2026) adds steerable multi-modal prompting.

These are PI technical reports — not ICLR 2026 papers — but most ICLR 2026 papers position themselves relative to this lineage.

---

## Section index

1. [VLA Architecture](#1-vla-architecture)
2. [VLA Data & Benchmarks](#2-vla-data--benchmarks)
3. [Training Approaches](#3-training-approaches)
4. [Spatial Grounding & 3D](#4-spatial-grounding--3d)
5. [Robustness · Efficiency · Adaptation](#5-robustness--efficiency--adaptation)
6. [Dexterous · Bimanual · Humanoid](#6-dexterous--bimanual--humanoid)
7. [Reinforcement Learning for VLA](#7-reinforcement-learning-for-vla)
8. [World Models & Video for Actions](#8-world-models--video-for-actions)
9. [Trends & Key Findings](#9-trends--key-findings)
10. [Reading List](#10-reading-list)

---

## 1. VLA Architecture

### 1.1 Diffusion-based and hybrid action decoders

The 2025 baseline is **flow matching** (π0 / π0.5 / π0.6) — already non-autoregressive. ICLR 2026 introduces multiple structural alternatives that share the VLM and action paths in different ways.

```mermaid
flowchart TB
  subgraph FM[Flow Matching - 2025 baseline]
    FM_VLM[VLM Backbone] -. continuous features .-> FM_AE[Separate Action Expert<br/>continuous vectors<br/>vector-field loss]
    FM_AE --> FM_OUT[Action chunk]
  end
  subgraph UD[Unified Diffusion - 2026]
    UD_VLM[VLM Backbone<br/>SAME transformer] --> UD_OUT[Action tokens<br/>cross-entropy<br/>joint discrete denoising]
  end
  subgraph HY[Hybrid AR + Diffusion - 2026]
    HY_VLM[VLM Backbone] --> HY_AR[AR head]
    HY_VLM --> HY_DD[Diffusion head]
    HY_AR --> HY_OUT[Action chunk]
    HY_DD --> HY_OUT
  end
```

**Confirmed at ICLR 2026:**
- [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]] — *Vision-Language-Action Model via Joint Discrete Denoising Diffusion Process*
- [[HybridVLA|ICLR-2026-HybridVLA]] — *Collaborative Diffusion and Autoregression in a Unified VLA*
- [[OneTwoVLA|ICLR-2026-OneTwoVLA]] — *Unified VLA with Adaptive Reasoning* (S2/S1 switching inside one model)
- [[Reflective DDVLA|ICLR-2026-Reflective-DDVLA]] — *Discrete Diffusion for Reflective VLA in Autonomous Driving* (the only "discrete-diffusion VLA" at ICLR 2026 — autonomous-driving variant)

### 1.2 Action tokenizers · efficiency · quantization

- [[FASTER|ICLR-2026-FASTER]] — *FASTer: Powerful and Efficient AR VLAs with Learnable Action Tokenizer and Block-wise Decoding*
- [[AutoQVLA|ICLR-2026-AutoQVLA]] — *QVLA: Not All Channels Are Equal in VLA Quantization*
- [[Action-aware Dynamic Pruning|ICLR-2026-Action-Aware-Pruning]] — phase-adaptive token pruning, 1.35× on OpenVLA-OFT
- [[SP-VLA|ICLR-2026-SP-VLA]] — joint model scheduling + token pruning, 1.5×/2.4× speedup
- [[Verifier-free Test-Time Sampling|ICLR-2026-Verifier-Free-Sampling]] — MG-Select via KL-to-masked-reference
- [[Block-wise Adaptive Caching for Accelerating Diffusion Policy|ICLR-2026-Block-Caching]]
- [[Real-Time Robot Execution with Masked Action Chunking|ICLR-2026-Masked-Action-Chunking]]

### 1.3 Memory · MoE · Cross-embodiment

- [[HAMLET|ICLR-2026-HAMLET]] — *Switch Your VLA into a History-Aware Policy*
- [[MemoryVLA|ICLR-2026-MemoryVLA]] — *Perceptual-Cognitive Memory in VLA for Robotic Manipulation*
- [[X-VLA|ICLR-2026-X-VLA]] — *Soft-Prompted Transformer as Scalable Cross-Embodiment VLA*
- [[UniVLA|ICLR-2026-UniVLA]] — *Unified Vision-Language-Action Model*
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] — *Unified Latent VLA for Whole-body Loco-manipulation Control*
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] — *Fine-Tuning Video Models for Visuomotor Control*
- [[VLM4VLA|ICLR-2026-VLM4VLA]] — *Revisiting Vision-Language-Models in VLA*
- [[Vlaser|ICLR-2026-Vlaser]] — *VLA with Synergistic Embodied Reasoning* (Vlaser-6M reasoning corpus)
- [[villa-X|ICLR-2026-villa-X]] — *Enhancing Latent Action Modeling in VLA* (Vision-Language-Latent-Action)
- [[MetaVLA|ICLR-2026-MetaVLA]] — *Unified Meta Co-Training for Efficient Embodied Adaptation*
- [[PixelVLA|ICLR-2026-PixelVLA]] — *Advancing Pixel-level Understanding in VLA*
- [[TwinVLA|ICLR-2026-TwinVLA]] — *Twin Single-Arm VLAs for Bimanual Manipulation*
- [[VER|ICLR-2026-VER]] — *Vision Expert Transformer for Robot Learning via Foundation Distillation*
- [[Abstracting Robot Manipulation Skills via Mixture-of-Experts Diffusion Policies|ICLR-2026-MoE-Diffusion-Skills]]

---

## 2. VLA Data & Benchmarks

| Dataset / Benchmark | Size | Modality | Purpose |
|---|---|---|---|
| [[EgoDex\|ICLR-2026-EgoDex]] (Apple) | 829 h, 194 tasks | Egocentric video + 3D hand/finger tracking | Dexterous pretraining from human video |
| [[RoboCasa365\|ICLR-2026-RoboCasa365]] | 365 tasks, 2.5k kitchens, ~2,200 h | Sim teleop + synthetic demos | Generalist robot training & lifelong-learning benchmarks |
| Embodied-Points-200K ([[Embodied-R1\|ICLR-2026-Embodied-R1]]) | 200k annotations | Pointing / trace supervision | Embodied reasoning & spatial grounding |
| VLA-IT 650K ([[InstructVLA\|ICLR-2026-InstructVLA]]) | 650k QA / instruction pairs | VLA instruction tuning | Preserve language while teaching manipulation |
| [[RoboArena ∞\|ICLR-2026-RoboArena]] | unbounded | Real-to-sim translation | Auto-generated benchmarks |
| [[WorldGym\|ICLR-2026-WorldGym]] | — | Action-conditioned video world model | Closed-loop policy evaluation |
| [[DataMIL\|ICLR-2026-DataMIL]] | — | Datamodel-based selection | Curating imitation data |
| [[Seeing Across Views\|ICLR-2026-Seeing-Across-Views]] | 1.7k QA, 8 subtasks | Multi-view spatial reasoning | Benchmarks 3D understanding gap of VLMs |
| [[REI-Bench\|ICLR-2026-REI-Bench]] | 36.9% degradation finding | Vague human instructions | Tests embodied agents' instruction handling |
| *Memory, Benchmark & Robots* | — | Long-horizon RL | Memory-required complex tasks |
| *AutoBio* | — | Digital biology lab | Robotic automation in scientific workflows |
| *ArtVIP* | — | Articulated digital assets | Visual / interaction / physical realism |
| *ManipEvalAgent* | — | LLM-judged eval | Promptable evaluation of manipulation policies |

---

## 3. Training Approaches

- **Avoid catastrophic forgetting:** [[Actions as Language|ICLR-2026-Actions-as-Language]], [[InstructVLA|ICLR-2026-InstructVLA]]
- **Embodied chain-of-thought (ECoT) — train-time CoT:** [[Hybrid Training|ICLR-2026-Hybrid-Training]] (CoT helps as a *training-time* signal, not at inference), [[Embodied-R1|ICLR-2026-Embodied-R1]] (point/trace supervision)
- **Compositional / test-time:** [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]] (distribution-level composition of diffusion / flow policies at test time)
- **Reasoning-augmented backbones:** [[Vlaser|ICLR-2026-Vlaser]], [[OneTwoVLA|ICLR-2026-OneTwoVLA]], [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]], [[OmniEVA|ICLR-2026-OmniEVA]], [[Self-Refining VLM (ARMOR)|ICLR-2026-Self-Refining-VLM]]
- **Auto-generated supervision:** [[VLMgineer|ICLR-2026-VLMgineer]] (VLMs as robotic toolsmiths), [[Self-Improving Loops for Visual Robotic Planning|ICLR-2026-Self-Improving-Loops]], [[Policy Contrastive Decoding for Robotic Foundation Models|ICLR-2026-Policy-Contrastive-Decoding]], [[DataMIL|ICLR-2026-DataMIL]] (datamodel-based imitation-data selection)
- **Architectural / representation:** [[Cortical Policy|ICLR-2026-Cortical-Policy]] (dual-stream view transformer), [[RoboInter|ICLR-2026-RoboInter]] (intermediate representation suite)

---

## 4. Spatial Grounding & 3D

A new ICLR 2026 cluster — explicitly using 3D / spatial signals to improve VLA action grounding:

- [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] — *Implicit Spatial Representation Alignment for VLA*
- [[Spatially Guided Training|ICLR-2026-Spatially-Guided]] — SP-VLA two-stage spatial pretraining (SimplerEnv 66 → 84%)
- [[From Spatial to Actions (FALCON)|ICLR-2026-Spatial-to-Actions]] — 3D tokens injected at the action head
- [[Seeing Across Views|ICLR-2026-Seeing-Across-Views]] — MV-RoboBench (1.7k QA, 8 subtasks)
- [[PA3FF|ICLR-2026-PA3FF]] — Part-aware dense 3D feature field + Part-Aware Diffusion Policy
- [[EquAct|ICLR-2026-EquAct]] — SE(3)-equivariant multi-task transformer + iFiLM language conditioning
- [[Generalizable Coarse-to-Fine Robot Manipulation via Language-Aligned 3D Keypoints|ICLR-2026-Coarse-To-Fine-Keypoints]]
- [[Towards Physically Executable 3D Gaussian for Embodied Navigation|ICLR-2026-Executable-3DGS-Nav]]

---

## 5. Robustness · Efficiency · Adaptation

- [[On Robustness of VLA|ICLR-2026-VLA-Robustness]] — RobustVLA, 17 perturbations / 4 modalities, +12.6% on π₀
- [[Robust Fine-tuning via Parameter Merging|ICLR-2026-Robust-Param-Merging]] — pretrained ↔ finetuned weight interpolation
- [[Align-Then-Steer|ICLR-2026-Align-Then-Steer]] — VAE-aligned latents, +9.8% sim / +32% real cross-embodiment
- [[When would Vision-Proprioception Policies Fail in Robotic Manipulation?|ICLR-2026-VP-Fail]]
- [[Demystifying Robot Diffusion Policies: Action Memorization and a Simple Lookup Table Alternative|ICLR-2026-Demystifying-DP]]
- [[Cross-Embodiment Offline Reinforcement Learning for Heterogeneous Robot Datasets|ICLR-2026-CrossEmb-Offline-RL]]
- [[Disentangled Robot Learning via Separate Forward and Inverse Dynamics Pretraining|ICLR-2026-Disentangled-FwdInv]]
- [[Scaling up Memory for Robotic Control via Experience Retrieval|ICLR-2026-Memory-Experience-Retrieval]]
- [[RoboMD: Uncovering Robot Vulnerabilities through Semantic Potential Fields|ICLR-2026-RoboMD]]
- [[Remotely Detectable Robot Policy Watermarking|ICLR-2026-Policy-Watermarking]]

---

## 6. Dexterous · Bimanual · Humanoid

The "data + RL" era of dexterity matures. Same recipes used for tabletop generalists now apply to dexterous hands:

**Dexterous (single-hand / both hands):**
- [[EgoDex|ICLR-2026-EgoDex]] — 829h ego-video for dex pretraining
- [[UniHM|ICLR-2026-UniHM]] — *Unified Dexterous Hand Manipulation with VLM*
- [[DexNDM|ICLR-2026-DexNDM]] — sim-to-real for in-hand rotation via joint-wise neural dynamics
- [[RFS|ICLR-2026-RFS]] — *RL with Residual Flow Steering for Dexterous Manipulation*
- [[DemoGrasp|ICLR-2026-DemoGrasp]] — Universal dexterous grasping from a single demonstration
- [[DexMove|ICLR-2026-DexMove]] — Tactile-Guided Non-Prehensile Manipulation
- [[D-REX|ICLR-2026-D-REX]] — Differentiable Real-to-Sim-to-Real Engine
- [[Emergent Dexterity Via Diverse Resets and Large-Scale RL|ICLR-2026-Emergent-Dexterity]]
- [[House Of Dextra: Cross-Embodied Co-Design for Dexterous Hands|ICLR-2026-House-Of-Dextra]]

**Bimanual / mobile manipulation:**
- [[VLBiMan|ICLR-2026-VLBiMan]] — Vision-Language Anchored Bimanual from one-shot demos
- [[MoMaGen|ICLR-2026-MoMaGen]] — Bimanual mobile manipulation demos under constraints
- [[TwinVLA|ICLR-2026-TwinVLA]] — Bimanual VLA from two single-arm VLAs
- [[RoboPARA: Dual-Arm Planning with Parallel Allocation|ICLR-2026-RoboPARA]]

**Humanoid · whole-body · locomanipulation:**
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] — unified-latent VLA for whole-body loco-manip
- [[BFM-Zero|ICLR-2026-BFM-Zero]] — Promptable Behavioral Foundation Model for Humanoid Control via Unsupervised RL
- [[HWC-Loco|ICLR-2026-HWC-Loco]] — Hierarchical Whole-Body Control for Robust Humanoid Locomotion
- [[From Language to Locomotion|ICLR-2026-Lang-To-Loco]] — Retargeting-free Humanoid Control via Motion Latent Guidance
- [[Towards Bridging the Gap between Large-Scale Pretraining and Efficient Finetuning for Humanoid Control|ICLR-2026-Pretrain-Finetune-Humanoid]]
- [[Hierarchical Value-Decomposed Offline RL for Whole-Body Control|ICLR-2026-HVD-Offline-RL]]

**Tactile sensing:**
- *AnyTouch 2: General Optical Tactile Representation Learning For Dynamic Tactile Perception*
- *SpikePingpong: Spike Vision-based Fast-Slow Pingpong Robot System*

---

## 7. Reinforcement Learning for VLA

See the cross-venue **[[RL topic landing|RL]]** for a comparative overview of all recipes.

| Method | Key trick | Headline result |
|---|---|---|
| [[PLD\|ICLR-2026-PLD]] | Self-Improving VLA via residual RL on frozen VLA, then distill | **~99% LIBERO; +50% SimplerEnv; 100% real Franka & YAM** |
| [[Stage-Aware RL\|ICLR-2026-Stage-Aware-RL]] (SARM) | Stage-aware reward modeling for long-horizon manipulation | Stable RL where sparse-reward fails |
| [[VITA\|ICLR-2026-VITA]] | VLM as zero-shot reward model via test-time adaptation | No hand-engineered rewards |
| [[SimpleVLA-RL\|ICLR-2026-SimpleVLA-RL]] | Scalable open-source RL framework for VLA (built on veRL) | SOTA LIBERO; **beats π0 on RoboTwin 1.0 & 2.0**; discovers the "pushcut" phenomenon |
| [[Flow Matching Policy Gradients\|ICLR-2026-Flow-Matching-PG]] (FPO) | Policy gradient for flow-matching policies | RL recipe for flow-matching VLAs |
| [[Translating Flow to Policy\|ICLR-2026-Flow-To-Policy]] (HinFlow) | Hindsight online imitation for flow models | >2× improvement on flow-policy adaptation |
| [[Guided Flow Policy\|ICLR-2026-Guided-Flow-Policy]] | Offline RL with high-value flow guidance | Sample-efficient offline RL across 144 tasks |
| [[Cross-Embodiment Offline RL for Heterogeneous Robot Datasets\|ICLR-2026-CrossEmb-Offline-RL]] | Multi-embodiment offline RL | Heterogeneous-data RL |
| [[What Matters for Batch Online Reinforcement Learning in Robotics?\|ICLR-2026-Batch-Online-RL]] | Empirical study | Batch online RL recipe analysis |
| [[When a Robot is More Capable than a Human: Learning from Constrained Demonstrators\|ICLR-2026-Constrained-Demonstrators]] | Demo correction beyond demonstrator limits | Recovers from sub-optimal demos |

**Companion (PI technical reports — not at ICLR 2026):** [[π*0.6 + RECAP|PI-RECAP]] (positive/negative outcome conditioning for flow-matching), [[RL Tokens (RLT)|ICLR-2026-RL-Tokens]] (compact RL-token interface, 3× contact-rich speedup).

---

## 8. World Models & Video for Actions

A new ICLR 2026 cluster building on Cosmos / DreamGen / Vid2World:

- [[WMPO|ICLR-2026-WMPO]] — *World Model-based Policy Optimization for VLA*
- [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] — *Unified World Foundation Platform for Robotic Manipulation*
- [[Vid2World|ICLR-2026-Vid2World]] — *Crafting Video Diffusion Models to Interactive World Models*
- [[ViPRA|ICLR-2026-ViPRA]] — *Video Prediction for Robot Actions* (+16% SIMPLER, +13% real, 22 Hz)
- [[Geometry-aware 4D Video Generation|ICLR-2026-Geometry-4D-Video]] — 4D video gen for manipulation
- [[Sim2Real VLA|ICLR-2026-Sim2Real-VLA]] — zero-shot synthesized-skills transfer
- [[Ctrl-World|ICLR-2026-Ctrl-World]] — *Controllable Generative World Model for Robot Manipulation*
- [[Robotic Manipulation by Imitating Generated Videos Without Physical Demonstrations|ICLR-2026-Imitating-Generated-Videos]]
- [[Sparse Imagination for Efficient Visual World Model Planning|ICLR-2026-Sparse-Imagination]]
- [[Test-Time Mixture of World Models for Embodied Agents in Dynamic Environments|ICLR-2026-TT-MoWM]]

---

## 9. Trends & Key Findings

1. **Diffusion is no longer a single trend — it forks:** unified discrete denoising (Unified Diffusion VLA), AR + diffusion hybrids (HybridVLA), reflective autonomous-driving discrete diffusion. The "DDVLA-for-manipulation" thread that drove 2025 buzz is dominantly NeurIPS 2025 / arXiv-only at ICLR 2026 — see [[Review-Discrete-Diffusion-VLA]] for the long-form analysis.
2. **Spatial / 3D grounding emerges as a first-class lever** — at least 8 papers explicitly use 3D / spatial-foundation priors to improve action prediction (Spatial Forcing, Spatially Guided Training, From Spatial to Actions, PA3FF, EquAct, …). This is the year 3D-VLA stops being niche.
3. **Reasoning is no longer optional**; ECoT / point / trace tokens are table stakes (Embodied-R1, Hybrid Training, Vlaser, OneTwoVLA, From Seeing to Doing, OmniEVA).
4. **RL fine-tuning closes the gap to saturation** — LIBERO is no longer the hard part. PLD ~99%, SARM stage-aware, SimpleVLA-RL beats π0, Flow Matching Policy Gradients enables RL on flow-matching policies.
5. **Robustness becomes measurable** — *On Robustness of VLA*, *Robust Fine-tuning via Parameter Merging*, *When would Vision-Proprioception Policies Fail*, *Cross-Embodiment Offline RL* all explicitly measure failure modes.
6. **Cross-embodiment scaling** is solved at the tokenizer / prompt level (X-VLA, UniVLA), not the backbone.
7. **Data scaling** shifts from teleop to human video and synthetic generation (EgoDex, RoboCasa365, *Robotic Manipulation by Imitating Generated Videos*).
8. **Dexterity** enters the data + RL era — same recipe as tabletop manipulation (DexNDM, RFS, UniHM, DemoGrasp, DexMove, D-REX, Emergent Dexterity).
9. **Surprise:** [[VLM4VLA|ICLR-2026-VLM4VLA]] — VLM benchmark scores have near-zero correlation with manipulation success.
10. **Evaluation matures** beyond LIBERO via [[RoboArena ∞|ICLR-2026-RoboArena]], [[WorldGym|ICLR-2026-WorldGym]], *Seeing Across Views*, *REI-Bench*, *ManipEvalAgent*.
11. **Efficiency becomes a category, not a side note** — 7+ papers on pruning / quantization / caching / verifier-free sampling (AutoQVLA / SP-VLA / Block-wise Caching / Verifier-free / Action-aware Pruning / Masked Action Chunking / FASTER).

---

## 10. Reading List

| Category | Must-read at ICLR 2026 |
|---|---|
| VLA architecture | [[Unified Diffusion VLA\|ICLR-2026-Unified-Diffusion-VLA]], [[FASTER\|ICLR-2026-FASTER]], [[X-VLA\|ICLR-2026-X-VLA]], [[HAMLET\|ICLR-2026-HAMLET]], [[MemoryVLA\|ICLR-2026-MemoryVLA]], [[VLM4VLA\|ICLR-2026-VLM4VLA]], [[HybridVLA\|ICLR-2026-HybridVLA]], [[OneTwoVLA\|ICLR-2026-OneTwoVLA]], [[Vlaser\|ICLR-2026-Vlaser]], [[villa-X\|ICLR-2026-villa-X]], [[MetaVLA\|ICLR-2026-MetaVLA]] |
| Spatial / 3D grounding | [[Spatial Forcing\|ICLR-2026-Spatial-Forcing]], [[Spatially Guided Training\|ICLR-2026-Spatially-Guided]], [[From Spatial to Actions\|ICLR-2026-Spatial-to-Actions]], [[EquAct\|ICLR-2026-EquAct]], [[PA3FF\|ICLR-2026-PA3FF]] |
| Data & benchmarks | [[EgoDex\|ICLR-2026-EgoDex]], [[RoboCasa365\|ICLR-2026-RoboCasa365]], [[RoboArena ∞\|ICLR-2026-RoboArena]], [[WorldGym\|ICLR-2026-WorldGym]], [[Seeing Across Views\|ICLR-2026-Seeing-Across-Views]], [[REI-Bench\|ICLR-2026-REI-Bench]] |
| Training approach | [[Actions as Language\|ICLR-2026-Actions-as-Language]], [[InstructVLA\|ICLR-2026-InstructVLA]], [[Hybrid Training\|ICLR-2026-Hybrid-Training]], [[Compose Your Policies\|ICLR-2026-Compose-Your-Policies]], [[Embodied-R1\|ICLR-2026-Embodied-R1]] |
| Robustness & efficiency | [[AutoQVLA\|ICLR-2026-AutoQVLA]] (QVLA), [[VLA-Robustness\|ICLR-2026-VLA-Robustness]], [[Robust-Param-Merging\|ICLR-2026-Robust-Param-Merging]], [[SP-VLA\|ICLR-2026-SP-VLA]], [[Verifier-Free-Sampling\|ICLR-2026-Verifier-Free-Sampling]], [[Action-aware Dynamic Pruning\|ICLR-2026-Action-Aware-Pruning]] |
| Dexterous · bimanual · humanoid | [[DexNDM\|ICLR-2026-DexNDM]], [[UniHM\|ICLR-2026-UniHM]], [[RFS\|ICLR-2026-RFS]], [[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]], [[VLBiMan\|ICLR-2026-VLBiMan]], [[MoMaGen\|ICLR-2026-MoMaGen]], [[BFM-Zero\|ICLR-2026-BFM-Zero]], [[DemoGrasp\|ICLR-2026-DemoGrasp]], [[DexMove\|ICLR-2026-DexMove]] |
| RL for VLA | [[PLD\|ICLR-2026-PLD]], [[Stage-Aware RL\|ICLR-2026-Stage-Aware-RL]], [[VITA\|ICLR-2026-VITA]], [[SimpleVLA-RL\|ICLR-2026-SimpleVLA-RL]], [[Flow Matching Policy Gradients\|ICLR-2026-Flow-Matching-PG]] |
| World models for actions | [[Ctrl-World\|ICLR-2026-Ctrl-World]], [[WMPO\|ICLR-2026-WMPO]], [[Genie Envisioner\|ICLR-2026-Genie-Envisioner]], [[Vid2World\|ICLR-2026-Vid2World]], [[ViPRA\|ICLR-2026-ViPRA]], [[Geometry-aware 4D Video Generation\|ICLR-2026-Geometry-4D-Video]] |

---

## Sources

- [ICLR 2026 Virtual Site](https://iclr.cc/virtual/2026/papers.html) — official accepted-paper list (5,691 papers; the JSON data file at `/static/virtual/data/iclr-2026-orals-posters.json` is the authoritative source for this rebuild)
- [OpenReview ICLR 2026 Conference](https://openreview.net/group?id=ICLR.cc/2026/Conference)
- Moritz Reuss, [State of VLA Research at ICLR 2026](https://mbreuss.github.io/blog_post_iclr_26_vla.html)
- [Embodied-AI-Paper-TopConf](https://github.com/Songwxuan/Embodied-AI-Paper-TopConf)
- [PLD project page](https://wenlixiao.com/self-improve-VLA-PLD)
- [RoboCasa365](https://robocasa.ai/)
- [EgoDex (Apple ML Research)](https://machinelearning.apple.com/research/egodex)

← Back to [[ICLR-2026]] · [[Home]]
