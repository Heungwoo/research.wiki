# In-Depth Review — VLA Architectures

> Compiled April 2026 · **updated June 2026 (ICML 2026)** · Focus: how VLA policies are *structurally* organized — how the VLM connects to the action generator, what objective trains actions, and where novel research directions sit.

This is the canonical "which architecture should I pick?" cross-paper review. Companion reviews: [[RL for VLA|RL]] · [[VLA Memory|Review-VLA-Memory]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · per-paper: [[Review-pi07]] · [[Review-VLM4VLA]].

---

## 1. Why architecture matters

Two VLAs with the same data and the same VLM backbone can have wildly different capabilities depending on **how the action head is wired in**. The CoRL 2025 → ICLR 2026 → CVPR 2026 → **ICML 2026** landscape now has ten+ distinct architectural directions — some orthogonal, some competing. Picking the wrong one costs you:

- **Inference latency** (AR token-by-token decoding vs. parallel diffusion refinement)
- **Training stability** (action-head gradients corrupting a VLM is a real failure mode — why Knowledge Insulation exists)
- **Sample efficiency** (hierarchical / reasoning-augmented architectures can halve data needs)
- **Cross-embodiment transfer** (tokenizer-centric designs couple tightly to one action space)
- **Deployment cost** (billion-scale video backbones make desktop inference a no-go)

The 2026 question isn't "what's the best VLA?" but **"which architectural family matches my constraints?"** — this page lays out the families.

---

## 2. The 13 categories at a glance

```mermaid
flowchart TB
  A[A. Autoregressive<br/>action tokens]
  B[B. Flow-matching<br/>action expert]
  C[C. Continuous<br/>diffusion head]
  D[D. Discrete diffusion<br/>in the VLM]
  E[E. World-model /<br/>video-action / VAM]
  F[F. Hierarchical /<br/>dual-system / MoE]
  G[G. Reasoning-<br/>augmented CoT]
  H[H. Tokenizer-centric<br/>efficiency]
  I[I. Small / efficient]
  J[J. Sensory-augmented<br/>3D-input / tactile / event]
  K[K. Hybrid<br/>AR + diffusion]
  L[L. 3D-foundation-<br/>aligned VLA]
  M[M. Latent-action /<br/>video-pretrained]

  CHOICE{What matters most?}
  CHOICE -- simplest LLM-style recipe --> A
  CHOICE -- smooth continuous control --> B
  CHOICE -- multimodal action distribution --> C
  CHOICE -- one unified transformer --> D
  CHOICE -- video-pretrain wins / world simulator --> E
  CHOICE -- decouple reasoning from servo --> F
  CHOICE -- interpretable / few-shot --> G
  CHOICE -- latency / training cost --> H
  CHOICE -- edge deployment --> I
  CHOICE -- contact-rich / native 3D sensor --> J
  CHOICE -- cannot choose --> K
  CHOICE -- 3D-aware from RGB via foundation models --> L
  CHOICE -- unlabeled-video pretraining --> M
```

§5 details each category with exemplars, pros, cons, when to pick. **Categories E, L, M are new or expanded in this rebuild** — E now distinguishes five world-model sub-patterns, while L (3D-foundation-aligned) and M (latent-action / video-pretrained) are promoted to full categories given ICLR 2026's volume of papers in each.

---

## 2.5 What's new — ICML 2026 (Jul 2026)

The [[ICML 2026 index|ICML-2026]] (99 manipulation papers, each with an in-depth page) confirms and sharpens the picture above. Architecture-relevant takeaways:

- **The action-representation question got a definitive answer.** [[Demystifying Action Space|ICML-2026-Demystifying-Action-Space]] (13k+ real rollouts) shows **delta > absolute** (only if *chunk-wise* — step-wise integration amplifies prediction noise O(k) vs O(1)), and that **joint-space vs end-effector/SE(3) is complementary**: joint space wins for control stability on a single platform and *improves with scale*, while **EEF wins for cross-embodiment / transfer**. This is the cross-cutting axis under every category here.
- **Category D (discrete diffusion in the VLM) matured into a real contender.** [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] reaches 96.5% LIBERO with adaptive decode-order + re-masking — discrete diffusion is now a credible structural alternative to the flow-matching action expert (B).
- **Category E (world-model-augmented VLA) is now a mature cluster, not a frontier.** [[DUST|ICML-2026-DUST]] (dual-stream diffusion), [[VLAW|ICML-2026-VLAW]] (policy↔world-model co-improvement), [[DreamDojo|ICML-2026-DreamDojo]] (real-time human-video world model) instantiate the E1–E5 sub-patterns at scale.
- **Category G/M (reasoning + latent action) is going *latent and test-time*.** [[Latent Reasoning VLA|ICML-2026-Latent-Reasoning-VLA]] (−90% latency vs explicit CoT) and [[XR-1|ICLR-2026-XR-1]] (unified vision-motion codes) move CoT out of token space; [[BehaviorVLA|ICML-2026-BehaviorVLA]] adds a causal-Mamba behavior representation.
- **Category H (efficiency) is the single largest ICML cluster.** [[SpecPrune-VLA|ICML-2026-SpecPrune-VLA]], [[EcoVLA|ICML-2026-EcoVLA]], [[See What Matters|ICML-2026-See-What-Matters]] (−76% FLOPs), and streaming/real-time inference — on-robot deployment is now a first-class architectural concern.
- **π0 / π0.5 is the universal baseline** every new architecture reports against (the role OpenVLA played in 2024).

> Net: no category was overturned — but **action-representation choice (delta + joint-vs-EEF)** is now established as orthogonal to the head family, **discrete diffusion (D)** earned its seat next to flow-matching (B), and **efficiency (H)** moved from optional to mandatory.

---

## 3. The papers in this review

Ordered roughly by architectural family. **Bold** = has a dedicated wiki page.

| Paper | Venue/year | Cat | Headline |
|---|---|---|---|
| **RT-X / Open X-Embodiment** | RSS 2024 | A | Unified discrete EE-pose tokens across 22 robots |
| **OpenVLA** | CoRL 2024 | A | 7B open AR VLA on OXE |
| **π0-FAST** | RSS 2025 | A+H | AR action tokens via **FAST** DCT tokenizer |
| **VLA-0** | [2510.13054](https://arxiv.org/abs/2510.13054) / 2025 (NVIDIA) | A | Zero architectural change — actions as text; beats π0.5-KI, OpenVLA-OFT, GR00T-N1 on LIBERO |
| **RT-2** | CoRL 2023 | A+G | Web-VLM → robot via co-fine-tune |
| **π0** | RSS 2025 | B | First flow-matching action expert bolted onto a VLM |
| **[[π0.5\|CoRL-2025-pi05]]** | CoRL 2025 Oral | B+F | Hierarchical subtask head + flow-matching expert |
| **[[π0.6\|PI-pi06]]** | Nov 2025 | B | Gemma3-4B + Knowledge Insulation + optional metadata |
| **[[π0.7\|PI-pi07]]** | Apr 2026 | B+F+G | MEM history + subgoal-image world model + metadata CFG |
| **[[RFS\|ICLR-2026-RFS]]** | ICLR 2026 | B | **R**esidual **F**low **S**teering — residual flow head on frozen base |
| **FLOWER** | [2509.04996](https://arxiv.org/abs/2509.04996) / CoRL 2025 | B+I | 950M flow-matching VLA, 200 H100-hr pretrain |
| **[[Genesis AI GENE-26.5\|Review-Genesis-GENE]]** | [genesis.ai blog](https://www.genesis.ai/blog/gene-26-5-advancing-robotic-manipulation-to-human-level) / May 2026 | B+J | Flow-matching unified VLA · 200,000+ h glove+ego+teleop+web · 3 ms / 500 Hz · closed weights · no arXiv |
| **[[Qwen-VLA\|Review-Qwen-VLA]]** | [2605.30280](https://arxiv.org/abs/2605.30280) / May 2026 (Qwen Team / Alibaba) | B | **Qwen3.5-4B + 1.15B DiT flow expert** via concatenation + joint self-attention (a third Cat B wiring, distinct from π same-stack-MoE / GR00T cross-attn / LBM adaLN). Four-stage recipe (T2A → CPT → SFT → PPO RL with analytic flow-matching log-prob via ODE→SDE). Single generalist over 11 embodiments + human MANO + navigation: 97.9 LIBERO / 73.7 Simpler-WidowX / 86.1-87.2 RoboTwin / 76.9 OOD ALOHA / **26.6 zero-shot DOMINO** (beats fine-tuned PUMA 17.2). No discrete action tokens, no FAST CE head — aligned with LBM. |
| **RDT-1B** | ICLR 2025 | C | 1.2B diffusion transformer, Physically Interpretable Unified Action Space |
| **[[DexVLA\|CoRL-2025-DexVLA]]** | CoRL 2025 | C | ~1B plug-in diffusion action expert across arms/dex hands/bimanual |
| **Diffusion Policy** | RSS 2023 | C | The original continuous-diffusion manipulation policy |
| **RoboDual** | [2410.08001](https://arxiv.org/abs/2410.08001) / 2024–2025 | C+F | Diffusion-transformer specialist conditioned on VLA generalist; +26.7% real |
| **[[Discrete Diffusion VLA\|ICLR-2026-Discrete-Diffusion-VLA]]** | ICLR 2026 | D | 96.3% LIBERO; single transformer, cross-entropy, adaptive unmasking |
| **[[Unified Diffusion VLA\|ICLR-2026-Unified-Diffusion-VLA]]** | ICLR 2026 | D+E | Joint discrete denoising of future frames + actions |
| **[[dVLA\|ICLR-2026-dVLA]]** | ICLR 2026 | D+G | Discrete diffusion with multimodal CoT (text + image + action in parallel) |
| **[[DIVA & Fast-dVLA\|ICLR-2026-DIVA-Fast-dVLA]]** | ICLR 2026 | D+H | Latency optimizations for discrete-diffusion VLAs |
| **MMaDA-VLA** | [2603.25406](https://arxiv.org/abs/2603.25406) | D | Large diffusion-LM VLA with unified instruction + generation |
| **Dream-VL / Dream-VLA** | [2512.22615](https://arxiv.org/abs/2512.22615) | D | Whole backbone is a diffusion language model |
| **[[Cosmos Policy\|ICLR-2026-Cosmos-Policy]]** | ICLR 2026 | E1 | NVIDIA Cosmos video foundation + control tokens (auxiliary world-model loss) |
| **[[DreamGen\|CoRL-2025-DreamGen]]** | CoRL 2025 | E2 | Policy training inside video-world-model rollouts (world model as data factory) |
| **[[Ctrl-World\|ICLR-2026-Ctrl-World]]** | ICLR 2026 | E3 | Pose-conditioned controllable world model as **environment for policy evaluation** |
| **[[WMPO\|ICLR-2026-WMPO]]** | ICLR 2026 | E3 | World-model-based policy optimization (GRPO on OpenSora rollouts; 53→70% Mimicgen) |
| **[[Genie Envisioner\|ICLR-2026-Genie-Envisioner]]** | ICLR 2026 | E1+E2 | LTX-Video 2B + GE-Act 160M; **5 Hz video / 30 Hz action** async; 1M-episode AgiBot-World-Beta |
| **[[ViPRA\|ICLR-2026-ViPRA]]** | ICLR 2026 | E2 | NSVQ 8-codebook + DINOv2 video pretrain → flow head; +16% SIMPLER, 22 Hz |
| **[[Vid2World\|ICLR-2026-Vid2World]]** | ICLR 2026 | E1 | DynamiCrafter 1.1B + Diffusion Forcing + Causal Action Injection; CS:GO FVD −71%, RECON nav |
| **[[Geometry-aware 4D Video\|ICLR-2026-Geometry-4D-Video]]** | ICLR 2026 | E1+J | Geometry-grounded video gen (FVD/AbsRel/δ₁) + flow-matching policy |
| **WorldVLA** | [2506.21539](https://arxiv.org/abs/2506.21539) / 2025 | E1 | VLA + world model co-training |
| **DreamVLA** | [2507.04447](https://arxiv.org/abs/2507.04447) / 2025 | E1+G | Self-reflective; predicts dynamic regions / depth / semantics alongside action |
| **mimic-video (VAM)** | [2512.15692](https://arxiv.org/abs/2512.15692) / 2025 | E4 | **Replaces** VLM with pretrained video-generation model; order-of-magnitude better sample efficiency |
| **DiT4DiT** | [2603.10448](https://arxiv.org/abs/2603.10448) / 2026 | E4 | Dual-DiT video-action model; no VLM autoregressive backbone |
| **S-VAM** | [2603.16195](https://arxiv.org/abs/2603.16195) / 2026 | E4 | Shortcut VAM via self-distilling foresight |
| **Avi** | [2510.21746](https://arxiv.org/abs/2510.21746) / NeurIPS 2025 Workshop (Embodied World Models) | E5+J | **Predicts future point cloud**, extracts action via IK — skips action tokens entirely (geometry-first) |
| **GR00T N1 / N1.5 / N1.6** | [2503.14734](https://arxiv.org/abs/2503.14734) / 2025 | F | Dual-system: Eagle-2 VLM + DiT; open humanoid foundation |
| **Hi-Robot** | 2025 | F | Hierarchical planner + low-level controller |
| **[[HiMoE-VLA\|ICLR-2026-HiMoE-VLA]]** | ICLR 2026 | F | Hierarchical MoE routing |
| **[[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]]** | ICLR 2026 | F | Unified latent → coordinated humanoid base/arms/hands |
| **AdaMoE** | [2510.14300](https://arxiv.org/abs/2510.14300) / ICLR 2026 | F | Action-specialized MoE; sparsifies dense action expert FFN |
| **OpenHelix** | [2505.03912](https://arxiv.org/abs/2505.03912) / 2025 | F | Open-source dual-system reference model |
| **VITA-VLA** | [2510.09607](https://arxiv.org/abs/2510.09607) / 2025 | F | Distills small action model into a 7B VLM (reverse direction) |
| **[[DuoCore-FS\|Review-DuoCore-FS]]** | [2512.20188](https://arxiv.org/abs/2512.20188) / Dec 2025 (Astribot) | F+H | **Truly parallel fast-slow whole-body VLA.** π0-FAST on PaliGemma-3B @ 1–3 Hz + Pi0-small flow-matching @ 25–30 Hz, decoupled by a **bridge buffer of instruction + learnable fusion-query embeddings** (fusion-query params trained through fast-side loss = differentiable interface). Whole-body action tokenizer = **3-stream residual VQ-VAE** (pos / 6D-SO(3) / gripper) × codebook 1024 with geodesic SO(3) loss — 36 fixed tokens vs FAST's avg 81 / max 205. Trained jointly E2E with Δ ∼ U[0,25]-frame delay sampling. **32.3 Hz vs π0 12.5 Hz on RTX 4090; 90% vs 85% in-distribution; 50% vs 10% OOD; 42.9% vs 14.3% language following** on a popcorn-kiosk task (1,780 traj / 10.22 h, Astribot S1 25-DoF mobile dual-arm). Closed implementation (commercial via Astribot). Differentiates explicitly from FiS-VLA / OpenHelix (fixed-ratio scheduling), Helix (closed), Hume (cascaded, not E2E). |
| 🆕 **[[Galaxea + G0\|ICRA-2026-Galaxea-G0]]** | [2509.00576](https://arxiv.org/abs/2509.00576) / ICRA 2026 | F | Dual-system: Qwen2.5-VL planner (System-2) + PaliGemma-3B flow-matching actor (System-1), trained on a 500 h / 100 K-trajectory open-world dataset |
| **ECoT / ECoT-Lite** | Berkeley 2024–2025 | G | Embodied chain-of-thought |
| **[[Hybrid Training\|ICLR-2026-Hybrid-Training]]** | ICLR 2026 | G | Makes ECoT skippable at deployment |
| **MolmoAct** | [2508.07917](https://arxiv.org/abs/2508.07917) / AllenAI 2025 | G | "Action Reasoning Models"; reason in 3D before acting |
| **Vlaser** | [2510.11027](https://arxiv.org/abs/2510.11027) / ICLR 2026 | G | Vlaser-6M dataset; synergistic embodied reasoning |
| **CoT-VLA** | CVPR 2025 | G+K | Visual CoT for VLAs (arguably hybrid AR+diffusion) |
| **CoA-VLA** | ICCV 2025 | G | Chain-of-Affordance |
| **ACoT-VLA** | [2601.11404](https://arxiv.org/abs/2601.11404) / CVPR 2026 | G | Action-CoT with Explicit + Implicit Reasoners |
| **VLA-R1** | [2510.01623](https://arxiv.org/abs/2510.01623) / 2025 | G | R1-style RL over reasoning + execution |
| 🆕 **[[VLA-Reasoner\|ICRA-2026-VLA-Reasoner]]** | [2509.22643](https://arxiv.org/abs/2509.22643) / ICRA 2026 | G | Plug-and-play **online MCTS** with a world model + value net at test time; OpenVLA real-world 22% → 41% |
| **[[Steerable Policies\|Review-Steerable-Policies]]** | [2602.13193](https://arxiv.org/abs/2602.13193) / Feb 2026 | F+G | **5-level steering vocabulary** (subtask + atomic motion + point + trace + hybrid) replaces NL-only S2/S1 interface; backbone-agnostic on OpenVLA + π0.5; off-the-shelf Gemini ICL drives the policy without high-level fine-tune |
| **TraceVLA (ICLR-2025)** | [2412.10345](https://arxiv.org/abs/2412.10345) | G | Visual trace prompting |
| **[[Embodied-R1\|ICLR-2026-Embodied-R1]]** | ICLR 2026 | G | R1 RL on pointing primitives |
| **[[InstructVLA\|ICLR-2026-InstructVLA]]** | ICLR 2026 | G | VLA instruction tuning; VLA-IT 650K |
| **[[FASTER\|ICLR-2026-FASTER]]** | ICLR 2026 | H | RVQ + DCT loss action tokens |
| **[[OmniSAT\|ICLR-2026-OmniSAT]]** | ICLR 2026 | H | B-spline action tokens |
| **[[HyperVLA\|ICLR-2026-HyperVLA]]** | ICLR 2026 | H | Hypernetwork action decoder |
| **[[AutoQVLA\|ICLR-2026-AutoQVLA]]** | ICLR 2026 | H | Channel-aware quantization |
| **TinyVLA** | [2409.12514](https://arxiv.org/abs/2409.12514) | I | Small data-efficient VLA |
| **SmolVLA** | [2506.01844](https://arxiv.org/abs/2506.01844) / HF-LeRobot 2025 | I | <0.5B params, single-GPU training |
| **RoboMamba** | [2406.04339](https://arxiv.org/abs/2406.04339) | I | Mamba SSM backbone; 0.1% policy-head params |
| 🆕 **[[LightVLA (token pruning)\|ICRA-2026-Token-Pruning]]** | [2509.12594](https://arxiv.org/abs/2509.12594) / ICRA 2026 | H+I | **Differentiable, parameter-free visual-token pruning** (Gumbel-softmax over cross-attention saliency); −59% FLOPs / −38% latency *and* +2.9% success on OpenVLA-OFT |
| **NORA** | [2504.19854](https://arxiv.org/abs/2504.19854) / 2025 | I | Small generalist VLA on Qwen-2.5-VL-3B |
| **Lite VLA** | [2511.05642](https://arxiv.org/abs/2511.05642) / 2025 | I | CPU-bound edge deployment |
| **ChatVLA** | [2502.14420](https://arxiv.org/abs/2502.14420) | I | Unified multimodal understanding + control |
| **CogACT** | [2411.19650](https://arxiv.org/abs/2411.19650) | I+F | Cognition + action synergy |
| **SpatialVLA** | RSS 2025 | L | 3D Egocentric Position Encoding + Adaptive Spatial Grids (foundation 3D priors from RGB) |
| **PointVLA** | [2503.07511](https://arxiv.org/abs/2503.07511) / 2025 | J | 3D point-cloud features injected into frozen VLA |
| **GeoVLA** | [2508.09071](https://arxiv.org/abs/2508.09071) / 2025 | L | Parallel 2D VLM + Point Embedding Network (geometry features from RGB) |
| **[[Spatial Forcing\|ICLR-2026-Spatial-Forcing]]** | ICLR 2026 | L | Implicit alignment to **VGGT 3D foundation model** at VLM layer 24; LIBERO 98.5% |
| **[[Spatially Guided Training (ST4VLA)\|ICLR-2026-Spatially-Guided]]** | ICLR 2026 | L | Two-stage spatial pretraining + DiT actor; SimplerEnv 66→84% |
| **[[Spatial-to-Actions (FALCON)\|ICLR-2026-Spatial-to-Actions]]** | ICLR 2026 | L | Kosmos-2 + ESM spatial foundation priors injected at action head |
| **[[EquAct\|ICLR-2026-EquAct]]** | ICLR 2026 | L | SE(3)-equivariant transformer + iFiLM; 18 RLBench tasks |
| **[[PA3FF\|ICLR-2026-PA3FF]]** | ICLR 2026 | L | Sonata/PTv3 part-aware 3D feature field + SigLIP semantic supervision |
| **BridgeVLA** | [2506.07961](https://arxiv.org/abs/2506.07961) / NeurIPS 2025 | L | Projects 3D to multi-view 2D heatmaps for unified I/O; 96.8% real on 10 tasks |
| **[[Seeing Across Views\|ICLR-2026-Seeing-Across-Views]]** | ICLR 2026 | L (eval) | MV-RoboBench: VLMs struggle with multi-view spatial reasoning (best ~56% vs human 91%) |
| **Tactile-VLA** | [2507.09160](https://arxiv.org/abs/2507.09160) | J | Tactile + π0-style backbone + hybrid position-force |
| **VLA-Touch** | [2507.17294](https://arxiv.org/abs/2507.17294) | J | Pretrained tactile-language + diffusion controller |
| **TaF-VLA** | [2601.20321](https://arxiv.org/abs/2601.20321) / 2026 | J | Tactile + 6-axis force/torque |
| **OmniVTLA** | [2508.08706](https://arxiv.org/abs/2508.08706) / 2025 | J | Vision-Tactile-Language-Action |
| 🆕 **[[OmniVTA\|Review-OmniVTA]]** | [2603.19201](https://arxiv.org/abs/2603.19201) / 2026 | J + WM | Visuo-tactile **world model** (predict contact evolution) + 60 Hz reflexive control; not a language-conditioned VLA |
| **E-VLA** | [2604.04834](https://arxiv.org/abs/2604.04834) / 2026 | J | **Event-camera** VLA for dark / blurred scenes |
| **HybridVLA** | [2503.10631](https://arxiv.org/abs/2503.10631) / Mar 2025 | K | Single LLM with diffusion denoising interleaved into AR |
| **AR-VLA** | [2603.10126](https://arxiv.org/abs/2603.10126) / 2026 | K | True AR over continuous action chunks |
| **LAPA** | [2410.11758](https://arxiv.org/abs/2410.11758) / ICLR 2025 | (latent) | First unsupervised VLA pretraining via latent actions from video |
| **UniVLA (latent actions)** | [2505.06111](https://arxiv.org/abs/2505.06111) | (latent) | Task-centric latent actions in DINO space |
| **villa-X** | [2507.23682](https://arxiv.org/abs/2507.23682) | (latent) | Enhanced latent-action modeling |
| **BayesianVLA** | [2601.15197](https://arxiv.org/abs/2601.15197) / 2026 | (latent) | Perceiver-resampler-style Latent Action Queries + PMI objective |
| **VLM4VLA** | [2601.03309](https://arxiv.org/abs/2601.03309) / ICLR 2026 | (analysis) | See [[Review-VLM4VLA]] — VLM-bottleneck analysis |
| **[[Knowledge Insulation\|NeurIPS-2025-Knowledge-Insulation]]** | NeurIPS 2025 **Spotlight**, PI | B (training recipe) | Gradient-insulated VLM + continuous action expert; the published π0.5-KI → π0.6 → π0.7 bridge |
| **[[ChatVLA-2\|NeurIPS-2025-ChatVLA-2]]** | NeurIPS 2025 | F | Dynamic MoE that preserves VLM pretraining during action fine-tuning; 82.7% on open-world math-matching |
| **[[DreamVLA\|NeurIPS-2025-DreamVLA]]** | NeurIPS 2025 | E+G | Multi-modal world-knowledge forecasting (dynamic regions + depth + geom + seg) as inverse-dynamics signal |
| **[[VLA-OS\|NeurIPS-2025-VLA-OS]]** | NeurIPS 2025 | F (meta-study) | Controlled architecture ablation: Hierarchical > Integrated > Action-Only; visual-grounded > language-grounded planning |
| **[[Fast-in-Slow\|NeurIPS-2025-Fast-in-Slow]]** | NeurIPS 2025 | F | **Embedded** (not cascaded) System-1-in-System-2 via shared parameters; 117.7 Hz control |
| **[[ThinkAct\|NeurIPS-2025-ThinkAct]]** | NeurIPS 2025 / NVIDIA | F+G | MLLM plans rewarded by RL (goal completion + trajectory consistency); plan → visual latent → action |
| **[[Chain-of-Action\|NeurIPS-2025-Chain-of-Action]]** | NeurIPS 2025 / ByteDance | A+G | **Backward** trajectory AR from goal keyframe — global-to-local action CoT |
| **[[Real-Time Chunking\|NeurIPS-2025-Real-Time-Chunking]]** | NeurIPS 2025 / PI + Berkeley | B+H | Async chunk inpainting — no pause at boundaries; works on any diffusion/flow VLA |
| **[[ReinFlow\|NeurIPS-2025-ReinFlow]]** | NeurIPS 2025 | B (RL) | Learnable noise injection gives exact likelihoods → online RL on π0/π0.5/GR00T-N1.5 |
| **[[VideoVLA\|NeurIPS-2025-VideoVLA]]** | NeurIPS 2025 | E (VAM) | Multimodal DiT jointly predicts action chunks + future video; imagined futures correlate with success |
| **CogVLA** | [2508.21046](https://arxiv.org/abs/2508.21046) / NeurIPS 2025 | I+H | FiLM-based instruction-driven routing + token pruning; 2.5× training / 2.8× inference speedup |
| **BridgeVLA** | [2506.07961](https://arxiv.org/abs/2506.07961) / NeurIPS 2025 | J (3D) | Projects 3D to multi-view 2D; I/O unified as 2D heatmaps; 96.8% real on 10 tasks w/ 3 trajectories each |
| **DynaGuide** | [2506.13922](https://arxiv.org/abs/2506.13922) / NeurIPS 2025 / Stanford | C | Latent-dynamics-guided inference-time steering of pretrained diffusion policies; up-weights rare behaviors |

---

## 4. Representative architectural diagrams

### 4.1 The three dominant action-head patterns

```mermaid
flowchart LR
  subgraph A_AR[A. Autoregressive tokens]
    A_V[Vision] --> A_T[SAME transformer as VLM]
    A_L[Lang] --> A_T
    A_T -- sequential --> A_a1[tok 1] --> A_a2[tok 2] --> A_a3[...] --> A_a4[action chunk]
  end
  subgraph B_Flow[B. Flow-matching expert]
    B_V[Vision] --> B_VLM[VLM backbone]
    B_L[Lang] --> B_VLM
    B_VLM -- features --> B_AE[SEPARATE flow expert]
    B_N[noise] --> B_AE
    B_AE -- 5 Euler steps --> B_a[continuous chunk]
  end
  subgraph D_DD[D. Discrete diffusion in VLM]
    D_V[Vision] --> D_T[SAME transformer]
    D_L[Lang] --> D_T
    D_M[masked action tokens] --> D_T
    D_T -- parallel unmask --> D_a[action chunk]
  end
```

The VLM backbone is shared across all three; what differs is **where actions are generated** (same transformer vs. separate expert) and **by what objective** (cross-entropy vs. flow-matching vs. masked CE).

### 4.2 World-model / video-based action — five sub-patterns

The "world model in a VLA" thread is large enough that the five sub-patterns deserve to be named explicitly. Each sub-pattern uses the world / video model at a different point in the policy lifecycle:

```mermaid
flowchart TB
  subgraph E1["E1 — World model as auxiliary loss"]
    direction LR
    E1_V[obs] --> E1_VLM[VLM]
    E1_VLM --> E1_AE[action head]
    E1_VLM -. future-frame loss .-> E1_WM[future video prediction]
  end
  subgraph E2["E2 — World model as data factory for SFT"]
    direction LR
    E2_LANG[novel prompt] --> E2_VG[video generator]
    E2_VG --> E2_FRAMES[generated rollouts]
    E2_FRAMES -- IDM / re-captioning --> E2_DATA[synthetic action-labeled data]
    E2_DATA --> E2_POL[downstream policy SFT]
  end
  subgraph E3["E3 — World model as environment for policy optimization"]
    direction LR
    E3_POL[policy] --> E3_ACT["action a_t"]
    E3_ACT --> E3_WM["learned world model (future-frame predictor)"]
    E3_WM --> E3_NEXT["next state + reward"]
    E3_NEXT --> E3_POL
  end
  subgraph E4["E4 — VAM: video-gen model replaces the VLM"]
    direction LR
    E4_OBS[obs + language] --> E4_VID["video-gen backbone (web-video pretrained)"]
    E4_VID --> E4_DEC[small action decoder]
    E4_DEC --> E4_A[action]
  end
  subgraph E5["E5 — Geometry-first: predict 4D / point cloud then IK"]
    direction LR
    E5_OBS[obs + language] --> E5_GEN["predict future point cloud or 4D Gaussian"]
    E5_GEN --> E5_IK[inverse kinematics / contact search]
    E5_IK --> E5_A[action]
  end
```

| Sub-pattern | Where the world model lives | Exemplars |
|---|---|---|
| **E1** auxiliary loss | Parallel head on top of VLM features; supervises representation | [[Cosmos Policy\|ICLR-2026-Cosmos-Policy]], [[Vid2World\|ICLR-2026-Vid2World]], [[Genie Envisioner\|ICLR-2026-Genie-Envisioner]] (GE-Base), WorldVLA, DreamVLA, [[VideoVLA\|NeurIPS-2025-VideoVLA]] |
| **E2** data factory | Generates trajectories; policy never queries WM at inference | [[DreamGen\|CoRL-2025-DreamGen]], [[ViPRA\|ICLR-2026-ViPRA]] (NSVQ + DINOv2 video pretrain), GR00T-Dreams blueprint, "Robotic Manipulation by Imitating Generated Videos" |
| **E3** environment for RL/MPC | World model serves as simulator; policy is optimized against it | [[Ctrl-World\|ICLR-2026-Ctrl-World]], [[WMPO\|ICLR-2026-WMPO]] (OpenSora + VideoMAE reward → GRPO), RLVR-World |
| **E4** VAM — video-gen as backbone | The "VLM" *is* a video-generation model; small action decoder rides on top | mimic-video, DiT4DiT, S-VAM, [[Genie Envisioner\|ICLR-2026-Genie-Envisioner]] (GE-Act on LTX-Video features) |
| **E5** geometry-first | Predict 4D geometry / point cloud / Gaussians and solve for action | Avi (point cloud → IK), [[Geometry-aware 4D Video\|ICLR-2026-Geometry-4D-Video]] (Stanford + MIT + TRI), 4DPiVAE |

The five sub-patterns reflect progressively more aggressive claims about how much of the policy should be ceded to the world model: from "regularize features" (E1) → "generate data" (E2) → "replace the simulator" (E3) → "replace the backbone" (E4) → "skip action generation" (E5).

§5 Category E expands each sub-pattern with pros/cons and when to pick.

### 4.3 Hierarchical / dual-system pattern

```mermaid
flowchart LR
  Obs[Observation] --> S2[System 2: VLM<br/>slow, reasoning]
  S2 -- subtask text / latent --> S1[System 1: small action expert<br/>fast, continuous]
  Obs --> S1
  S1 --> A[action at 50 Hz]
  note[π0.7 / GR00T N1 / HiMoE-VLA<br/>all instantiate this]
```

---

## 5. Categories compared — pros, cons, when to pick

### Category A — Autoregressive action tokens
- **Mechanism:** Extend the VLM's vocabulary with discretized EE-pose-delta bins; generate actions left-to-right with standard cross-entropy.
- **Exemplars:** **OpenVLA**, **RT-X**, **π0-FAST**, **RT-2**, **VLA-0**.
- **Pros:** ✅ Zero architectural surgery · ✅ inherits LLM training/inference tooling · ✅ trivially extensible to any output type.
- **Cons:** ❌ Discretization caps precision · ❌ token-sequential decoding is slow · ❌ rigid decoding order.
- **Key datapoint:** **VLA-0** (NVIDIA 2025) shows that **representing actions directly as text beats π0.5-KI, OpenVLA-OFT, SmolVLA, GR00T-N1, MolmoAct on LIBERO** — reopens the AR-vs-diffusion debate.
- **Pick when:** You want the simplest possible recipe and LLM tooling compatibility.

### Category B — Flow-matching action expert
- **Mechanism:** Separate continuous-valued head attached to the VLM; produces a full action chunk in a handful of ODE integration steps by matching a learned vector field.
- **Exemplars:** **π0 → π0.5 → π0.6 → π0.7** (canonical), **RFS** (residual), **FLOWER** (efficient 950M). **NeurIPS 2025 additions:** **[[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]]** (PI Spotlight — the published training recipe that enables this category to coexist with a VLM), **[[Real-Time Chunking|NeurIPS-2025-Real-Time-Chunking]]** (async chunk inpainting for boundary smoothness), **[[ReinFlow|NeurIPS-2025-ReinFlow]]** (learnable noise injection → RL-trainable flow policies). **ICRA 2026 additions:** **[[FPO|ICRA-2026-RFT-Flow]]** (Flow Policy Optimization — a *likelihood-free* RL fine-tuning objective that reuses the conditional-flow-matching loss differential as the PPO importance ratio, so off-the-shelf π0 is improvable from sparse reward with no sampler change; LIBERO avg 87.2), **ACG** (Action Coherence Guidance — a flow-specific test-time guidance term that suppresses the jitter/noise-sensitivity that flow policies' high generative capacity introduces under imitation). The ICRA cohort's clear signal: flow matching is now *the* default continuous-action head, and its two open problems — reward fine-tuning and action coherence — are where the work has moved.
- **Pros:** ✅ Smooth continuous actions · ✅ **5 Euler steps** on H100 → 63 ms on π0.6 · ✅ clean separation of reasoning vs. control.
- **Cons:** ❌ Two-stage objective is finicky; action-head gradients corrupt VLM features → **Knowledge Insulation** needed · ❌ separate head complicates the pipeline.
- **Pick when:** Production system with latency budget and continuous-action smoothness requirements.

### Category C — Continuous diffusion action head
- **Mechanism:** Same structural split as B (separate head), trained with denoising-diffusion loss rather than flow matching; multi-step sampling.
- **Exemplars:** **Diffusion Policy** (ancestor), **RDT-1B** (1.2B + Physically Interpretable UAS), **DexVLA** (~1B plug-in), **RoboDual** (specialist + generalist).
- **Pros:** ✅ Models multimodal action distributions well · ✅ mature theory · ✅ stable training.
- **Cons:** ❌ More NFE at inference than flow matching · ❌ separate head complicates architecture.
- **Pick when:** Training stability matters and you can afford extra denoising steps.

### Category D — Discrete diffusion inside the VLM
- **Mechanism:** Actions are tokenized (like A) but generated via **masked discrete diffusion** within the same transformer — adaptive easy-first unmasking, sometimes with re-masking for uncertain tokens.
- **Exemplars:** **[[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]** (96.3% LIBERO), **[[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]]** (joint future-frame + action), **[[dVLA|ICLR-2026-dVLA]]** (with CoT), **[[DIVA & Fast-dVLA|ICLR-2026-DIVA-Fast-dVLA]]** (latency opt), **MMaDA-VLA**, **Dream-VLA** (whole backbone is a diffusion LM).
- **Pros:** ✅ Unified transformer (one objective) · ✅ parallel decoding · ✅ adaptive order · ✅ inherits VLM KV-cache and decoding ecosystem.
- **Cons:** ❌ Discretization loss persists · ❌ newer — training recipes less mature · ❌ latency still catching up to flow matching ([[DIVA|ICLR-2026-DIVA-Fast-dVLA]] targets parity).
- **Pick when:** You want the unification argument and can tolerate early-adopter risk.

### Category E — World-model / video-based action

> 📖 **Key empirical reference for E4 (video-backbone WAMs):** [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] — Huawei + UToronto, Mar 2026 ([arXiv 2603.22078](https://arxiv.org/abs/2603.22078)). The first controlled benchmark of 7 VLAs + 2 hybrids + 4 WAMs on LIBERO-Plus + the new RoboTwin 2.0-Plus, with the headline mixed verdict: WAMs win noise/light/layout (Cosmos-Policy 82.2% LIB, LingBot-VA 74.2% RT) but lose camera + robot-state, π0.5 leads LIBERO-Plus overall (85.7%), and WAM inference latency is 4.8×–83× π0.5. Empirically grounds the **E4 = video-generation-backbone-as-policy** sub-pattern below.

This category covers **every architectural pattern where a generative model of future observations is part of the policy** — whether as a regularizer, a data source, an environment, a backbone, or a substitute for action generation entirely. The §4.2 diagram lays out the five sub-patterns; below is per-sub-pattern detail.

**ICRA 2026 adds a goal-state variant.** **[[Goal-VLA|ICRA-2026-Goal-VLA]]** (ICRA 2026) uses an image-generative VLM as an *object-centric* world model: it synthesizes a goal image from instruction + observation, validates it through a **Reflection-through-Synthesis** loop, then recovers the object's rigid transform (feature matching + point-cloud registration) and hands it to a training-free motion planner. No action-labeled data and no learned action head — the generated goal state *is* the interface. Zero-shot, it averages 59.9% on RLBench (8 tasks) where π0 scores 0.0% and OpenVLA 0.2%; the reflection loop carries a 40.0% baseline to 88.8%. It is the world-model-as-prompt analogue to E2 (generate, then act) but skips the policy entirely, sitting at the E5/Category-F boundary (geometry-derived control via a hierarchical VLM planner).

**Why this category exploded in 2025–2026.** Three forces converged: (1) **video-generation models** (LTX-Video, OpenSora, Wan2.1, Cosmos, DynamiCrafter) became cheap enough to fine-tune on robot data; (2) **action-conditioned world models** with bounded long-horizon error (Ctrl-World's 20+ s consistency, WMPO's reward F1 ≥ 0.95) made E3-style policy optimization viable; (3) ICLR 2026 confirmed strong empirical wins — Genie-Envisioner's 1M-episode AgiBot-World-Beta scale, WMPO's 53→70% real-robot lift, ViPRA's +16% SIMPLER. The thread is now the **largest growth area in the ICLR 2026 VLA cohort**.

#### E1 — World model as auxiliary loss
- **Mechanism:** Predict future frames / depth / segmentation as an auxiliary objective on top of VLM features; action head still drives behavior.
- **Exemplars:** [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] (NVIDIA Cosmos foundation + control tokens), [[Vid2World|ICLR-2026-Vid2World]] (DynamiCrafter + Diffusion Forcing + Causal Action Injection — CS:GO FVD −71%, RT-1 FVD 18.5 vs 24.2 baselines), [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] (GE-Base: LTX-Video 2B trained on 1M AgiBot episodes), [[Geometry-aware 4D Video|ICLR-2026-Geometry-4D-Video]] (Stanford+MIT+TRI — joint geometry + appearance grounding), WorldVLA, [[DreamVLA|NeurIPS-2025-DreamVLA]] (multi-modal world-knowledge forecasting: depth + geom + seg + dynamic-region mask), [[VideoVLA|NeurIPS-2025-VideoVLA]].
- **Pros:** ✅ Strong representation regularizer · ✅ no inference-time generation cost (WM is off-policy at deploy) · ✅ composes with any action head (A/B/C/D).
- **Cons:** ❌ Loss-balancing finicky · ❌ doesn't *directly* improve action prediction — gain is via shared features only.
- **Pick when:** You already have a VLA that works and want extra grounding without changing the action path.

#### E2 — World model as data factory
- **Mechanism:** Train a controllable video generator on real robot data + novel language prompts; harvest the generated rollouts (with re-captioning + IDM-derived pseudo-actions) as synthetic SFT data.
- **Exemplars:** [[DreamGen|CoRL-2025-DreamGen]] (NVIDIA's GR00T-Dreams blueprint — claim: 36h sim ≈ 3 months of teleop), [[ViPRA|ICLR-2026-ViPRA]] (NSVQ 8-codebook + DINOv2 video pretrain → flow head; +16% SIMPLER, +13% real, 22 Hz, **240k pretrain + 50k finetune steps on 8×H100 over 312h**), [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] (the SFT half of the GE-Base/GE-Act pipeline), "Robotic Manipulation by Imitating Generated Videos Without Physical Demonstrations" (ICLR 2026).
- **Pros:** ✅ Decouples from real data collection · ✅ enables novel-verb training data · ✅ benefits from web-video pretraining of the generator.
- **Cons:** ❌ Filtering generated rollouts is hard — N1 used a commercial-LLM judge on 8-frame samples · ❌ generator hallucinations propagate to policy · ❌ generator + IDM training is itself costly.
- **Pick when:** You have an abundant world model + scarce target-robot data.

#### E3 — World model as environment for policy optimization
- **Mechanism:** Use the learned video / state predictor as a *simulator* — rollout policy inside it, compute imagined rewards, optimize with policy-gradient or model-based RL. Distinct from E2 because the policy queries the WM at training time, not just learns from frozen rollouts.
- **Exemplars:** [[Ctrl-World|ICLR-2026-Ctrl-World]] (pose-conditioned controllable WM, 20+ s consistency for closed-loop policy evaluation), [[WMPO|ICLR-2026-WMPO]] (OpenSora world model + VideoMAE reward model F1 ≥ 0.95 → GRPO policy update; 4-task Mimicgen 33.6 → 47.1 → 57.6 across budgets; **real-world 53 → 70%**), [[WorldGym|ICLR-2026-WorldGym]] (world-model-as-benchmark), RLVR-World (RL for world-model quality, NeurIPS 2025).
- **Pros:** ✅ Avoids expensive real rollouts during RL · ✅ closed-loop evaluation pipeline · ✅ scales with WM quality, not robot count.
- **Cons:** ❌ Sim2real-style WM-to-reality gap reappears · ❌ WM artifacts can short-circuit the reward (model-exploiting policies) · ❌ training-time inference cost is high.
- **Pick when:** You want RL on expensive embodiments and you can train a high-fidelity WM cheaply.

#### E4 — VAM: video-generation model *replaces* the VLM backbone
- **Mechanism:** Skip the VLM entirely. The backbone is a pretrained video-generation model (Cosmos, LTX-Video, DynamiCrafter); a small action decoder rides on top. Argument: web-video pretraining beats web-image+text pretraining for embodied tasks.
- **Exemplars:** mimic-video (Dec 2025 — "VAM" position piece), DiT4DiT (dual-DiT video-action, 2603.10448), S-VAM (shortcut VAM via self-distilling foresight, 2603.16195), [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] (GE-Act: 160M action decoder block-aligned with LTX-Video 2B features, 5 Hz video + 30 Hz action async), **Cosmos-Policy** ([[ICLR-2026-Cosmos-Policy]]), **LingBot-VA** (Wan2.2-5B), **Fast-WAM** (Wan2.2-5B, joint-denoise + skip-video-at-test), DreamZero (Wan2.1-14B), GigaWorld-Policy (action-conditioned video).
- **Pros:** ✅ Exploits true internet-scale video data · ✅ video features encode dynamics natively · ✅ "scale beats architecture" empirical bet · ✅ **strong visual-perturbation robustness** (noise/light/layout) per [[the Huawei robustness study|Review-WAM-vs-VLA-Robustness]] — Cosmos-Policy 82.2% LIBERO-Plus, LingBot-VA 74.2% RoboTwin 2.0-Plus.
- **Cons:** ❌ Loses language-grounding flexibility — verb generalization unclear · ❌ video backbones are 1–3B params with high latency · ❌ data is even larger than VLM-style · ❌ **weak on geometric perturbations** (camera viewpoint, robot init state) — video priors don't transfer to scene geometry; latency 4.8×–83× π0.5 even with denoising-step reductions ([[Review-WAM-vs-VLA-Robustness]]).
- **Open empirical reference:** [["Do WAMs Generalize Better than VLAs?" Huawei Mar 2026|Review-WAM-vs-VLA-Robustness]] — the controlled benchmark across 7 VLAs + 2 hybrids + 4 WAMs on LIBERO-Plus + RoboTwin 2.0-Plus.
- **Pick when:** You believe web-video pretraining is the right prior, you have the compute, you can tolerate the latency, and visual-perturbation robustness matters more than camera-geometry robustness.

#### E5 — Geometry-first: predict 4D / point cloud → IK
- **Mechanism:** Predict future point cloud, 4D Gaussian field, or scene geometry; derive action via inverse kinematics / contact search. Skip action token generation entirely.
- **Exemplars:** Avi (2510.21746, NeurIPS 2025 Workshop — predict future point cloud → IK; sidesteps cross-embodiment action-vocabulary problem), [[Geometry-aware 4D Video|ICLR-2026-Geometry-4D-Video]] (E1 + E5 hybrid — predicts video *and* geometry for the action policy), [[PA3FF|ICLR-2026-PA3FF]] (part-aware 3D feature field — could be either L or E5 depending on use).
- **Pros:** ✅ No action-vocabulary commitment · ✅ naturally cross-embodiment · ✅ explicit physical grounding.
- **Cons:** ❌ Generating future geometry is harder than future frames · ❌ IK adds a second optimization at inference · ❌ contact-rich manipulation requires physics-aware planning, not just IK.
- **Pick when:** Cross-embodiment is the primary axis and contact dynamics are tractable.

#### When E vs. its alternatives
- **E1 vs. plain B/C/D:** add E1 if you want a free representation regularizer with no inference cost. Not a substitute for the action head.
- **E2 vs. teleop scaling:** E2 only wins if your WM is genuinely better than what you'd get from 100h additional teleop on the target robot.
- **E3 vs. real-robot RL:** E3 is the path when real RL is impossible (expensive embodiment, safety constraints). Otherwise real RL is still cleaner.
- **E4 vs. B (π-style flow matching):** E4 is the contrarian bet — strong on video-rich domains, weaker on language-rich ones.
- **E5 vs. category J (sensor-augmented 3D):** E5 *generates* geometry; J *senses* geometry. Different commitments.

**Pick category E when:** No robot data for the target (E2/E4), expensive embodiment without sim (E3), strong video-pretraining ecosystem (E1/E4), or cross-embodiment is the primary axis (E5).

### Category F — Hierarchical / dual-system / MoE
> 📖 Deeper treatment of the **cognitive framing** (Kahneman → Bengio → Chiriatti, Figure Helix-02, Sharpa CraftNet, ~26 dual/triple-system papers): see [[Review: System 0 / 1 / 2 for Humanoids|Review-System-0-1-2]].

- **Mechanism:** Decompose the policy into asynchronous components: slow System 2 VLM for planning + fast System 1 for control, optionally with sparse mixture-of-experts in either.
- **Exemplars:** **GR00T N1/N1.5/N1.6**, **Hi-Robot**, **[[π0.5|CoRL-2025-pi05]]** / **[[π0.7|PI-pi07]]** (subtask + action expert), **[[HiMoE-VLA|ICLR-2026-HiMoE-VLA]]**, **[[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]**, **AdaMoE**, **RoboDual**, **OpenHelix**, **VITA-VLA** (reverse distillation), **[[Steerable Policies|Review-Steerable-Policies]]** (Feb 2026 — replaces NL S2/S1 interface with a 5-level multi-modal command vocabulary), **[[DuoCore-FS|Review-DuoCore-FS]]** (Dec 2025 — Astribot's truly-parallel fast-slow with a written-and-read latent buffer + whole-body 3-stream RVQ-VAE tokenizer; 32.3 Hz on 25-DoF mobile dual-arm with 3B PaliGemma slow side), **[[Galaxea + G0|ICRA-2026-Galaxea-G0]]** (ICRA 2026 — Qwen2.5-VL System-2 planner + PaliGemma-3B flow-matching System-1 actor; its evidence cuts against cross-embodiment scaling: a *single-embodiment* 500 h / 100 K-trajectory dataset drives few-shot generalization more than raw OXE scale, and the System-2 G0-VLM hits 83.3% on Table Bussing vs 32.0% for Gemini-2.5-pro). **NeurIPS 2025 additions:** **[[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]]** (S1 *embedded inside* S2 via shared parameters, not cascaded), **[[ChatVLA-2|NeurIPS-2025-ChatVLA-2]]** (Dynamic MoE that routes reasoning vs. action), **[[ThinkAct|NeurIPS-2025-ThinkAct]]** (NVIDIA — MLLM plans rewarded via RL, compressed to visual latent for action head), **[[VLA-OS|NeurIPS-2025-VLA-OS]]** (controlled study that validates Hierarchical > Integrated > Action-Only).
- **Pros:** ✅ Decouples control frequency from reasoning frequency · ✅ capacity scaling via sparse experts · ✅ best empirical results on long-horizon tasks.
- **Cons:** ❌ Coordination between systems is finicky · ❌ sparsity training is unstable · ❌ MoE memory footprint · ❌ hand-designed inter-tier interface.
- **Pick when:** Long-horizon / multi-embodiment / you can afford the coordination complexity.

### Category G — Reasoning-augmented (CoT)
- **Mechanism:** Emit natural-language or symbolic intermediate tokens (plans, affordances, trajectory sketches, point-traces) before or alongside action tokens.
- **Exemplars:** **ECoT / ECoT-Lite**, **[[Hybrid Training|ICLR-2026-Hybrid-Training]]**, **CoT-VLA**, **[[Embodied-R1|ICLR-2026-Embodied-R1]]**, **[[InstructVLA|ICLR-2026-InstructVLA]]**, **MolmoAct**, **Vlaser**, **VLA-R1**, **CoA-VLA**, **ACoT-VLA**, **TraceVLA**, **[[dVLA|ICLR-2026-dVLA]]** (CoT channel), **[[Steerable Policies|Review-Steerable-Policies]]** (CoT reasoner emits grounded steering primitives — points / traces — alongside text rationales). **NeurIPS 2025 additions:** **[[Chain-of-Action|NeurIPS-2025-Chain-of-Action]]** (ByteDance — backward trajectory AR from goal keyframe), **[[ThinkAct|NeurIPS-2025-ThinkAct]]** (RL-shaped MLLM plans as visual latent), **Robot-R1** (R1-style RL on keypoint reasoning — 7B beats GPT-4o on low-level spatial), **[[DreamVLA|NeurIPS-2025-DreamVLA]]** (multi-modal forecasting as implicit CoT). **ICRA 2026 addition:** **[[VLA-Reasoner|ICRA-2026-VLA-Reasoner]]** moves the reasoning from emitted tokens to *test-time search* — online MCTS over candidate action chunks, each branch rolled out through a 600M action-aware world model (iVideoGPT) and scored by an offline value head, so imagined futures are the "rationales." It is plug-and-play on a frozen policy and lifts OpenVLA real-world 22%→41% and Octo-Small LIBERO 26.5%→37.3% without retraining.
- **Pros:** ✅ Interpretable · ✅ works with few demos · ✅ composes with any action-decoder category (A/B/C/D).
- **Cons:** ❌ Longer sequences → slower inference (until [[dVLA|ICLR-2026-dVLA]] solved this for D) · ❌ reasoning quality is weakly supervised · ❌ hallucinated reasoning decouples from actions.
- **Pick when:** Long-horizon / need interpretability / few-shot adaptation.

### Category H — Tokenizer-centric efficiency
- **Mechanism:** Optimize the action *representation* — learned vector quantizers, DCT compression, B-spline bases, quantile binning — to shrink tokens per action or enable structured parallel decoding. Orthogonal to categories A / D.
- **Exemplars:** **FAST** (RSS 2025), **[[FASTER|ICLR-2026-FASTER]]** (RVQ + DCT loss), **[[OmniSAT|ICLR-2026-OmniSAT]]** (B-spline), **[[HyperVLA|ICLR-2026-HyperVLA]]** (hypernetwork), **[[AutoQVLA|ICLR-2026-AutoQVLA]]** (channel-aware quantization).
- **Pros:** ✅ Large latency / training-cost wins · ✅ enables entirely new decoding strategies · ✅ stacks with A or D.
- **Cons:** ❌ Tokenizer quality is the new bottleneck · ❌ harder to interpret · ❌ can clash with cross-embodiment transfer.
- **Pick when:** You're cost / latency constrained and already in category A or D.

### Category I — Small / efficient VLAs
- **Mechanism:** Architectural choices targeting parameter / latency / single-GPU budgets — smaller backbones, Mamba SSMs, layer pruning, distillation.
- **Exemplars:** **TinyVLA** (2409.12514), **SmolVLA** (<0.5B), **RoboMamba** (SSM), **FLOWER** (950M flow-matching), **NORA** (Qwen-2.5-VL-3B), **Lite VLA** (CPU edge), **ChatVLA**, **CogACT**. **NeurIPS 2025 additions:** **CogVLA** ([2508.21046](https://arxiv.org/abs/2508.21046) — FiLM-based instruction-driven routing + token pruning; 97.4% LIBERO, 2.5× training / 2.8× inference speedup over OpenVLA). **ICRA 2026 addition:** **[[LightVLA|ICRA-2026-Token-Pruning]]** (H+I — *parameter-free, hyperparameter-free* differentiable visual-token pruning via Gumbel-softmax over cross-attention saliency, ~78 tokens retained; **−59.1% FLOPs / −38.2% latency while *raising* OpenVLA-OFT success 94.5%→97.4%**, where VLM-oriented pruners like FlashVLA/SP-VLA/VLA-Cache collapse to ~74%). It inverts the efficiency/accuracy trade-off by making the keep/drop decision performance-driven.
- **Pros:** ✅ Deployable on edge / consumer HW · ✅ democratizes research · ✅ fast iteration.
- **Cons:** ❌ Performance gap on hardest tasks · ❌ less cross-embodiment headroom.
- **Pick when:** Edge deployment, consumer robot, or limited GPU budget.

### Category J — Sensory-augmented input (native 3D / tactile / event)

> **Contrast with Category L (3D-foundation-aligned).** J = *the robot has a non-RGB sensor* (depth camera, GelSight tactile, event camera) and the VLA ingests it natively. L = *the robot has only RGB* but training aligns features to a 3D foundation model. Different deployment costs, different data-collection requirements.

- **Mechanism:** Modify the *input side*, not the action decoder — feed the policy point clouds, tactile, event-camera streams, or depth maps from real sensors.
- **Exemplars:**
  - **Native 3D point-cloud input:** **PointVLA** (3D point-cloud features into frozen VLA), **DexMove** ([[ICLR-2026-DexMove]] — R-Tac tactile sensor + 3D contact perception), Avi (input *and* output side — also E5)
  - **Tactile / force:** **Tactile-VLA**, **VLA-Touch** (pretrained tactile-language), **TaF-VLA** (tactile + 6-axis force/torque), **OmniVTLA** (vision-tactile-language-action), DexMove (R-Tac 120 FPS markers + Farneback flow), **[[FD-VLA|ICRA-2026-FD-VLA]]** (ICRA 2026 — *force awareness without a force sensor*: a Force Distillation Module distills a force token from vision+state, aligned at training time against the latent of a real F/T signal, so the sensor is needed only during training; the distilled token reportedly outperforms the raw sensor reading — recasting force sensing as a learnable-representation problem rather than a hardware requirement). → For the full touch-centric taxonomy (how tactile enters the policy, sensor hardware, ICRA/ICLR/CVPR 2026 trends, limitations), see the [[Tactile VLA cross-paper review|Review-Tactile-VLA]].
  - **Event cameras:** **E-VLA** ([2604.04834](https://arxiv.org/abs/2604.04834) / 2026) — first event-camera VLA for dark/blurred scenes
  - **Depth + RGB-D:** AugVLA-3D
- **Pros:** ✅ Unlocks contact-rich manipulation · ✅ direct geometric/force grounding · ✅ closer to real robot sensing stack · ✅ tactile is the only path to deformable / slip / friction-sensitive tasks.
- **Cons:** ❌ Extra sensor pipelines + data collection · ❌ less internet-pretraining benefit for non-RGB modalities (no web-scale tactile data) · ❌ harder to scale cross-embodiment · ❌ sensor calibration / synchronization is a real deployment cost.
- **Pick when:** Contact-rich / deformable / 3D-critical tasks where RGB+language alone fails. Combine with **L** if you have *both* sensors *and* foundation-model alignment.

### Category K — Hybrid AR + diffusion
- **Mechanism:** Combine autoregressive next-token prediction with diffusion denoising in a single policy — interleave the two objectives or ensemble their outputs.
- **Exemplars:** **HybridVLA** (diffusion interleaved into AR; +14–19% over SOTA), **AR-VLA** (AR over continuous action chunks), **MMaDA-VLA**, **"Unifying Diffusion and Autoregression"** (ICLR 2026 OpenReview H1KDMNOKQn).
- **Pros:** ✅ Captures multimodal distribution (diffusion) without giving up token-level training (AR) · ✅ action-ensemble improves robustness.
- **Cons:** ❌ Architectural complexity · ❌ two objectives to tune · ❌ unclear when to pick over A or D alone.
- **Pick when:** You already have AR baseline and want diffusion's multimodality without migrating.

### Category L — 3D-foundation-aligned VLAs *(new in this rebuild)*

> **Why it's its own category, distinct from J.** Category J (sensory-augmented) is about **the input modality**: the robot has a depth camera / tactile sensor / event camera, and the VLA ingests it. Category L is about **the representation prior**: the VLA only sees RGB+language at deploy, but during training its features are explicitly aligned to a 3D foundation model (VGGT, ESM, Sonata/PTv3, DINOv2-3D, SuperPoint). This is a 2025–2026 thread that bypasses the data-collection cost of native-3D sensing while keeping the geometric grounding.

- **Mechanism:** Train the VLA to predict / align with outputs of a frozen 3D foundation model — depth maps, point clouds, part-aware feature fields, SE(3) transformations — typically via an auxiliary loss at a specific VLM layer or a parallel head. Action prediction is otherwise standard (flow-matching, AR, or discrete diffusion).
- **Exemplars:**
  - **[[Spatial Forcing|ICLR-2026-Spatial-Forcing]]** — implicit alignment to **VGGT** (Wang et al. 2025) at VLM layer 24 of 32; LIBERO **98.5%** average, **5.9× data efficiency** vs the OpenVLA-OFT base
  - **[[Spatially Guided Training (ST4VLA)|ICLR-2026-Spatially-Guided]]** — Qwen2.5-VL-3B + DiT actor + 8.7 MB querying transformer with 0.5 gradient decay; **SimplerEnv 66 → 84%** on Visual Aggregation
  - **[[Spatial-to-Actions / FALCON|ICLR-2026-Spatial-to-Actions]]** — Kosmos-2 + 1.0B Embodied Spatial Module; stochastic Bernoulli p=0.66 conditioning of depth/pose; full CALVIN + SimplerEnv tables
  - **[[EquAct|ICLR-2026-EquAct]]** — SE(3)-equivariant multi-task transformer + iFiLM language conditioning; 18 RLBench tasks (Northeastern)
  - **[[PA3FF|ICLR-2026-PA3FF]]** — Sonata/PTv3 part-aware dense 3D feature field + SigLIP semantic supervision; **PartInstruct 28.79 vs GenDP 19.36**, PartNetE **70.6 mAP50** zero-shot
  - **SpatialVLA** (RSS 2025) — 3D Egocentric Position Encoding + Adaptive Spatial Grids derived from foundation 3D priors
  - **GeoVLA** ([2508.09071](https://arxiv.org/abs/2508.09071) / 2025) — parallel 2D VLM + Point Embedding Network derived from RGB
  - **BridgeVLA** ([2506.07961](https://arxiv.org/abs/2506.07961) / NeurIPS 2025) — projects 3D to multi-view 2D heatmaps for unified I/O; **96.8% real on 10 tasks** with 3 trajectories each
  - **Evaluation companion:** [[Seeing Across Views|ICLR-2026-Seeing-Across-Views]] (MV-RoboBench) shows even GPT-5 reaches only **56.4%** vs human **91.0%** on multi-view spatial reasoning — the gap is the motivation for this whole category
- **Pros:** ✅ Geometric grounding without 3D sensors at deploy · ✅ stacks with any action head · ✅ **5–10× data efficiency** reported across the cluster · ✅ benefits scale with 3D foundation model quality, not robot data.
- **Cons:** ❌ Depends on a strong 3D foundation model (VGGT, Sonata, ESM, etc.) — quality is the ceiling · ❌ alignment layer choice is empirical (Spatial Forcing settled on layer 24/32 by sweep) · ❌ adds compute during training even though inference is RGB-only.
- **Pick when:** You want geometric grounding but cannot deploy depth sensors, or you want to multiply RGB sample efficiency.

### Category M — Latent-action / video-pretraining-derived VLAs *(promoted from "Bonus" given 2025–2026 maturity)*
- **Mechanism:** Extract **latent action tokens** from unlabeled video, then ground them to robot actions — cleanly decouples "what" (latent) from "how" (per-embodiment decoder). Multiple sub-flavors: VQ-VAE quantization (LAPA), DINO-space task-centric (UniVLA), enhanced latent with proprio FDM (villa-X), Perceiver-resampler queries (BayesianVLA).
- **Exemplars:**
  - **LAPA** (ICLR 2025) — first unsupervised VLA pretraining via VQ-VAE latent actions from video
  - **UniVLA latent** ([2505.06111](https://arxiv.org/abs/2505.06111)) — task-centric latent actions in DINO space, ~1/20 compute vs OpenVLA
  - **[[villa-X|ICLR-2026-villa-X]]** — PaliGemma 3B + 18-layer ACT-latent + 18-layer ACT-robot; proprio-FDM with 50%/50% stochastic masking; **SIMPLER Google 77.7% / WidowX 62.5%** vs π0 58.7%; 1.6M robot trajectories + 3.6M human-video clips
  - **BayesianVLA** ([2601.15197](https://arxiv.org/abs/2601.15197) / 2026) — Perceiver-resampler-style Latent Action Queries + PMI objective
  - **[[XR-1|ICLR-2026-XR-1]]** — Unified Vision-Motion Codes (UVMC) as latent action representation for cross-embodiment
  - **NavFoM (latent token application)** — [[Embodied Navigation Foundation Model|ICLR-2026-Embodied-Nav-FM]] uses **TVI (Temporal-Viewpoint Indicator) tokens** as a latent embodiment-context representation
  - **GR00T's "LAPA embodiment" head** — pre-quantized VQ-VAE latents as pseudo-actions for unlabeled human ego-video (in the [[GR00T series|Review-GR00T-Series]] data pyramid base layer)
- **Pros:** ✅ Unsupervised pretraining from web video at scale · ✅ cross-embodiment transfer is natural (see [[Review-Cross-Embodiment]] §4.10) · ✅ strong sample efficiency (UniVLA ~1/20 compute vs. OpenVLA, villa-X transfers to XHand 12-DoF dexterous w/o dexterous pretraining data) · ✅ a clean separation of "intent" (latent) and "execution" (per-embodiment decoder) for the right tasks.
- **Cons:** ❌ Latent quality is the ceiling — and quality depends on the video corpus · ❌ fine-grained contact often doesn't fit a low-dim latent · ❌ task-centric latents collapse on busy but task-irrelevant video · ❌ a separate latent codebook complicates the training pipeline · ❌ [[LBM Co-training Study|ICLR-2026-LBM-Cotraining]] empirically reports that *latent-action variants of human-video co-training do not help at LBM scale* — the gain comes from text captions, not from the latent codebook (Modality 4 verdict).
- **Pick when:** You have abundant unlabeled video and limited robot data, and you can tolerate the latent-codebook engineering cost. **Be aware of the LBM-Cotraining caveat** before committing.

---

## 6. Cross-axis comparison

| Axis | Best in class |
|---|---|
| Simplest recipe | **VLA-0** (A) — actions as text; **SmolVLA** (I) |
| Lowest inference latency | **π0.6 / π0.7** (B) — 63 ms on H100; **Fast-dVLA** (D+H) — catching up |
| Most accurate on LIBERO | **Discrete Diffusion VLA** (D) — 96.3%; **VLA-0** (A) — competitive |
| Strongest zero-shot cross-embodiment | **π0.7** (B+F+G) — UR5e laundry ≈ expert teleop |
| Best long-horizon | **[[π0.7\|PI-pi07]]** / **GR00T N1.6** (F+G) · air-fryer compositional generalization |
| Best interpretability | **dVLA** (D+G) — text CoT + future frames + action in one pass |
| Best contact-rich | **Tactile-VLA** / **TaF-VLA** (J) · **[[RFS\|ICLR-2026-RFS]]** (B residual) |
| Lowest training cost | **FLOWER** (B+I) — 200 H100-hr pretrain |
| Edge deployment | **RoboMamba** (I) · **Lite VLA** (I) · **SmolVLA** (I) |
| Most data-efficient | **UniVLA** latent (bonus) — 1/20 compute vs OpenVLA |
| Counter-argument to everything | **VLA-0** (A) — "zero modification beats heavy custom heads" |

---

## 7. Research trends (2023 → 2026)

1. **AR → flow matching → back to discrete (diffusion) → counter-swing to AR.** 2023–early 2024 was OpenVLA-style AR tokens; mid 2024–2025 the π-series made flow matching dominant; ICLR 2026 brought discrete diffusion (DDVLA, UDVLA, dVLA, DIVA); and **VLA-0** (2510.13054, NVIDIA 2025) is the counter-swing arguing the simplest AR-over-text recipe already wins.

2. **Decoupling reasoning from control — dual-system and MoE ascendant.** GR00T N1's System-2/System-1 split (Mar 2025) has become reference architecture. **NeurIPS 2025 cemented this**: [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] (Dynamic MoE), [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] (embedded S1-in-S2), [[ThinkAct|NeurIPS-2025-ThinkAct]] (RL visual plans) all appeared in the same conference — and [[VLA-OS|NeurIPS-2025-VLA-OS]]'s controlled study empirically validated Hierarchical > Integrated > Action-Only. Extensions into ICLR 2026: RoboDual, OpenHelix, [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]], [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]], AdaMoE. Open question: where the inter-tier interface lives (token stream vs. latent vs. action chunk).

3. **World models eat VLAs — and the category forks into five sub-patterns.** §5 Category E now distinguishes **E1 auxiliary loss** ([[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[Vid2World|ICLR-2026-Vid2World]], [[Geometry-aware 4D|ICLR-2026-Geometry-4D-Video]], [[DreamVLA|NeurIPS-2025-DreamVLA]], [[VideoVLA|NeurIPS-2025-VideoVLA]]), **E2 data factory** ([[DreamGen|CoRL-2025-DreamGen]], [[ViPRA|ICLR-2026-ViPRA]], "Imitating Generated Videos"), **E3 environment for RL/MPC** ([[Ctrl-World|ICLR-2026-Ctrl-World]], [[WMPO|ICLR-2026-WMPO]], [[WorldGym|ICLR-2026-WorldGym]], RLVR-World), **E4 VAM-as-backbone** (mimic-video, [[Genie Envisioner|ICLR-2026-Genie-Envisioner]], DiT4DiT, S-VAM) and **E5 geometry-first** (Avi, [[Geometry-aware 4D|ICLR-2026-Geometry-4D-Video]]). ICLR 2026 confirmed the empirical wins: WMPO **53→70% real**, Genie-Envisioner 1M-episode scale, ViPRA +16% SIMPLER. **This is now the largest growth area in the ICLR 2026 VLA cohort by paper count.**

4. **3D-foundation-aligned VLAs emerge as a distinct family (new Category L).** ICLR 2026 introduced **at least 5 papers** that train RGB VLAs to align with frozen 3D foundation models — [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] (VGGT alignment, 5.9× data efficiency, LIBERO 98.5%), [[Spatially Guided / ST4VLA|ICLR-2026-Spatially-Guided]] (66→84% SimplerEnv VA), [[FALCON|ICLR-2026-Spatial-to-Actions]] (Kosmos-2 + 1B ESM), [[EquAct|ICLR-2026-EquAct]] (SE(3)-equivariant), [[PA3FF|ICLR-2026-PA3FF]] (part-aware 3D feature field). The pattern bypasses depth-sensor deployment cost while keeping geometric grounding. **[[Seeing Across Views|ICLR-2026-Seeing-Across-Views]]** evaluation companion shows the gap is real — GPT-5 only **56.4%** vs human **91.0%** on multi-view spatial reasoning.

5. **Tokenizer arms race.** FAST → [[FASTER|ICLR-2026-FASTER]] → [[OmniSAT|ICLR-2026-OmniSAT]] → [[HyperVLA|ICLR-2026-HyperVLA]] → [[AutoQVLA|ICLR-2026-AutoQVLA]] → RVQ + DCT variants. Compute/latency wins increasingly come from action-encoding, not generation.

6. **Modality expansion: 3D / tactile / event / depth.** 2025 saw the first wave of native-3D VLAs (**PointVLA**, **Avi**, **DexMove** at ICLR 2026) and native-tactile VLAs (**Tactile-VLA**, **VLA-Touch**, **TaF-VLA**, **OmniVTLA**). **E-VLA** (2026) is the first event-camera VLA. With Category L now separating *foundation-prior-aligned* from *native-sensor* approaches, the two threads can co-exist (use both for contact-rich tasks).

7. **Latent-action / video-pretraining matures into Category M.** LAPA (ICLR 2025) → UniVLA → [[villa-X|ICLR-2026-villa-X]] (PaliGemma 3B + 18-layer ACT-latent + ACT-robot, SIMPLER Google 77.7%, transfers to XHand 12-DoF dexterous w/o dexterous pretrain) → BayesianVLA. **Caveat from [[LBM Co-training|ICLR-2026-LBM-Cotraining]]:** at LBM scale, latent-action variants of human-video co-training do *not* help — the gain comes from text captions, not the latent codebook.

8. **"Zero modification" and efficiency backlash.** **VLA-0**, **SmolVLA**, **RoboMamba**, **FLOWER**, **NORA**, **Lite VLA** argue the field has overbuilt. Expect a 2026 shakeout where simple strong baselines displace many custom-head recipes.

9. **Hybrid AR + diffusion emerges.** **[[HybridVLA|ICLR-2026-HybridVLA]]** (+14–19% over SOTA — confirmed at ICLR 2026), **AR-VLA**, **MMaDA-VLA**, **[[OneTwoVLA|ICLR-2026-OneTwoVLA]]** (adaptive AR-vs-reasoning switching) suggest the pure "AR vs diffusion" framing is ending — the winning recipe may combine both.

### ICRA 2026 developments

ICRA 2026 ([[VLA topic|ICRA-2026-Topic-VLA]], 45 VLA papers; [[Diffusion/Flow topic|ICRA-2026-Topic-Diffusion-Policy]], 46 generative-policy papers) does not add new *architectural families* so much as it shifts the center of gravity along axes the ML venues underweight: **deployment, sensors, and reward**. Three observations matter for the taxonomy above.

First, the conference **ratifies the existing categories rather than redrawing them**. Flow matching (Cat B) is treated as the settled default action head, and the open work is now about *fixing* it — [[FPO|ICRA-2026-RFT-Flow]] makes it RL-improvable from sparse reward (likelihood-free, no sampler change), ACG damps its jitter — rather than proposing alternatives. The dual-system split (Cat F) likewise appears as infrastructure, not novelty, in [[Galaxea + G0|ICRA-2026-Galaxea-G0]], whose real contribution is a *single-embodiment* 500 h dataset that beats cross-embodiment scale in the few-shot regime — a data-side counterpoint to the scaling debate (§8 Q4).

Second, ICRA strongly favors **cheap upgrades to frozen pretrained VLAs over new training recipes**: [[VLA-Reasoner|ICRA-2026-VLA-Reasoner]] adds test-time MCTS lookahead through a world model (Cat G, 22%→41% real OpenVLA); [[LightVLA|ICRA-2026-Token-Pruning]] adds differentiable token pruning that cuts FLOPs *and* raises success (Cat H+I); [[Goal-VLA|ICRA-2026-Goal-VLA]] reaches strong zero-shot via a generated-goal-image interface with no learned action head at all (Cat E/F boundary). This "wrap, don't retrain" posture is the venue's signature.

Third, **sensor grounding is ICRA's single largest cluster**, and its dominant trick is to deliver a non-RGB modality *without requiring the sensor at deployment* — [[FD-VLA|ICRA-2026-FD-VLA]] distills force into a token (Cat J) so an F/T sensor is training-only, the same privileged-distillation move that keeps Category L's 3D grounding RGB-only at inference. The net effect on the architecture picture: the frontier question is migrating from "which action head?" toward "which signals, at what deployment cost, with how little retraining?" — exactly the practitioner framing of §9.

---

## 8. Open architectural questions

1. **Is discrete diffusion strictly better than AR for action decoding, or does the win come from the chunk structure?** [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]], [[DIVA|ICLR-2026-DIVA-Fast-dVLA]], [[dVLA|ICLR-2026-dVLA]] all beat AR baselines, but none has cleanly ablated "discrete diffusion" vs. "parallel chunk prediction at all." VLA-0's strong AR numbers reopen this.

2. **Where should the VLM ↔ action-head interface live?** Options span token stream (VLA-0), cross-attention conditioning (π0), distilled action expert (VITA-VLA), System-2 latent (GR00T), masked-in-sequence (DDVLA). No consensus on which best preserves VLM knowledge while enabling continuous control — Knowledge Insulation (π0.5-KI) suggests this is a first-order design decision.

3. **Can video-generation backbones fully replace VLMs, or is language grounding structurally necessary?** VAM / mimic-video claim yes; every Category G paper implicitly says no. Open benchmark: can a VAM do zero-shot instruction-following on truly novel verbs?

4. **What is the right action representation for cross-embodiment?** AR tokens assume a shared DoF vocabulary (doesn't scale); continuous flow heads need per-embodiment projection; Avi's "predict geometry, solve IK" sidesteps the question. No winner yet — see [[Review-Cross-Embodiment]].

5. **Does reasoning CoT generalize, or does it just memorize traces?** ECoT, MolmoAct, VLA-R1, ACoT-VLA, Vlaser all report gains, but evaluations are on similar train/test distributions. Whether reasoning traces deliver real OOD generalization vs. just chain-lengthening is unresolved.

6. **Is the 13-category taxonomy stable, or will VAMs + hybrid AR+diffusion collapse several categories into one?** If mimic-video / Genie-Envisioner's thesis holds (video backbones replace VLMs — E4) and HybridVLA's thesis holds (AR + diffusion unify — K), 2027 might reduce to 6–7 architectural families, not 13.

7. **Does E1 (auxiliary world-model loss) actually improve the action head, or only the representation?** Cosmos Policy, Vid2World, and Geometry-aware 4D Video all show better video-generation metrics but the *direct* benefit to action prediction (vs. extra regularization on shared features) hasn't been cleanly ablated. Without that ablation, E1 is empirically beneficial but theoretically unclear.

8. **E3 (world model as environment) vs. real-robot RL — when does the WM-to-reality gap kill the win?** WMPO reports **53→70%** on real Franka, but no paper has shown a regime where real-robot RL is impossible and E3 still wins by a clear margin. The empirical line where E3 dominates is unknown.

9. **L (3D-foundation-aligned) vs. J (native 3D sensor) — when each wins.** Spatial Forcing reports 5.9× data efficiency by aligning to VGGT; native-3D Avi reports cross-embodiment wins. No head-to-head at matched data and matched task suite. Practitioners should default to L (cheaper deployment), but the comparison is open.

10. **Does Category M (latent-action) survive the [[LBM Co-training|ICLR-2026-LBM-Cotraining]] verdict?** TRI's controlled study (Feb 2026) found latent-action variants of human-video co-training "do not help at LBM scale." villa-X's strong 2026 results contradict this. The reconciliation — whether it's data scale, latent codebook design, or evaluation distribution — is the open empirical question for the category.

---

## 9. Practical decision guide

If you're shipping a VLA and wondering which family to pick:

1. **Just need a strong baseline fast?** → **VLA-0** (A) or **OpenVLA** (A). Don't overthink it.
2. **Production latency budget (<100 ms)?** → **[[π0.6|PI-pi06]] / [[π0.7|PI-pi07]]** (B) or **Fast-dVLA** (D+H).
3. **Long-horizon tasks or compositional generalization?** → **[[π0.7|PI-pi07]]** (B+F+G) or **GR00T N1.6** (F).
4. **Want interpretability + few-shot adaptation?** → **[[dVLA|ICLR-2026-dVLA]]** (D+G) — discrete diffusion + text CoT in one transformer.
5. **Edge deployment / consumer hardware?** → **SmolVLA** (I), **RoboMamba** (I), **FLOWER** (B+I).
6. **No real robot data for the target?** → **E2** ([[DreamGen|CoRL-2025-DreamGen]] / [[ViPRA|ICLR-2026-ViPRA]] / [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] data factory), **E3** ([[WMPO|ICLR-2026-WMPO]] world model as RL environment), **E4** (mimic-video / VAM-as-backbone), or **E5** (Avi geometry-first).
7. **Contact-rich dex / 3D-critical tasks?** → **Tactile-VLA** / [[DexMove|ICLR-2026-DexMove]] (J), **PointVLA** (J), **[[RFS|ICLR-2026-RFS]]** (B residual). Stack with **L** if you have only RGB sensors but want geometric grounding.
8. **RGB-only deploy but want 3D awareness?** → **L** — [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] (VGGT alignment), [[FALCON|ICLR-2026-Spatial-to-Actions]], [[ST4VLA|ICLR-2026-Spatially-Guided]], [[EquAct|ICLR-2026-EquAct]], [[PA3FF|ICLR-2026-PA3FF]] — 5-10× data efficiency without depth sensors.
9. **Cross-embodiment-first?** → See [[Review-Cross-Embodiment]] — different taxonomy, choose from there. Strong candidates: **M** (latent-action via UniVLA / [[villa-X|ICLR-2026-villa-X]]) or **E5** (geometry-first sidesteps the action-vocabulary problem).
10. **Abundant video data but scarce robot data?** → **M** ([[villa-X|ICLR-2026-villa-X]] latent action, LAPA, UniVLA). **Heed the [[LBM Co-training|ICLR-2026-LBM-Cotraining]] caveat:** at LBM scale, latent variants of human-video may not help — captions might be more valuable.
11. **Want to be on the 2026 research frontier?** → **Discrete diffusion** (D), **World model / VAM** (E — pick a sub-pattern E1–E5), **3D-foundation-aligned** (L), or **Latent-action** (M). All four are active with open problems.

**Don't mix categories thoughtlessly.** Some stack cleanly (A + G; B + F; D + G; H stacks with A or D; **L stacks with any action-head category B/C/D**; **E1 stacks with B/C/D as auxiliary loss**; **M stacks with B for video-pretrained flow matching à la villa-X**). Others conflict (B and D compete for the same action-head slot; **E4 VAM-as-backbone replaces** what A/B/C/D's VLM produces; **E5 geometry-first skips** action token generation entirely).

---

## 10. Sources

arXiv links are inline in §3. For the deepest per-paper treatments:
- **Per-paper reviews:** [[π0.7|Review-pi07]] · [[VLM4VLA|Review-VLM4VLA]]
- **Companion cross-paper reviews:** [[RL for VLA|RL]] · [[VLA Memory|Review-VLA-Memory]] · [[Cross-Embodiment|Review-Cross-Embodiment]]
- **π series evolution:** [[π series evolution|pi-series-evolution]]
- **Surveys:** [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]]

External references consulted:
- ICLR 2026 VLA state-of-the-field blog (Moritz Reuss): https://mbreuss.github.io/blog_post_iclr_26_vla.html
- Efficient VLA survey: https://arxiv.org/abs/2510.17111
- Pure VLA Models — Comprehensive Survey: https://arxiv.org/abs/2509.19012
- Action Tokenization Perspective survey: https://arxiv.org/abs/2507.01925
- VAM position piece (Elvis Nava, Jan 2026): https://www.elvisnava.com/posts/2026_01_06_video_backbones/
- ICRA 2026 VLA Pipelines Workshop: https://icra2026vlapipeline.github.io/

← Back to [[Home]]
