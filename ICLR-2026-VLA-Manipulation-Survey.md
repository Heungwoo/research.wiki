# ICLR 2026 — VLA & Manipulation Survey

> Compiled April 2026 · Focus: VLA architecture, data, training, dexterous manipulation, RL for VLA.

## TL;DR

ICLR 2026 received ~164 VLA submissions. Five threads stand out:

1. **Discrete-diffusion action decoders** emerge as a structurally distinct alternative to the flow-matching action experts that already dominate production (π0.6).
2. **Reasoning-augmented VLAs** (ECoT, point/trace tokens) become standard for generalization.
3. **Reinforcement fine-tuning** (residual RL, world-model RFT, stage-aware RL, RECAP) closes the SFT gap and reaches near-saturation on LIBERO.
4. **Cross-embodiment** generalist policies scale via soft prompts, MoE, and unified vision-motion codes.
5. **Egocentric / synthetic data** (EgoDex 829 h, RoboCasa365 ~2,200 h) push pretraining beyond Open-X scale.

## Production baseline: π0.6

```mermaid
flowchart LR
  V[Vision] --> B[Gemma3-4B<br/>VLM Backbone]
  L[Language Instruction] --> B
  B --> H[High-Level<br/>Subtask Predictor]
  B --> AE[~860M Flow-Matching<br/>Action Expert]
  H --> AE
  AE -- 5 Euler steps --> A[Action Chunk<br/>~63 ms on H100]
```

The current production reference is **[[π0.6|ICLR-2026-pi06]]** (Physical Intelligence, Nov 2025): hierarchical VLA, Gemma3-4B backbone, ~860M flow-matching action expert, 5 denoising steps, 63 ms / chunk on H100. Successor **[[π*0.6 + RECAP|ICLR-2026-RECAP]]** adds RL-from-experience via positive/negative outcome conditioning, sidestepping flow matching's missing log-probabilities.

Most ICLR 2026 papers position themselves relative to this lineage.

## Section index

1. [VLA Architecture](#1-vla-architecture)
2. [VLA Data & Benchmarks](#2-vla-data--benchmarks)
3. [Training Approaches](#3-training-approaches)
4. [Dexterous Manipulation](#4-dexterous-manipulation)
5. [Reinforcement Learning for VLA](#5-reinforcement-learning-for-vla)
6. [Trends & Key Findings](#6-trends--key-findings)
7. [Reading List](#7-reading-list)

---

## 1. VLA Architecture

### 1.1 Parallel non-autoregressive action decoders

The 2025 baseline is **flow matching** (π0 / π0.5 / π0.6) — already non-AR. ICLR 2026 introduces **discrete diffusion** as a structurally distinct alternative.

```mermaid
flowchart TB
  subgraph FM[Flow Matching - baseline]
    FM_VLM[VLM Backbone] -. continuous features .-> FM_AE[Separate Action Expert<br/>continuous vectors<br/>vector-field loss<br/>fixed denoising trajectory]
    FM_AE --> FM_OUT[Action chunk]
  end
  subgraph DD[Discrete Diffusion - 2026 alternative]
    DD_VLM[VLM Backbone<br/>SAME transformer] --> DD_OUT[Action tokens<br/>cross-entropy loss<br/>adaptive order + re-masking]
  end
```

5 axes of difference:

| Axis | Flow matching | Discrete diffusion |
|---|---|---|
| Action representation | Continuous vectors | Tokenized (e.g., 256 bins, FAST/RVQ) |
| Head location | Separate expert outside backbone | Same transformer as VLM |
| Training objective | Vector-field / velocity loss | Cross-entropy (matches VLM pretraining) |
| Decoding order | Fixed denoising trajectory | Adaptive + secondary re-masking |
| VLM tooling reuse | Limited | Full (MaskGIT / dLLM tricks) |

**Papers:** [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] · [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]] · [[dVLA|ICLR-2026-dVLA]] · [[DIVA & Fast-dVLA|ICLR-2026-DIVA-Fast-dVLA]]

### 1.2 Action tokenizers & efficiency

[[FASTER|ICLR-2026-FASTER]] (RVQ + DCT loss) · [[OmniSAT|ICLR-2026-OmniSAT]] (B-Spline) · [[HyperVLA|ICLR-2026-HyperVLA]] (hypernetwork) · [[AutoQVLA|ICLR-2026-AutoQVLA]] (channel-aware quantization)

### 1.3 Memory, MoE, cross-embodiment

[[HAMLET|ICLR-2026-HAMLET]] · [[MemoryVLA|ICLR-2026-MemoryVLA]] · [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]] · [[X-VLA|ICLR-2026-X-VLA]] · [[XR-1|ICLR-2026-XR-1]] · [[UniVLA|ICLR-2026-UniVLA]] · [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] · [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] · [[VLM4VLA|ICLR-2026-VLM4VLA]]

---

## 2. VLA Data & Benchmarks

| Dataset / Benchmark | Size | Modality | Purpose |
|---|---|---|---|
| [[EgoDex|ICLR-2026-EgoDex]] (Apple) | 829 h, 194 tasks | Egocentric video + 3D hand/finger tracking | Dexterous pretraining from human video |
| [[RoboCasa365|ICLR-2026-RoboCasa365]] | 365 tasks, 2.5k kitchens, ~2,200 h | Sim teleop + synthetic demos | Generalist robot training & lifelong-learning benchmarks |
| Embodied-Points-200K ([[Embodied-R1|ICLR-2026-Embodied-R1]]) | 200k annotations | Pointing / trace supervision | Embodied reasoning & spatial grounding |
| VLA-IT 650K ([[InstructVLA|ICLR-2026-InstructVLA]]) | 650k QA / instruction pairs | VLA instruction tuning | Preserve language while teaching manipulation |
| [[RoboArena ∞|ICLR-2026-RoboArena]] | unbounded | Real-to-sim translation | Auto-generated benchmarks |
| [[WorldGym|ICLR-2026-WorldGym]] | — | Action-conditioned video world model | Closed-loop policy evaluation |

Plus [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]] — pretrain a VLA from raw in-the-wild human video, no action labels required.

---

## 3. Training Approaches

- **Avoid catastrophic forgetting:** [[Actions as Language|ICLR-2026-Actions-as-Language]], [[InstructVLA|ICLR-2026-InstructVLA]]
- **Embodied chain-of-thought (ECoT):** [[Hybrid Training|ICLR-2026-Hybrid-Training]], [[Embodied-R1|ICLR-2026-Embodied-R1]]
- **Compositional / test-time:** [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]]

---

## 4. Dexterous Manipulation

The "data + RL" era of dexterity. The same recipes used for tabletop generalist policies now apply to dexterous hands:

- Data: [[EgoDex|ICLR-2026-EgoDex]]
- Generalist controller: [[UniHM|ICLR-2026-UniHM]]
- Sim-to-real: [[DexNDM|ICLR-2026-DexNDM]]
- Residual RL: [[RFS|ICLR-2026-RFS]]
- Whole-body humanoid: [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]

---

## 5. Reinforcement Learning for VLA

See the cross-venue **[[RL topic landing|RL]]** for a comparative overview of all recipes (residual RL, world-model RFT, RL-token interface, outcome-conditioned, stage-aware, VLM-as-reward, scaling infrastructure).

| Method | Key trick | Headline result |
|---|---|---|
| [[PLD|ICLR-2026-PLD]] | Residual RL on frozen VLA, then distill | ~99% LIBERO; +50% SimplerEnv; 100% real Franka & YAM |
| [[VLA-RFT|ICLR-2026-VLA-RFT]] | RL inside a learned world model with verified rewards | Bypasses real rollouts and sim2real gap |
| [[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]] | Reach → Grasp → Transport → Place stage rewards | Stable RL where sparse-reward fails |
| [[VITA|ICLR-2026-VITA]] | VLM as zero-shot reward model via test-time adaptation | No hand-engineered rewards |
| [[π*0.6 + RECAP|ICLR-2026-RECAP]] | Positive/negative outcome conditioning (no log-probs needed) | RL for flow-matching policies |
| **🆕 [[RL Tokens (RLT)|ICLR-2026-RL-Tokens]]** | Compact "RL token" interface between frozen π0.6 and a tiny actor/critic | Up to **3× speedup** on precise contact-rich tasks, surpasses human teleop, hours not days |
| **🆕 [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]]** | Scalable open-source RL framework for VLA (built on veRL) with VLA-aware parallelization | SOTA LIBERO; **beats π0 on RoboTwin 1.0 & 2.0**; discovers the **"pushcut"** phenomenon — RL finds patterns absent from SFT data |

---

## 6. Trends & Key Findings

1. **Discrete diffusion** emerges as architecturally distinct alternative to flow matching — *not* a replacement for AR.
2. **Reasoning is no longer optional**; ECoT / point / trace tokens are table stakes.
3. **RL fine-tuning closes the gap to saturation** — LIBERO is no longer the hard part.
4. **Cross-embodiment scaling** is solved at the tokenizer / prompt level, not the backbone.
5. **Data scaling** shifts from teleop to human video and synthetic generation.
6. **Dexterity** enters the data + RL era — same recipe as tabletop manipulation.
7. **Surprise:** [[VLM4VLA|ICLR-2026-VLM4VLA]] — VLM benchmark scores have near-zero correlation with manipulation success.
8. **Evaluation matures** beyond LIBERO via [[RoboArena ∞|ICLR-2026-RoboArena]] and [[WorldGym|ICLR-2026-WorldGym]].

---

## 7. Reading List

| Category | Must-read |
|---|---|
| VLA architecture | [[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]], [[FASTER|ICLR-2026-FASTER]], [[X-VLA|ICLR-2026-X-VLA]], [[XR-1|ICLR-2026-XR-1]], [[HAMLET|ICLR-2026-HAMLET]], [[VLM4VLA|ICLR-2026-VLM4VLA]] |
| Data & benchmarks | [[EgoDex|ICLR-2026-EgoDex]], [[RoboCasa365|ICLR-2026-RoboCasa365]], [[RoboArena ∞|ICLR-2026-RoboArena]], [[WorldGym|ICLR-2026-WorldGym]] |
| Training approach | [[Actions as Language|ICLR-2026-Actions-as-Language]], [[InstructVLA|ICLR-2026-InstructVLA]], [[Hybrid Training|ICLR-2026-Hybrid-Training]], [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]] |
| Dexterous manipulation | [[EgoDex|ICLR-2026-EgoDex]], [[DexNDM|ICLR-2026-DexNDM]], [[UniHM|ICLR-2026-UniHM]], [[RFS|ICLR-2026-RFS]], [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]] |
| RL for VLA | [[PLD|ICLR-2026-PLD]], [[VLA-RFT|ICLR-2026-VLA-RFT]], [[Embodied-R1|ICLR-2026-Embodied-R1]], [[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]], [[VITA|ICLR-2026-VITA]] |

---

## Sources

- Moritz Reuss, [State of VLA Research at ICLR 2026](https://mbreuss.github.io/blog_post_iclr_26_vla.html)
- [ICLR 2026 Virtual Site](https://iclr.cc/virtual/2026/papers.html)
- [OpenReview](https://openreview.net/)
- [Embodied-AI-Paper-TopConf](https://github.com/Songwxuan/Embodied-AI-Paper-TopConf)
- [PLD project page](https://wenlixiao.com/self-improve-VLA-PLD)
- [RoboCasa365](https://robocasa.ai/)
- [EgoDex (Apple ML Research)](https://machinelearning.apple.com/research/egodex)

← Back to [[ICLR-2026]] · [[Home]]
