# NeurIPS 2025

**Neural Information Processing Systems 2025** — San Diego (primary) + Mexico City (secondary), Dec 2–7, 2025.

**Scale:** 21,575 submissions → **5,290 accepted** (24.52%). Record 61% submission increase over 2024. Two physical sites; new Journal Track + Position Paper Track.

**No VLA / manipulation paper won an outstanding-paper award this year** — the Physical-AI cluster landed in spotlights and regular posters rather than award slots.

## Surveys hosted in this wiki

- **[[VLA & Manipulation Survey (NeurIPS 2025)|NeurIPS-2025-VLA-Manipulation-Survey]]** — 33 confirmed VLA/manipulation papers, 6 categories, 6 trends, and CoRL 2025 ↔ NeurIPS 2025 ↔ ICLR 2026 lineage map.

## Spotlights relevant to VLA / manipulation

| Paper | What it is |
|---|---|
| **[[Knowledge Insulation\|NeurIPS-2025-Knowledge-Insulation]]** *(Spotlight)* | Physical Intelligence's formalization of the training recipe used in π0.5-KI → π0.6 → π0.7. Gradient-insulates the VLM from the action expert. |
| **[[SafeVLA\|NeurIPS-2025-SafeVLA]]** *(Spotlight)* | First constrained-learning safety alignment for VLAs. −83.58% safety violations, +3.85% task success. |
| **[[Latent Policy Barrier\|NeurIPS-2025-Latent-Policy-Barrier]]** *(Spotlight)* | Treats expert latent embeddings as an implicit barrier; decouples imitation from OOD recovery. |
| **[[Robo2VLM-1\|NeurIPS-2025-Robo2VLM-1]]** *(Spotlight)* | 684,710 VQA from 463 scenes / 176k real trajectories. Uses robot proprioception as non-visual ground-truth. |

## Quick paper index (by category)

### VLA architecture (backbones / action heads / CoT)
- [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] — Dynamic MoE preserving VLM pretraining
- [[DreamVLA|NeurIPS-2025-DreamVLA]] — World-knowledge-conditioned VLA (multi-modal forecasting)
- [[VLA-OS|NeurIPS-2025-VLA-OS]] — Controlled architecture ablation suite (OS-A / OS-I / OS-H)
- [[Chain-of-Action|NeurIPS-2025-Chain-of-Action]] — Backward trajectory AR from goal keyframe
- **BridgeVLA** — 2D heatmap I/O unification for 3D manipulation ([arXiv 2506.07961](https://arxiv.org/abs/2506.07961))
- **CogVLA** — Instruction-driven token sparsification, 2.5× training / 2.8× inference speedup ([arXiv 2508.21046](https://arxiv.org/abs/2508.21046))

### Dual-system (System 1 + System 2)
- [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] — Embedded (not cascaded) S1-in-S2 via shared parameters
- [[ThinkAct|NeurIPS-2025-ThinkAct]] *(NVIDIA)* — Reinforced visual latent plans

### Training / inference efficiency
- [[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]] *(Spotlight, PI)* — Gradient-insulated VLM + action expert
- [[Real-Time Chunking|NeurIPS-2025-Real-Time-Chunking]] *(PI + Berkeley)* — Async inpainting over action chunks
- **Two-Steps Diffusion Policy** via genetic denoising — 2-step diffusion competitive at 5 NFE

### RL / self-improvement for VLAs
- [[What Can RL Bring to VLA Generalization?|NeurIPS-2025-What-Can-RL-Bring]] — PPO > DPO/GRPO empirically
- [[ReinFlow|NeurIPS-2025-ReinFlow]] — Online RL fine-tuning of flow-matching policies (π0/π0.5/GR00T-N1.5)
- **Robot-R1** — R1-style RL for reasoning-grounded keypoint prediction ([arXiv 2506.00070](https://arxiv.org/abs/2506.00070))
- **APO** (Action Preference Optimization) — Binary-preference RL from human interventions ([arXiv 2506.07127](https://arxiv.org/abs/2506.07127))

### Diffusion / flow-matching policies
- **DynaGuide** (Stanford) — Dynamics-model-guided inference-time steering ([arXiv 2506.13922](https://arxiv.org/abs/2506.13922))
- **AC-DiT** (PKU) — Mobile-to-body conditioning for mobile manipulation ([arXiv 2507.01961](https://arxiv.org/abs/2507.01961))
- [[Real-Time Chunking|NeurIPS-2025-Real-Time-Chunking]]
- [[ReinFlow|NeurIPS-2025-ReinFlow]]

### World models for policy learning
- [[DreamVLA|NeurIPS-2025-DreamVLA]] — Depth / geometry / segmentation / dynamics forecasting
- [[VideoVLA|NeurIPS-2025-VideoVLA]] — Joint action chunk + future-video prediction
- **SAMPO** — Scale-wise autoregressive world model ([arXiv 2509.15536](https://arxiv.org/abs/2509.15536))
- **OSVI-WM** — End-to-end world model for one-shot visual imitation ([arXiv 2505.20425](https://arxiv.org/abs/2505.20425))
- **RLVR-World** (THUML) — RL with verifiable rewards for world-model quality

### Safety / robustness / alignment
- [[SafeVLA|NeurIPS-2025-SafeVLA]] *(Spotlight)*
- **SAFE** — Task-generic failure detection from VLA internals (tested on OpenVLA, π0, π0-FAST)
- [[Latent Policy Barrier|NeurIPS-2025-Latent-Policy-Barrier]] *(Spotlight)*

### Human-in-the-loop / preference / intervention
- **CR-DAgger** (Stanford) — Compliance-mode DAgger + force-aware residual, +64% on contact-rich ([arXiv 2506.16685](https://arxiv.org/abs/2506.16685))
- **APO** — Human-assisted preference optimization

### Dexterous / bimanual / humanoid
- **HumanoidGen** — LLM-driven dexterous bimanual task synthesis
- **DexFlyWheel** — Self-improving data flywheel for dex sim-to-real ([arXiv 2509.23829](https://arxiv.org/abs/2509.23829))
- **KungfuBot** — Dynamic whole-body control on Unitree G1 ([arXiv 2506.12851](https://arxiv.org/abs/2506.12851))
- **Grasp2Grasp** — Schrödinger-Bridge cross-embodiment grasp translation ([arXiv 2506.02489](https://arxiv.org/abs/2506.02489))

### Mobile manipulation
- **AC-DiT** — ([arXiv 2507.01961](https://arxiv.org/abs/2507.01961))
- **OWMM-Agent** — Agentic data-synthesis foundation model for mobile manipulation ([arXiv 2506.04217](https://arxiv.org/abs/2506.04217))

### Data & benchmarks
- [[Robo2VLM-1|NeurIPS-2025-Robo2VLM-1]] *(Spotlight, Berkeley)* — 684,710 VQA from robot trajectories
- **Impromptu VLA** — 80k curated corner-case driving clips ([arXiv 2505.23757](https://arxiv.org/abs/2505.23757))
- **HumanoidGen** — Dex bimanual auto-generated suite
- **DexFlyWheel** — 2000+ dex demos, 78.3% real transfer

### Driving VLAs
- **AutoVLA** (UCLA) — Adaptive-reasoning GRPO + Waymo E2E challenge ([arXiv 2506.13757](https://arxiv.org/abs/2506.13757))
- **Impromptu VLA**

## Relevant NeurIPS 2025 workshops

| Workshop | Focus |
|---|---|
| [**SpaVLE**](https://space-in-vision-language-embodied-ai.github.io/) | Space in Vision, Language, and Embodied AI (hosts MARS multi-agent embodied challenge) |
| [**EWM**](https://embodied-world-models.github.io/) | Embodied World Models for Decision Making |
| [**LAW**](https://neurips.cc/virtual/2025/workshop/109552) | Bridging Language, Agent, and World Models |
| [**7th Robot Learning Workshop**](http://www.robot-learning.ml/) | "Towards Robots with Human-Level Abilities" |
| [**EAI Challenge**](https://neurips25-eai.github.io/) | Embodied Agent Interface Challenge |
| **Scaling Environments for Agents** | Scalable sim environments for LLM agents |
| **Embodied and Safe-Assured Robotic Systems** (CDMX) | Safety/QA for autonomous robots |

## Trends (6)

1. **Dual-system VLAs become the default recipe.** Fast-in-Slow, ThinkAct, ChatVLA-2 all address reasoning-vs-action conflict with architectural separation of concerns.
2. **Train-time + inference-time tricks reconcile VLMs with continuous action experts.** Knowledge Insulation, Real-Time Chunking, CogVLA, Two-Steps Diffusion Policy.
3. **RL on pretrained VLAs is routine and empirically characterized.** PPO > DPO/GRPO (What-Can-RL-Bring), ReinFlow, Robot-R1, APO, AutoVLA.
4. **World models return as policy-conditioning signal.** DreamVLA, VideoVLA, SAMPO, OSVI-WM, RLVR-World + the EWM workshop.
5. **Safety and failure become first-class.** SafeVLA (Spotlight), SAFE, Latent Policy Barrier (Spotlight) — first major conference where VLA-specific safety forms a visible cluster.
6. **Humanoid + dex data scales via LLM-driven sim synthesis.** HumanoidGen, DexFlyWheel, KungfuBot.

## Correction

**HPT** (Wang et al., arXiv 2409.20537) is **NeurIPS 2024**, not 2025 — frequently miscited. Correct venue: https://neurips.cc/virtual/2024/poster/95294.

← Back to [[NeurIPS]] · [[Home]]
