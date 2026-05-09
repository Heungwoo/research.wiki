# ICLR 2026 — VLA & Manipulation Survey

> Compiled April 2026 · **Rebuilt May 2026** against the official accepted-paper list at <https://iclr.cc/virtual/2026/papers.html> (5,691 accepted; ~211 VLA / robot-manipulation related).

## TL;DR

ICLR 2026 accepted **5,691 papers (5,244 posters + 447 orals; ≈ 32% acceptance)**. By keyword filter on the official list, **~211 papers** are VLA / robot-manipulation / embodied-AI / dexterous / humanoid / navigation related — the largest VLA cohort in ICLR history. Five threads stand out:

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

The current production reference is **[[π0.6|ICLR-2026-pi06]]** (Physical Intelligence, Nov 2025): hierarchical VLA, Gemma3-4B backbone, ~860M flow-matching action expert, 5 denoising steps, 63 ms / chunk on H100. Successor **[[π*0.6 + RECAP|ICLR-2026-RECAP]]** adds RL-from-experience via positive/negative outcome conditioning. **[[π0.7|ICLR-2026-pi07]]** (Apr 2026) adds steerable multi-modal prompting.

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
- *HybridVLA: Collaborative Diffusion and Autoregression in a Unified VLA*
- *OneTwoVLA: A Unified VLA with Adaptive Reasoning*
- *Discrete Diffusion for Reflective VLA in Autonomous Driving* (the only "discrete-diffusion VLA" at ICLR 2026 — autonomous-driving variant)

### 1.2 Action tokenizers · efficiency · quantization

- [[FASTER|ICLR-2026-FASTER]] — *FASTer: Powerful and Efficient AR VLAs with Learnable Action Tokenizer and Block-wise Decoding*
- [[AutoQVLA|ICLR-2026-AutoQVLA]] — *QVLA: Not All Channels Are Equal in VLA Quantization*
- *Action-aware Dynamic Pruning for Efficient VLA Manipulation*
- *SP-VLA: Joint Model Scheduling and Token Pruning for VLA Acceleration*
- *Block-wise Adaptive Caching for Accelerating Diffusion Policy*
- *Real-Time Robot Execution with Masked Action Chunking*
- *Verifier-free Test-Time Sampling for VLA*

### 1.3 Memory · MoE · Cross-embodiment

- [[HAMLET|ICLR-2026-HAMLET]] — *Switch Your VLA into a History-Aware Policy*
- [[MemoryVLA|ICLR-2026-MemoryVLA]] — *Perceptual-Cognitive Memory in VLA for Robotic Manipulation*
- [[X-VLA|ICLR-2026-X-VLA]] — *Soft-Prompted Transformer as Scalable Cross-Embodiment VLA*
- [[UniVLA|ICLR-2026-UniVLA]] — *Unified Vision-Language-Action Model*
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] — *Unified Latent VLA for Whole-body Loco-manipulation Control*
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] — *Fine-Tuning Video Models for Visuomotor Control*
- [[VLM4VLA|ICLR-2026-VLM4VLA]] — *Revisiting Vision-Language-Models in VLA*
- *Vlaser: VLA with Synergistic Embodied Reasoning*
- *villa-X: Enhancing Latent Action Modeling in VLA*
- *MetaVLA: Unified Meta Co-Training for Efficient Embodied Adaptation*
- *PixelVLA: Advancing Pixel-level Understanding in VLA*
- *TwinVLA: Data-Efficient Bimanual Manipulation with Twin Single-Arm VLA*
- *VER: Vision Expert Transformer for Robot Learning via Foundation Distillation*
- *Abstracting Robot Manipulation Skills via Mixture-of-Experts Diffusion Policies*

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
| *DataMIL* | — | Datamodel-based selection | Curating imitation data |
| *Seeing Across Views* | — | Multi-view spatial reasoning | Benchmarks 3D understanding gap of VLMs |
| *REI-Bench* | — | Vague human instructions | Tests embodied agents' instruction handling |
| *Memory, Benchmark & Robots* | — | Long-horizon RL | Memory-required complex tasks |
| *AutoBio* | — | Digital biology lab | Robotic automation in scientific workflows |
| *ArtVIP* | — | Articulated digital assets | Visual / interaction / physical realism |
| *ManipEvalAgent* | — | LLM-judged eval | Promptable evaluation of manipulation policies |

---

## 3. Training Approaches

- **Avoid catastrophic forgetting:** [[Actions as Language|ICLR-2026-Actions-as-Language]], [[InstructVLA|ICLR-2026-InstructVLA]]
- **Embodied chain-of-thought (ECoT) — train-time CoT:** [[Hybrid Training|ICLR-2026-Hybrid-Training]] (CoT helps as a *training-time* signal, not at inference), [[Embodied-R1|ICLR-2026-Embodied-R1]] (point/trace supervision)
- **Compositional / test-time:** [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]] (distribution-level composition of diffusion / flow policies at test time)
- **Reasoning-augmented backbones:** *Vlaser*, *OneTwoVLA*, *From Seeing to Doing*, *OmniEVA*, *Self-Refining VLM for Robotic Failure Detection*
- **Auto-generated supervision:** *VLMgineer* (VLMs as robotic toolsmiths), *Self-Improving Loops for Visual Robotic Planning*, *Policy Contrastive Decoding for Robotic Foundation Models*

---

## 4. Spatial Grounding & 3D

A new ICLR 2026 cluster — explicitly using 3D / spatial signals to improve VLA action grounding:

- *Spatial Forcing: Implicit Spatial Representation Alignment for VLA*
- *Spatially Guided Training for VLA*
- *From Spatial to Actions: Grounding VLA in Spatial Foundation Priors*
- *Seeing Across Views: Benchmarking Spatial Reasoning of VLMs in Robotic Scenes*
- *PA3FF: Learning Part-Aware Dense 3D Feature Field for Generalizable Articulated Object Manipulation*
- *Generalizable Coarse-to-Fine Robot Manipulation via Language-Aligned 3D Keypoints*
- *Towards Physically Executable 3D Gaussian for Embodied Navigation*
- *EquAct: SE(3)-Equivariant Multi-Task Transformer for 3D Robotic Manipulation*

---

## 5. Robustness · Efficiency · Adaptation

- *On Robustness of VLA against Multi-Modal Perturbations* — the empirical robustness baseline
- *Robust Fine-tuning of VLA Robot Policies via Parameter Merging*
- *Align-Then-stEer: Adapting VLA Models through Unified Latent Guidance*
- *When would Vision-Proprioception Policies Fail in Robotic Manipulation?*
- *Demystifying Robot Diffusion Policies: Action Memorization and a Simple Lookup Table Alternative*
- *Cross-Embodiment Offline Reinforcement Learning for Heterogeneous Robot Datasets*
- *Disentangled Robot Learning via Separate Forward and Inverse Dynamics Pretraining*
- *Scaling up Memory for Robotic Control via Experience Retrieval*
- *RoboMD: Uncovering Robot Vulnerabilities through Semantic Potential Fields*
- *Remotely Detectable Robot Policy Watermarking* (security)

---

## 6. Dexterous · Bimanual · Humanoid

The "data + RL" era of dexterity matures. Same recipes used for tabletop generalists now apply to dexterous hands:

**Dexterous (single-hand / both hands):**
- [[EgoDex|ICLR-2026-EgoDex]] — 829h ego-video for dex pretraining
- [[UniHM|ICLR-2026-UniHM]] — *Unified Dexterous Hand Manipulation with VLM*
- [[DexNDM|ICLR-2026-DexNDM]] — sim-to-real for in-hand rotation via joint-wise neural dynamics
- [[RFS|ICLR-2026-RFS]] — *RL with Residual Flow Steering for Dexterous Manipulation*
- *DemoGrasp: Universal Dexterous Grasping from a Single Demonstration*
- *DexMove: Tactile-Guided Non-Prehensile Manipulation with Dexterous Hands*
- *D-REX: Differentiable Real-to-Sim-to-Real Engine for Dexterous Grasping*
- *Emergent Dexterity Via Diverse Resets and Large-Scale RL*
- *House Of Dextra: Cross-Embodied Co-Design for Dexterous Hands*

**Bimanual / mobile manipulation:**
- *VLBiMan: Vision-Language Anchored Bimanual Manipulation*
- *MoMaGen: Bimanual Mobile Manipulation Demos under Constraints*
- *RoboPARA: Dual-Arm Planning with Parallel Allocation*
- *TwinVLA: Bimanual VLA from Two Single-Arm VLAs*

**Humanoid · whole-body · locomanipulation:**
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] — unified-latent VLA for whole-body loco-manip
- *BFM-Zero: Promptable Behavioral Foundation Model for Humanoid Control via Unsupervised RL*
- *Towards Bridging the Gap between Large-Scale Pretraining and Efficient Finetuning for Humanoid Control*
- *HWC-Loco: Hierarchical Whole-Body Control for Robust Humanoid Locomotion*
- *From Language to Locomotion: Retargeting-free Humanoid Control via Motion Latent Guidance*
- *Hierarchical Value-Decomposed Offline RL for Whole-Body Control*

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
| *Flow Matching Policy Gradients* | Policy gradient for flow-matching policies | RL recipe for flow-matching VLAs |
| *Translating Flow to Policy via Hindsight Online Imitation* | Hindsight online imitation for flow models | Flow-policy adaptation |
| *Guided Flow Policy: Learning from High-Value Actions in Offline RL* | Offline RL with high-value flow guidance | Sample-efficient offline RL |
| *Cross-Embodiment Offline RL for Heterogeneous Robot Datasets* | Multi-embodiment offline RL | Heterogeneous-data RL |
| *What Matters for Batch Online Reinforcement Learning in Robotics?* | Empirical study | Batch online RL recipe analysis |
| *When a Robot is More Capable than a Human: Learning from Constrained Demonstrators* | Demo correction beyond demonstrator limits | Recovers from sub-optimal demos |

**Companion (PI technical reports — not at ICLR 2026):** [[π*0.6 + RECAP|ICLR-2026-RECAP]] (positive/negative outcome conditioning for flow-matching), [[RL Tokens (RLT)|ICLR-2026-RL-Tokens]] (compact RL-token interface, 3× contact-rich speedup).

---

## 8. World Models & Video for Actions

A new ICLR 2026 cluster building on Cosmos / DreamGen / Vid2World:

- *WMPO: World Model-based Policy Optimization for VLA*
- *Genie Envisioner: Unified World Foundation Platform for Robotic Manipulation*
- *Vid2World: Crafting Video Diffusion Models to Interactive World Models*
- *ViPRA: Video Prediction for Robot Actions*
- *Geometry-aware 4D Video Generation for Robot Manipulation*
- *Robotic Manipulation by Imitating Generated Videos Without Physical Demonstrations*
- *Sim2Real VLA: Zero-Shot Generalization of Synthesized Skills to Realistic Manipulation*
- *Sparse Imagination for Efficient Visual World Model Planning*
- *Test-Time Mixture of World Models for Embodied Agents in Dynamic Environments*
- [[Ctrl-World|ICLR-2026-Ctrl-World]] — *Controllable Generative World Model for Robot Manipulation*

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
| VLA architecture | [[Unified Diffusion VLA\|ICLR-2026-Unified-Diffusion-VLA]], [[FASTER\|ICLR-2026-FASTER]], [[X-VLA\|ICLR-2026-X-VLA]], [[HAMLET\|ICLR-2026-HAMLET]], [[MemoryVLA\|ICLR-2026-MemoryVLA]], [[VLM4VLA\|ICLR-2026-VLM4VLA]], *HybridVLA*, *OneTwoVLA*, *Vlaser*, *villa-X*, *MetaVLA* |
| Spatial / 3D grounding | *Spatial Forcing*, *Spatially Guided Training*, *From Spatial to Actions*, *EquAct*, *PA3FF* |
| Data & benchmarks | [[EgoDex\|ICLR-2026-EgoDex]], [[RoboCasa365\|ICLR-2026-RoboCasa365]], [[RoboArena ∞\|ICLR-2026-RoboArena]], [[WorldGym\|ICLR-2026-WorldGym]], *Seeing Across Views*, *REI-Bench* |
| Training approach | [[Actions as Language\|ICLR-2026-Actions-as-Language]], [[InstructVLA\|ICLR-2026-InstructVLA]], [[Hybrid Training\|ICLR-2026-Hybrid-Training]], [[Compose Your Policies\|ICLR-2026-Compose-Your-Policies]], [[Embodied-R1\|ICLR-2026-Embodied-R1]] |
| Robustness & efficiency | [[AutoQVLA\|ICLR-2026-AutoQVLA]] (QVLA), *On Robustness of VLA*, *Robust Fine-tuning via Parameter Merging*, *SP-VLA*, *Verifier-free Test-Time Sampling*, *Action-aware Dynamic Pruning* |
| Dexterous · bimanual · humanoid | [[DexNDM\|ICLR-2026-DexNDM]], [[UniHM\|ICLR-2026-UniHM]], [[RFS\|ICLR-2026-RFS]], [[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]], *VLBiMan*, *MoMaGen*, *BFM-Zero*, *DemoGrasp*, *DexMove* |
| RL for VLA | [[PLD\|ICLR-2026-PLD]], [[Stage-Aware RL\|ICLR-2026-Stage-Aware-RL]], [[VITA\|ICLR-2026-VITA]], [[SimpleVLA-RL\|ICLR-2026-SimpleVLA-RL]], *Flow Matching Policy Gradients* |
| World models for actions | [[Ctrl-World\|ICLR-2026-Ctrl-World]], *WMPO*, *Genie Envisioner*, *Vid2World*, *ViPRA*, *Geometry-aware 4D Video Generation* |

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
