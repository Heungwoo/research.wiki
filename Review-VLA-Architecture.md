# In-Depth Review — VLA Architectures

> Compiled April 2026 · Focus: how VLA policies are *structurally* organized — how the VLM connects to the action generator, what objective trains actions, and where novel research directions sit.

This is the canonical "which architecture should I pick?" cross-paper review. Companion reviews: [[RL for VLA|RL]] · [[VLA Memory|Review-VLA-Memory]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · per-paper: [[Review-pi07]] · [[Review-VLM4VLA]].

---

## 1. Why architecture matters

Two VLAs with the same data and the same VLM backbone can have wildly different capabilities depending on **how the action head is wired in**. The ICLR 2026 / CoRL 2025 / 2024–2026 arXiv landscape now has ten+ distinct architectural directions — some orthogonal, some competing. Picking the wrong one costs you:

- **Inference latency** (AR token-by-token decoding vs. parallel diffusion refinement)
- **Training stability** (action-head gradients corrupting a VLM is a real failure mode — why Knowledge Insulation exists)
- **Sample efficiency** (hierarchical / reasoning-augmented architectures can halve data needs)
- **Cross-embodiment transfer** (tokenizer-centric designs couple tightly to one action space)
- **Deployment cost** (billion-scale video backbones make desktop inference a no-go)

The 2026 question isn't "what's the best VLA?" but **"which architectural family matches my constraints?"** — this page lays out the families.

---

## 2. The 10+ categories at a glance

```mermaid
flowchart TB
  A[A. Autoregressive<br/>action tokens]
  B[B. Flow-matching<br/>action expert]
  C[C. Continuous<br/>diffusion head]
  D[D. Discrete diffusion<br/>in the VLM]
  E[E. World-model /<br/>VAM backbones]
  F[F. Hierarchical /<br/>dual-system / MoE]
  G[G. Reasoning-<br/>augmented CoT]
  H[H. Tokenizer-centric<br/>efficiency]
  I[I. Small / efficient]
  J[J. Sensory-augmented<br/>3D / tactile / event]
  K[K. Hybrid<br/>AR + diffusion]

  CHOICE{What matters most?}
  CHOICE -- simplest LLM-style recipe --> A
  CHOICE -- smooth continuous control --> B
  CHOICE -- multimodal action distribution --> C
  CHOICE -- one unified transformer --> D
  CHOICE -- video-pretrain wins --> E
  CHOICE -- decouple reasoning from servo --> F
  CHOICE -- interpretable / few-shot --> G
  CHOICE -- latency / training cost --> H
  CHOICE -- edge deployment --> I
  CHOICE -- contact-rich / 3D-critical --> J
  CHOICE -- "can't choose" --> K
```

§5 details each category with exemplars, pros, cons, when to pick.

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
| **[[π0.6\|ICLR-2026-pi06]]** | Nov 2025 | B | Gemma3-4B + Knowledge Insulation + optional metadata |
| **[[π0.7\|ICLR-2026-pi07]]** | Apr 2026 | B+F+G | MEM history + subgoal-image world model + metadata CFG |
| **[[RFS\|ICLR-2026-RFS]]** | ICLR 2026 | B | **R**esidual **F**low **S**teering — residual flow head on frozen base |
| **FLOWER** | [2509.04996](https://arxiv.org/abs/2509.04996) / CoRL 2025 | B+I | 950M flow-matching VLA, 200 H100-hr pretrain |
| **[[Genesis AI GENE-26.5\|Review-Genesis-GENE]]** | [genesis.ai blog](https://www.genesis.ai/blog/gene-26-5-advancing-robotic-manipulation-to-human-level) / May 2026 | B+J | Flow-matching unified VLA · 200,000+ h glove+ego+teleop+web · 3 ms / 500 Hz · closed weights · no arXiv |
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
| **[[Cosmos Policy\|ICLR-2026-Cosmos-Policy]]** | ICLR 2026 | E | NVIDIA Cosmos video foundation + control tokens |
| **[[DreamGen\|CoRL-2025-DreamGen]]** | CoRL 2025 | E | Policy training inside video-world-model rollouts |
| **[[Ctrl-World\|ICLR-2026-Ctrl-World]]** | ICLR 2026 | E | Pose-conditioned controllable world model, 20s+ consistency |
| **WorldVLA** | [2506.21539](https://arxiv.org/abs/2506.21539) / 2025 | E | VLA + world model co-training |
| **DreamVLA** | [2507.04447](https://arxiv.org/abs/2507.04447) / 2025 | E+G | Self-reflective; predicts dynamic regions / depth / semantics alongside action |
| **mimic-video (VAM)** | [2512.15692](https://arxiv.org/abs/2512.15692) / 2025 | E | **Replaces** VLM with pretrained video-generation model; order-of-magnitude better sample efficiency |
| **DiT4DiT** | [2603.10448](https://arxiv.org/abs/2603.10448) / 2026 | E | Dual-DiT video-action model; no VLM autoregressive backbone |
| **S-VAM** | [2603.16195](https://arxiv.org/abs/2603.16195) / 2026 | E | Shortcut VAM via self-distilling foresight |
| **Avi** | [2510.21746](https://arxiv.org/abs/2510.21746) / ICLR 2026 | E+J | **Predicts future point cloud**, extracts action via IK — skips action tokens entirely |
| **GR00T N1 / N1.5 / N1.6** | [2503.14734](https://arxiv.org/abs/2503.14734) / 2025 | F | Dual-system: Eagle-2 VLM + DiT; open humanoid foundation |
| **Hi-Robot** | 2025 | F | Hierarchical planner + low-level controller |
| **[[HiMoE-VLA\|ICLR-2026-HiMoE-VLA]]** | ICLR 2026 | F | Hierarchical MoE routing |
| **[[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]]** | ICLR 2026 | F | Unified latent → coordinated humanoid base/arms/hands |
| **AdaMoE** | [2510.14300](https://arxiv.org/abs/2510.14300) / ICLR 2026 | F | Action-specialized MoE; sparsifies dense action expert FFN |
| **OpenHelix** | [2505.03912](https://arxiv.org/abs/2505.03912) / 2025 | F | Open-source dual-system reference model |
| **VITA-VLA** | [2510.09607](https://arxiv.org/abs/2510.09607) / 2025 | F | Distills small action model into a 7B VLM (reverse direction) |
| **ECoT / ECoT-Lite** | Berkeley 2024–2025 | G | Embodied chain-of-thought |
| **[[Hybrid Training\|ICLR-2026-Hybrid-Training]]** | ICLR 2026 | G | Makes ECoT skippable at deployment |
| **MolmoAct** | [2508.07917](https://arxiv.org/abs/2508.07917) / AllenAI 2025 | G | "Action Reasoning Models"; reason in 3D before acting |
| **Vlaser** | [2510.11027](https://arxiv.org/abs/2510.11027) / ICLR 2026 | G | Vlaser-6M dataset; synergistic embodied reasoning |
| **CoT-VLA** | CVPR 2025 | G+K | Visual CoT for VLAs (arguably hybrid AR+diffusion) |
| **CoA-VLA** | ICCV 2025 | G | Chain-of-Affordance |
| **ACoT-VLA** | [2601.11404](https://arxiv.org/abs/2601.11404) / CVPR 2026 | G | Action-CoT with Explicit + Implicit Reasoners |
| **VLA-R1** | [2510.01623](https://arxiv.org/abs/2510.01623) / 2025 | G | R1-style RL over reasoning + execution |
| **[[Steerable Policies\|Review-Steerable-Policies]]** | [2602.13193](https://arxiv.org/abs/2602.13193) / Feb 2026 | F+G | **5-level steering vocabulary** (subtask + atomic motion + point + trace + hybrid) replaces NL-only S2/S1 interface; backbone-agnostic on OpenVLA + π0.5; off-the-shelf Gemini ICL drives the policy without high-level fine-tune |
| **[[TraceVLA\|(ICLR-2025)]]** | [2412.10345](https://arxiv.org/abs/2412.10345) | G | Visual trace prompting |
| **[[Embodied-R1\|ICLR-2026-Embodied-R1]]** | ICLR 2026 | G | R1 RL on pointing primitives |
| **[[InstructVLA\|ICLR-2026-InstructVLA]]** | ICLR 2026 | G | VLA instruction tuning; VLA-IT 650K |
| **[[FASTER\|ICLR-2026-FASTER]]** | ICLR 2026 | H | RVQ + DCT loss action tokens |
| **[[OmniSAT\|ICLR-2026-OmniSAT]]** | ICLR 2026 | H | B-spline action tokens |
| **[[HyperVLA\|ICLR-2026-HyperVLA]]** | ICLR 2026 | H | Hypernetwork action decoder |
| **[[AutoQVLA\|ICLR-2026-AutoQVLA]]** | ICLR 2026 | H | Channel-aware quantization |
| **TinyVLA** | [2409.12514](https://arxiv.org/abs/2409.12514) | I | Small data-efficient VLA |
| **SmolVLA** | [2506.01844](https://arxiv.org/abs/2506.01844) / HF-LeRobot 2025 | I | <0.5B params, single-GPU training |
| **RoboMamba** | [2406.04339](https://arxiv.org/abs/2406.04339) | I | Mamba SSM backbone; 0.1% policy-head params |
| **NORA** | [2504.19854](https://arxiv.org/abs/2504.19854) / 2025 | I | Small generalist VLA on Qwen-2.5-VL-3B |
| **Lite VLA** | [2511.05642](https://arxiv.org/abs/2511.05642) / 2025 | I | CPU-bound edge deployment |
| **ChatVLA** | [2502.14420](https://arxiv.org/abs/2502.14420) | I | Unified multimodal understanding + control |
| **CogACT** | [2411.19650](https://arxiv.org/abs/2411.19650) | I+F | Cognition + action synergy |
| **SpatialVLA** | RSS 2025 | J+I | 3D Egocentric Position Encoding + Adaptive Spatial Grids |
| **PointVLA** | [2503.07511](https://arxiv.org/abs/2503.07511) / 2025 | J | 3D point-cloud features injected into frozen VLA |
| **GeoVLA** | [2508.09071](https://arxiv.org/abs/2508.09071) / 2025 | J | Parallel 2D VLM + Point Embedding Network |
| **Tactile-VLA** | [2507.09160](https://arxiv.org/abs/2507.09160) | J | Tactile + π0-style backbone + hybrid position-force |
| **VLA-Touch** | [2507.17294](https://arxiv.org/abs/2507.17294) | J | Pretrained tactile-language + diffusion controller |
| **TaF-VLA** | [2601.20321](https://arxiv.org/abs/2601.20321) / 2026 | J | Tactile + 6-axis force/torque |
| **OmniVTLA** | [2508.08706](https://arxiv.org/abs/2508.08706) / 2025 | J | Vision-Tactile-Language-Action |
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

### 4.2 World-model / VAM coupling

```mermaid
flowchart LR
  subgraph VLM_aug[VLM + auxiliary world model]
    V1[current obs] --> VLM1[VLM]
    VLM1 --> AE[action expert]
    VLM1 -.aux loss.-> WM[future frame pred]
  end
  subgraph VAM[Video-Action Model — VLM replaced]
    V2[obs + language] --> VID[video-gen backbone<br/>pretrained on web video]
    VID --> Dec[small action decoder]
  end
  subgraph Geom[Geometry-first — Avi]
    V3[obs + language] --> PC[predict future point cloud]
    PC -- inverse kinematics --> Act[action]
  end
```

Three progressively more aggressive claims: (1) world model as *auxiliary*; (2) world/video model *replaces* the VLM; (3) predict geometry and solve for action — skip action generation entirely.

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
- **Exemplars:** **π0 → π0.5 → π0.6 → π0.7** (canonical), **RFS** (residual), **FLOWER** (efficient 950M). **NeurIPS 2025 additions:** **[[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]]** (PI Spotlight — the published training recipe that enables this category to coexist with a VLM), **[[Real-Time Chunking|NeurIPS-2025-Real-Time-Chunking]]** (async chunk inpainting for boundary smoothness), **[[ReinFlow|NeurIPS-2025-ReinFlow]]** (learnable noise injection → RL-trainable flow policies).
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

### Category E — World-model-based / VAM backbones
- **Mechanism:** Predict future observations (frames, point clouds, latents); derive actions via inverse dynamics, imitation of imagined rollouts, or joint generation. Sub-patterns:
  - *Auxiliary world model* (Cosmos Policy, DreamVLA, WorldVLA, Unified Diffusion VLA)
  - *VLM replaced by video-generation backbone* = **VAM** (mimic-video, DiT4DiT, S-VAM, [[VideoVLA|NeurIPS-2025-VideoVLA]])
  - *Predict geometry, solve for action* (Avi — future point cloud → IK)
- **Exemplars:** **[[Cosmos Policy|ICLR-2026-Cosmos-Policy]]**, **[[DreamGen|CoRL-2025-DreamGen]]**, **[[Ctrl-World|ICLR-2026-Ctrl-World]]**, **WorldVLA**, **mimic-video**, **DiT4DiT**, **S-VAM**, **Avi**. **NeurIPS 2025 additions:** **[[DreamVLA|NeurIPS-2025-DreamVLA]]** (multi-modal world-knowledge forecasting — depth + geom + seg + dynamic-region mask), **[[VideoVLA|NeurIPS-2025-VideoVLA]]** (the VAM instance at NeurIPS 2025 — joint action + video generation), SAMPO (scale-wise AR), OSVI-WM (one-shot visual imitation via world model), RLVR-World (RL for world-model quality).
- **Pros:** ✅ Exploits internet-scale video pretraining · ✅ strong novel-scene generalization · ✅ explicit physical reasoning · ✅ can bootstrap with zero real robot data (sim-to-real).
- **Cons:** ❌ Expensive to train / run (frame generation at inference) · ❌ action extraction from frames is non-trivial · ❌ long-horizon drift.
- **Pick when:** No robot data for the target, or you want video-pretraining advantages.

### Category F — Hierarchical / dual-system / MoE
> 📖 Deeper treatment of the **cognitive framing** (Kahneman → Bengio → Chiriatti, Figure Helix-02, Sharpa CraftNet, ~26 dual/triple-system papers): see [[Review: System 0 / 1 / 2 for Humanoids|Review-System-0-1-2]].

- **Mechanism:** Decompose the policy into asynchronous components: slow System 2 VLM for planning + fast System 1 for control, optionally with sparse mixture-of-experts in either.
- **Exemplars:** **GR00T N1/N1.5/N1.6**, **Hi-Robot**, **[[π0.5|CoRL-2025-pi05]]** / **[[π0.7|ICLR-2026-pi07]]** (subtask + action expert), **[[HiMoE-VLA|ICLR-2026-HiMoE-VLA]]**, **[[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]**, **AdaMoE**, **RoboDual**, **OpenHelix**, **VITA-VLA** (reverse distillation), **[[Steerable Policies|Review-Steerable-Policies]]** (Feb 2026 — replaces NL S2/S1 interface with a 5-level multi-modal command vocabulary). **NeurIPS 2025 additions:** **[[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]]** (S1 *embedded inside* S2 via shared parameters, not cascaded), **[[ChatVLA-2|NeurIPS-2025-ChatVLA-2]]** (Dynamic MoE that routes reasoning vs. action), **[[ThinkAct|NeurIPS-2025-ThinkAct]]** (NVIDIA — MLLM plans rewarded via RL, compressed to visual latent for action head), **[[VLA-OS|NeurIPS-2025-VLA-OS]]** (controlled study that validates Hierarchical > Integrated > Action-Only).
- **Pros:** ✅ Decouples control frequency from reasoning frequency · ✅ capacity scaling via sparse experts · ✅ best empirical results on long-horizon tasks.
- **Cons:** ❌ Coordination between systems is finicky · ❌ sparsity training is unstable · ❌ MoE memory footprint · ❌ hand-designed inter-tier interface.
- **Pick when:** Long-horizon / multi-embodiment / you can afford the coordination complexity.

### Category G — Reasoning-augmented (CoT)
- **Mechanism:** Emit natural-language or symbolic intermediate tokens (plans, affordances, trajectory sketches, point-traces) before or alongside action tokens.
- **Exemplars:** **ECoT / ECoT-Lite**, **[[Hybrid Training|ICLR-2026-Hybrid-Training]]**, **CoT-VLA**, **[[Embodied-R1|ICLR-2026-Embodied-R1]]**, **[[InstructVLA|ICLR-2026-InstructVLA]]**, **MolmoAct**, **Vlaser**, **VLA-R1**, **CoA-VLA**, **ACoT-VLA**, **TraceVLA**, **[[dVLA|ICLR-2026-dVLA]]** (CoT channel), **[[Steerable Policies|Review-Steerable-Policies]]** (CoT reasoner emits grounded steering primitives — points / traces — alongside text rationales). **NeurIPS 2025 additions:** **[[Chain-of-Action|NeurIPS-2025-Chain-of-Action]]** (ByteDance — backward trajectory AR from goal keyframe), **[[ThinkAct|NeurIPS-2025-ThinkAct]]** (RL-shaped MLLM plans as visual latent), **Robot-R1** (R1-style RL on keypoint reasoning — 7B beats GPT-4o on low-level spatial), **[[DreamVLA|NeurIPS-2025-DreamVLA]]** (multi-modal forecasting as implicit CoT).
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
- **Exemplars:** **TinyVLA** (2409.12514), **SmolVLA** (<0.5B), **RoboMamba** (SSM), **FLOWER** (950M flow-matching), **NORA** (Qwen-2.5-VL-3B), **Lite VLA** (CPU edge), **ChatVLA**, **CogACT**. **NeurIPS 2025 additions:** **CogVLA** ([2508.21046](https://arxiv.org/abs/2508.21046) — FiLM-based instruction-driven routing + token pruning; 97.4% LIBERO, 2.5× training / 2.8× inference speedup over OpenVLA).
- **Pros:** ✅ Deployable on edge / consumer HW · ✅ democratizes research · ✅ fast iteration.
- **Cons:** ❌ Performance gap on hardest tasks · ❌ less cross-embodiment headroom.
- **Pick when:** Edge deployment, consumer robot, or limited GPU budget.

### Category J — Sensory-augmented (3D / tactile / event)
- **Mechanism:** Modify the *input side*, not the action decoder — add point clouds, tactile, event cameras, or depth.
- **Exemplars (3D):** **SpatialVLA**, **PointVLA**, **GeoVLA**, **Avi** (also E), **BridgeVLA** (NeurIPS 2025 — projects 3D to multi-view 2D heatmaps for unified I/O). **(Tactile/Force):** **Tactile-VLA**, **VLA-Touch**, **TaF-VLA**, **OmniVTLA**. **(Event):** **E-VLA**. **(Depth):** AugVLA-3D.
- **Pros:** ✅ Unlocks contact-rich manipulation · ✅ better geometric grounding · ✅ closer to real robot sensing stack.
- **Cons:** ❌ Extra sensor pipelines + data collection · ❌ less internet-pretraining benefit for non-RGB modalities · ❌ harder to scale cross-embodiment.
- **Pick when:** Contact-rich / 3D-critical tasks where RGB+language alone fails.

### Category K — Hybrid AR + diffusion
- **Mechanism:** Combine autoregressive next-token prediction with diffusion denoising in a single policy — interleave the two objectives or ensemble their outputs.
- **Exemplars:** **HybridVLA** (diffusion interleaved into AR; +14–19% over SOTA), **AR-VLA** (AR over continuous action chunks), **MMaDA-VLA**, **"Unifying Diffusion and Autoregression"** (ICLR 2026 OpenReview H1KDMNOKQn).
- **Pros:** ✅ Captures multimodal distribution (diffusion) without giving up token-level training (AR) · ✅ action-ensemble improves robustness.
- **Cons:** ❌ Architectural complexity · ❌ two objectives to tune · ❌ unclear when to pick over A or D alone.
- **Pick when:** You already have AR baseline and want diffusion's multimodality without migrating.

### Bonus: Latent-action / Perceiver / Q-former
- **Mechanism:** Extract **latent action tokens** from unlabeled video, then ground them to robot actions — cleanly decouples "what" (latent) from "how" (per-embodiment decoder).
- **Exemplars:** **LAPA** (ICLR 2025), **UniVLA** (latent actions), **villa-X**, **LatBot**, **BayesianVLA** (Perceiver-resampler Latent Action Queries + PMI loss).
- **Pros:** ✅ Unsupervised pretraining from web video · ✅ cross-embodiment transfer (see [[Review-Cross-Embodiment]] §4.10) · ✅ strong sample efficiency (UniVLA ~1/20 compute vs. OpenVLA).
- **Cons:** ❌ Latent quality is the ceiling · ❌ fine-grained contact often doesn't fit · ❌ task-centric latents collapse on busy but task-irrelevant video.
- **Pick when:** You have abundant video but limited robot data.

---

## 6. Cross-axis comparison

| Axis | Best in class |
|---|---|
| Simplest recipe | **VLA-0** (A) — actions as text; **SmolVLA** (I) |
| Lowest inference latency | **π0.6 / π0.7** (B) — 63 ms on H100; **Fast-dVLA** (D+H) — catching up |
| Most accurate on LIBERO | **Discrete Diffusion VLA** (D) — 96.3%; **VLA-0** (A) — competitive |
| Strongest zero-shot cross-embodiment | **π0.7** (B+F+G) — UR5e laundry ≈ expert teleop |
| Best long-horizon | **[[π0.7|ICLR-2026-pi07]]** / **GR00T N1.6** (F+G) · air-fryer compositional generalization |
| Best interpretability | **dVLA** (D+G) — text CoT + future frames + action in one pass |
| Best contact-rich | **Tactile-VLA** / **TaF-VLA** (J) · **[[RFS|ICLR-2026-RFS]]** (B residual) |
| Lowest training cost | **FLOWER** (B+I) — 200 H100-hr pretrain |
| Edge deployment | **RoboMamba** (I) · **Lite VLA** (I) · **SmolVLA** (I) |
| Most data-efficient | **UniVLA** latent (bonus) — 1/20 compute vs OpenVLA |
| Counter-argument to everything | **VLA-0** (A) — "zero modification beats heavy custom heads" |

---

## 7. Research trends (2023 → 2026)

1. **AR → flow matching → back to discrete (diffusion) → counter-swing to AR.** 2023–early 2024 was OpenVLA-style AR tokens; mid 2024–2025 the π-series made flow matching dominant; ICLR 2026 brought discrete diffusion (DDVLA, UDVLA, dVLA, DIVA); and **VLA-0** (2510.13054, NVIDIA 2025) is the counter-swing arguing the simplest AR-over-text recipe already wins.

2. **Decoupling reasoning from control — dual-system and MoE ascendant.** GR00T N1's System-2/System-1 split (Mar 2025) has become reference architecture. **NeurIPS 2025 cemented this**: [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] (Dynamic MoE), [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] (embedded S1-in-S2), [[ThinkAct|NeurIPS-2025-ThinkAct]] (RL visual plans) all appeared in the same conference — and [[VLA-OS|NeurIPS-2025-VLA-OS]]'s controlled study empirically validated Hierarchical > Integrated > Action-Only. Extensions into ICLR 2026: RoboDual, OpenHelix, [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]], [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]], AdaMoE. Open question: where the inter-tier interface lives (token stream vs. latent vs. action chunk).

3. **World models eat VLAs.** [[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[DreamGen|CoRL-2025-DreamGen]], WorldVLA augment with future-frame prediction. **NeurIPS 2025 deepened this**: [[DreamVLA|NeurIPS-2025-DreamVLA]] forecasts structured multi-modal world knowledge (depth + geom + seg + dynamic regions), [[VideoVLA|NeurIPS-2025-VideoVLA]] is the NeurIPS VAM instance (joint action + video DiT), plus SAMPO, OSVI-WM, RLVR-World and the EWM workshop. **mimic-video / VAM** (Dec 2025) goes further and *replaces* the VLM with a video-generation backbone. **Avi** (Oct 2025) replaces action tokens with predicted point-cloud geometry. This is the most active architectural frontier going into 2026.

4. **Tokenizer arms race.** FAST → [[FASTER|ICLR-2026-FASTER]] → [[OmniSAT|ICLR-2026-OmniSAT]] → [[HyperVLA|ICLR-2026-HyperVLA]] → [[AutoQVLA|ICLR-2026-AutoQVLA]] → RVQ + DCT variants. Compute/latency wins increasingly come from action-encoding, not generation.

5. **Modality expansion: 3D / tactile / event / depth.** 2025 saw the first wave of native-3D VLAs (**PointVLA**, **SpatialVLA**, **GeoVLA**, **Avi**) and native-tactile VLAs (**Tactile-VLA**, **VLA-Touch**, **TaF-VLA**, **OmniVTLA**). **E-VLA** (2026) is the first event-camera VLA. Expect 2026 to merge 3D + tactile + proprioception into sensor-agnostic VLAs.

6. **"Zero modification" and efficiency backlash.** **VLA-0**, **SmolVLA**, **RoboMamba**, **FLOWER**, **NORA**, **Lite VLA** argue the field has overbuilt. Expect a 2026 shakeout where simple strong baselines displace many custom-head recipes.

7. **Hybrid AR + diffusion emerges.** **HybridVLA** (+14–19% over SOTA), **AR-VLA**, **MMaDA-VLA** suggest the pure "AR vs diffusion" framing is ending — the winning recipe may combine both.

---

## 8. Open architectural questions

1. **Is discrete diffusion strictly better than AR for action decoding, or does the win come from the chunk structure?** [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]], [[DIVA|ICLR-2026-DIVA-Fast-dVLA]], [[dVLA|ICLR-2026-dVLA]] all beat AR baselines, but none has cleanly ablated "discrete diffusion" vs. "parallel chunk prediction at all." VLA-0's strong AR numbers reopen this.

2. **Where should the VLM ↔ action-head interface live?** Options span token stream (VLA-0), cross-attention conditioning (π0), distilled action expert (VITA-VLA), System-2 latent (GR00T), masked-in-sequence (DDVLA). No consensus on which best preserves VLM knowledge while enabling continuous control — Knowledge Insulation (π0.5-KI) suggests this is a first-order design decision.

3. **Can video-generation backbones fully replace VLMs, or is language grounding structurally necessary?** VAM / mimic-video claim yes; every Category G paper implicitly says no. Open benchmark: can a VAM do zero-shot instruction-following on truly novel verbs?

4. **What is the right action representation for cross-embodiment?** AR tokens assume a shared DoF vocabulary (doesn't scale); continuous flow heads need per-embodiment projection; Avi's "predict geometry, solve IK" sidesteps the question. No winner yet — see [[Review-Cross-Embodiment]].

5. **Does reasoning CoT generalize, or does it just memorize traces?** ECoT, MolmoAct, VLA-R1, ACoT-VLA, Vlaser all report gains, but evaluations are on similar train/test distributions. Whether reasoning traces deliver real OOD generalization vs. just chain-lengthening is unresolved.

6. **Is the 10-category taxonomy stable, or will VAMs + hybrid AR+diffusion collapse several categories into one?** If mimic-video's thesis holds (video backbones replace VLMs) and HybridVLA's thesis holds (AR + diffusion unify), 2027 might reduce to 4–5 architectural families, not 10.

---

## 9. Practical decision guide

If you're shipping a VLA and wondering which family to pick:

1. **Just need a strong baseline fast?** → **VLA-0** (A) or **OpenVLA** (A). Don't overthink it.
2. **Production latency budget (<100 ms)?** → **[[π0.6|ICLR-2026-pi06]] / [[π0.7|ICLR-2026-pi07]]** (B) or **Fast-dVLA** (D+H).
3. **Long-horizon tasks or compositional generalization?** → **[[π0.7|ICLR-2026-pi07]]** (B+F+G) or **GR00T N1.6** (F).
4. **Want interpretability + few-shot adaptation?** → **[[dVLA|ICLR-2026-dVLA]]** (D+G) — discrete diffusion + text CoT in one transformer.
5. **Edge deployment / consumer hardware?** → **SmolVLA** (I), **RoboMamba** (I), **FLOWER** (B+I).
6. **No real robot data for the target?** → **VAM** (E — mimic-video), **DreamGen** (E), or **Avi** (E+J).
7. **Contact-rich dex / 3D-critical tasks?** → **Tactile-VLA** (J), **PointVLA** (J), **[[RFS|ICLR-2026-RFS]]** (B residual).
8. **Cross-embodiment-first?** → See [[Review-Cross-Embodiment]] — different taxonomy, choose from there.
9. **Want to be on the 2026 research frontier?** → **Discrete diffusion** (D) or **VAM** (E). Both are active and both have open problems.

**Don't mix categories thoughtlessly.** Some stack cleanly (A + G; B + F; D + G; H stacks with A or D). Others conflict (B and D compete for the same action-head slot; VAMs replace what A/B/C/D produce).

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
