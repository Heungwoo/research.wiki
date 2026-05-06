# VLA / Manipulation Research Wiki

A living survey of recent papers on **Vision-Language-Action (VLA) models** and **robot manipulation**, organized by venue and in-depth cross-paper reviews.

## Two ways to browse

Every paper is reachable from **both axes** — by conference or via an in-depth cross-paper review. Pick whichever matches your question.

## 1. By conference

| Venue | Description | Status |
|---|---|---|
| [[ICLR]] | International Conference on Learning Representations | 2026 survey live |
| [[NeurIPS]] | Neural Information Processing Systems | **2025 survey live** 🆕 |
| [[ICML]] | International Conference on Machine Learning | placeholder |
| [[CVPR]] | Computer Vision and Pattern Recognition | **2025 survey live** 🆕 |
| [[CoRL]] | Conference on Robot Learning | 2025 survey live |
| [[IROS]] | International Conference on Intelligent Robots and Systems | **2025 survey live** 🆕 |

## 2. 📖 In-depth reviews

Long-form, numbers-heavy walkthroughs with full results tables, ablations, and limitations. Each review goes deeper than the per-paper summary pages — use these when you want the *how* and *why*, not just the *what*.

### ML foundations (basic building-block reviews) 🆕

Primer-level reviews of the transformer building blocks that every modern VLA/VLM is built on. Each page pairs a textbook-style taxonomy with a *concrete mapping to what Qwen3 / Qwen3.5 and the major VLAs actually use* — the details are too granular for the architecture reviews but too important to leave implicit.

| Review | Scope |
|---|---|
| **[[ML Foundations\|ML]]** 🆕 | Hub page. Two entries (attention, normalization) with the VLA/Qwen3 mapping table. |
| **[[Attention Variants\|ML-Attention]]** 🆕 | Full / causal / bidirectional / sliding-window / cross-attention / GQA-MQA-MHA / linear / **gated (Gated DeltaNet, Qwen3.5)** / QK-Norm. Concrete: **Qwen3 = GQA + QK-Norm**, **Qwen3.5 = 3:1 Gated DeltaNet : Gated Attention hybrid**, **π = same-stack MoE + prefix-KV + block-causal**, **GR00T = cross-attn + AlternateVLDiT**, **DDVLA = bidirectional on action span**. |
| **[[Normalization Variants\|ML-Normalization]]** 🆕 | BatchNorm / LayerNorm / RMSNorm / GroupNorm / InstanceNorm / AdaLN(-Zero) / **adaptive RMSNorm** / **QK-Norm** / FiLM; pre-norm vs post-norm. Concrete: **Qwen3 = pre-RMSNorm + per-head QK-Norm**, **GR00T N1.6/N1.7 = `vlln` LayerNorm (+ `vl_self_attention` in N1.7)**, **π0.7 = adaptive RMSNorm for timestep injection**, **RDT-1B = rejects AdaLN**. |

### Cross-paper reviews (topic landings)

| Review | Scope |
|---|---|
| **[[VLA Architectures\|Review-VLA-Architecture]]** | Traditional AR / flow-matching / continuous diffusion / discrete diffusion / world-model / dual-system + MoE / reasoning-augmented / tokenizer-centric / small-efficient / 3D-tactile-event — **10+ categories** covering ~60 papers. The canonical "what architecture should I pick?" review. |
| **[[VLM↔Action Connection\|Review-VLM-Action-Connection]]** 🆕 | *How* the VLM connects to the action expert — KV-sharing (π-series), cross-attention (GR00T / RDT-1B / ST4VLA), latent tokens (ThinkAct / RoboDual), FiLM (CogVLA), shared parameters (Fast-in-Slow), unified stream (VLA-0 / DDVLA), outside-VLM adapters (RFS / VITA-VLA / RTC). **7 mechanisms**, with specific layer/head-dim details. |
| **[[VLA Attention Architectures\|Review-VLA-Attention]]** 🆕 | **Per-family attention deep dive** — π series (same-stack MoE + **conditional block-causal**, with corrected π0.5 = global bidir + π0.7 conditional fallback per Appendix B), GR00T N1→N1.7 (separate DiT cross-attn + AlternateVLDiT + `vlln`/`vl_self_attention` evolution), StarVLA (4 head variants on Qwen2.5/3-VL/3.5), NORA / Qwen-VL (windowed ViT + causal LLM + M-RoPE inheritance). Includes block-causal vs causal vs prefix-LM vs bidir mask diagrams, full mermaid topology per family, and a master comparison table. |
| **[[System 0 / 1 / 2 for Humanoids\|Review-System-0-1-2]]** 🆕 | The Kahneman-style cognitive trichotomy applied to humanoid manipulation. Origin trace (Kahneman 2011 → Bengio NeurIPS 2019 → **Chiriatti et al., Nature Human Behaviour 2024** for "System 0"). The two industry stacks that publicly insist on a 3-tier S0/S1/S2 stack — **Figure Helix-02** (Jan 2026, 1 kHz 10M-param balance prior) and **Sharpa CraftNet** (CES 2026, 100 Hz tactile fingertip layer) — and why they define System 0 incompatibly. ~18 academic dual-system + 8 triple-system papers cross-tabulated by S2/S1/S0 mechanism. |
| **[[RL for VLA\|RL]]** | Reinforcement learning for VLAs — residual RL, RL-token interface, outcome-conditioned (RECAP), world-model RFT, stage-aware, VLM-as-reward, reasoning-token RL, scaling infrastructure. **8 categories**, 10+ papers. |
| **[[VLA Memory Architectures\|Review-VLA-Memory]]** | MEM (π0.6/0.7) / MemoryVLA / HAMLET / MemER / SAM2Act+ and 13 others — **6 categories** with pros/cons and a practical decision guide. |
| **[[Cross-Embodiment Training\|Review-Cross-Embodiment]]** | X-VLA / XR-1 / UniVLA / X-Sim / DexUMI / Gemini Robotics 1.5 / GR00T / π0.7 and 19 others — **7 categories** from unified-token to scale+prompt, with AnyBody as the falsifier for novel-morphology claims. |
| **[[Goal-Image-Conditioned VLAs\|Review-Goal-Image-Conditioning]]** 🆕 | 15-paper cross-paper review comparing every 2023–2026 goal / subgoal / future-frame conditioned VLA against **π0.7's BAGEL-14B subgoal-image recipe**. Four design axes (source / consumption / granularity / cadence), five mechanism clusters (editing-diffusion SuSIE/GR-MG · text-to-video + inv-dynamics UniPi/HiP/VLP/RoboDreamer · human-video cross-attention Gen2Act · unified co-generation CoT-VLA/dVLA/UDVLA/VideoVLA/GR-1-2/Chain-of-Action · **foundation-world-model-as-prompt π0.7**). Why π0.7's dropout + CFG + block-causal + async-4s recipe is the *loosest-coupled* goal-image VLA to date. |
| **[[Dexterous 5-Finger Manipulation\|Review-Dexterous-Manipulation]]** 🆕 | **2024→2026-focused** review of 70+ papers across RL + VLA + foundation-grasp + bimanual + tactile + compliant-hand approaches. Dedicated sections on RSS 2025 (Dex1B, DexterityGen, Dexonomy, LEAP v2, RUKA, DOGlove), foundation RL controllers, billion-scale datasets, and industry deployments (Figure Helix-02's 4-min dishwasher demo, Gemini Robotics, π0.5/π0.7). Pre-2024 compressed to a 6-paper background appendix. Key thesis: **RL is still the dex core even in the VLA era**. |

### Per-paper reviews (deep-dives)

| Review | Paper |
|---|---|
| **[[π0.7 long-form\|Review-pi07]]** | Physical Intelligence's Apr 2026 steerable generalist — full architecture, all accuracy tables, ablations, limitations. |
| **[[π0.6 long-form\|Review-pi06]]** | The Nov 2025 production baseline — Gemma3-4B + KI + metadata. Model-card figures + all static/mobile/generalization numbers + π0.6 → π*0.6 → π0.7 delta table. |
| **[[Fast-in-Slow long-form\|Review-Fast-in-Slow]]** | NeurIPS 2025 embedded-dual-system VLA — S1 is the **last 2 transformer blocks** of the VLM, repurposed. Paper figure + RLBench / real-robot tables + all ablations (shared-block count, 1:4 frequency ratio, dual loss components). **117.7 Hz control**, +8% sim / +11% real. |
| **[[Discrete Diffusion VLA long-form\|Review-Discrete-Diffusion-VLA]]** | ICLR 2026 flagship for unified token stream (Cat D). Paper figures + full LIBERO (**96.3% avg**) + SimplerEnv (**71.2% Fractal / 54.2% Bridge**) tables + ablations (adaptive decoding +1.8%, secondary re-masking, temperature schedule, OOD preservation). **12 forward passes → 2× AR speedup** at comparable continuous-diffusion latency. The direct alternative to π-series flow matching. |
| **[[GR00T series (N1 → N1.7)\|Review-GR00T-Series]]** 🆕 | NVIDIA's 4-release humanoid VLA lineage (Mar 2025 – Apr 2026). **Code-level** dissection of the VLM→DiT connection evolution: N1's `select_layer=12` mid-layer tap, N1.6's `vlln` LayerNorm + `AlternateVLDiT` (RDT-1B-style alternating image/text), N1.7's new `vl_self_attention` + Qwen3-VL backbone. Per-version tables on VLM backbone / DiT depth / data / benchmarks / license. **N1.7 flips to Apache-2.0 weights** — first commercial-grade open generalist humanoid VLA. |
| **[[Steerable Policies long-form\|Review-Steerable-Policies]]** 🆕 | Berkeley + Stanford + PI · Feb 2026 · [arXiv 2602.13193](https://arxiv.org/abs/2602.13193). **NL is a leaky S2/S1 interface** — replace it with a 5-level steering vocabulary (subtask + atomic motion + pixel point + gripper trace + hybrid), auto-generated by a Gemini labeler. Backbone-agnostic on **OpenVLA (AR)** and **π0.5 (flow-matching)**. Two control modes: fine-tuned CoT reasoner emitting grounded primitives, and **off-the-shelf Gemini API ICL** with zero high-level fine-tune. Beats ECoT, ECoT-Lite, OpenVLA, π0.5, SayCan-like baseline on Bridge WidowX. Different "steerable" axis from π0.7 — orthogonal and stackable. |
| **[[VLM4VLA long-form\|Review-VLM4VLA]]** | The "VLM score ≠ VLA performance" paper — 9 VLM backbones × 3 benchmarks with full tables, 7 auxiliary-task ablations. |
| **[[LBM Co-training Study (TRI) long-form\|Review-LBM-Cotraining]]** 🆕 | TRI's Feb 2026 controlled study of co-training data modalities × training strategies for LBMs. **89 policies · 4,000h data · 50M VL · 58k sim + 2,835 real rollouts**. Verdicts that overturn 2025 folk wisdom: VL data + cross-embodiment dominate; **discrete action tokens (FAST/VQ-VAE) and CoT-at-inference do not help** at LBM scale; cross-embodiment data should be **phase-1-only**; robot-only training erodes MMBench/GQA. The empirical companion to [[Knowledge Insulation\|NeurIPS-2025-Knowledge-Insulation]] (gradient-routing) on the data side. |

## 3. Series evolution

- **[[π series evolution\|pi-series-evolution]]** — π0 → π0.5 → π0.6 → π*0.6 → π0.7 side-by-side on model / data / training. The π series is the production baseline most 2026 VLA papers compare against.

## Latest surveys

- **[[ICLR 2026 — VLA & Manipulation Survey|ICLR-2026-VLA-Manipulation-Survey]]** *(April 2026)*
  Five categories — VLA architecture, data, training approaches, dexterous manipulation, RL for VLA — plus 8 trend analyses and per-paper appendix entries (~37 papers).
- **[[CoRL 2025 — VLA & Manipulation Survey|CoRL-2025-VLA-Manipulation-Survey]]** *(compiled in retrospect)*
  Seven sections plus a CoRL 2025 → ICLR 2026 lineage map. Covers the π0.5 flagship + 14 standout papers (awards, DSRL, DreamGen, DexUMI, …).
- 🆕 **[[NeurIPS 2025 — VLA & Manipulation Survey|NeurIPS-2025-VLA-Manipulation-Survey]]** *(compiled in retrospect)*
  33 confirmed VLA papers across 9 categories. Flagship: **Knowledge Insulation** (PI Spotlight — the published recipe that bridges π0.5 → π0.6 → π0.7). Includes a **CoRL 2025 → NeurIPS 2025 → ICLR 2026 lineage map**.
- 🆕 **[[IROS 2025 — VLA & Manipulation Survey|IROS-2025-VLA-Manipulation-Survey]]** *(compiled in retrospect)*
  1,991 accepted main-track papers (Hangzhou, Oct). 7 categories: VLA architecture / real-robot deployment / dexterous / mobile / humanoid / data+benchmarks / teleoperation hardware. Flagship: **AgiBot World Colosseo** (1M+ trajectories, Best Paper Finalist) + **Neural MP** (Best Student Paper). Positions IROS as the hardware-deployment companion to the CoRL/NeurIPS/ICLR triad.
- 🆕 **[[CVPR 2025 — VLA & Manipulation Survey|CVPR-2025-VLA-Manipulation-Survey]]** *(compiled in retrospect)*
  2,878 accepted of 13,008 (Nashville, June). 19 VLA/manipulation papers in 7 buckets. No VLA paper won a top award; closest distinctions: **RoboSpatial** (Oral), **OmniManip** / **DexGrasp Anything** (Highlights). Flagship bridge: **CoT-VLA** → ICLR 2026 **[[dVLA|ICLR-2026-dVLA]]** (visual CoT matures into discrete-diffusion decoding). CVPR is the **perception-first** companion to the ML-venue triad — 3D VLAs, spatial reasoning, grounding masks, visual CoT.

## What's new

*Most recent additions — newest first.*

- 🆕 **[[LBM Co-training Study (TRI) in-depth review|Review-LBM-Cotraining]]** — Toyota Research Institute, Feb 1, 2026 ([arXiv 2602.01067](https://arxiv.org/abs/2602.01067)). The first **controlled** 5×3 ablation of co-training data modalities × training strategies at Large-Behavior-Model scale: PaliGemma2-3B + 8-layer flow-matching ActionFT, **89 policies trained, 4,000h robot+human data, 50M VL samples, 58,000 simulation + 2,835 real-robot rollouts**. Three findings overturn 2025 folk wisdom: (i) **discrete action tokens (FAST and VQ-VAE) provide no significant benefit** as auxiliary CE targets at LBM scale — sometimes hurt — which raises the open question of whether [[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]]'s gain comes from gradient-routing rather than the FAST CE target itself; (ii) **explicit chain-of-thought conditioning at inference does not help** for direct perception-to-action manipulation, empirically corroborating [[Hybrid Training|ICLR-2026-Hybrid-Training]] from a different angle; (iii) **cross-embodiment robot data is best used phase-1-only** — keeping it through phase 2 hurts. Standard VL data + GPT-5 robot/human captions are the dominant gain (+36 pp sim unseen, +45 pp real language-following, fine-tune to unseen long-horizon tasks 47 → **90.2%**). Robot-only training erodes MMBench/GQA; balanced VL co-training **restores** them — a "prevent forgetting" framing for VL co-training. Recipe distilled: VL & human-video captions throughout both phases, cross-embodiment phase-1-only, skip discrete action tokens, skip CoT-at-inference. The empirical companion to [[Knowledge Insulation|NeurIPS-2025-Knowledge-Insulation]] on the data side.
- 🆕 **[[VLA Attention Architectures review|Review-VLA-Attention]]** — **per-family attention deep dive** covering π series (same-stack MoE + **conditional block-causal**, with **corrected** π0.5 = global bidir + π0.7 conditional fallback per Appendix B), GR00T N1→N1.7 (separate DiT cross-attn + AlternateVLDiT + `vlln`/`vl_self_attention` evolution), StarVLA (4 head variants on Qwen2.5/3-VL/3.5), NORA / Qwen-VL (windowed ViT + causal LLM + M-RoPE inheritance). Includes **block-causal vs causal vs prefix-LM vs bidir mask matrix diagrams** as colored block tables (HTML), full mermaid topology per family, AlternateVLDiT block schedule, and a master comparison table.
- 🆕 **[[Steerable Policies in-depth review|Review-Steerable-Policies]]** — Berkeley + Stanford + PI (Feb 13, 2026, [arXiv 2602.13193](https://arxiv.org/abs/2602.13193)). The headline thesis: **NL is a leaky S2/S1 interface**. Replace it with a **5-level steering vocabulary** (semantic subtask + atomic motion + pixel point + gripper trace + hybrid), automatically generated by a Gemini-based annotation pipeline. Backbone-agnostic — instantiated on **OpenVLA (AR)** and **π0.5 (flow-matching)** without architecture changes. Two control modes: a fine-tuned CoT reasoner that emits grounded primitives (points/traces) alongside text rationales, and an **off-the-shelf Gemini API VLM via in-context learning** that drives the policy with zero high-level fine-tune. Beats ECoT, ECoT-Lite, OpenVLA, π0.5, and a SayCan-like baseline on real-robot Bridge WidowX across four generalization axes + long-horizon tasks. Different "steerable" axis from π0.7 (multi-modal prompt + CFG); the two are orthogonal and could in principle stack.
- 🆕 **[[System 0 / 1 / 2 for Humanoid Manipulation review|Review-System-0-1-2]]** — the Kahneman-style cognitive trichotomy applied to humanoid VLA stacks. Origin trace: Kahneman (2011) → Bengio NeurIPS 2019 Posner Lecture → **Chiriatti et al., Nature Human Behaviour 2024** for the original "System 0" coinage (where it sat *above* human cognition as AI infrastructure — robotics has *inverted* the term to mean the reflex tier *below* the visuomotor policy). The two industry stacks that publicly insist on a 3-tier S0/S1/S2 stack as of April 2026 are **Figure (Helix-02, Jan 2026)** with a 1 kHz / 10M-param whole-body neural prior trained on >1,000 hours of human motion data (replaces ~109,504 lines of hand-engineered C++) and **Sharpa Robotics (CraftNet, CES 2026)** with a 100 Hz tactile-feedback "Interaction Brain" — they define System 0 *incompatibly* (balance/actuator vs tactile/contact), which is the single most interesting unresolved question in the framing. Includes ~18-paper dual-system table (RT-H, RoboDual, CogACT, Hi Robot, GR00T, OpenHelix, ChatVLA-2, Fast-in-Slow, ThinkAct, VLA-OS, VITA-VLA, HiMoE-VLA, WholeBodyVLA, LeVERB, …), an 8-paper triple-system / explicit-S0 table (TriVLA, VLSA, PhysiFlow, SkillBlender, Reachability-Constrained SLS, SafeVLA, Latent Policy Barrier), and a "where does System 0 actually live?" decomposition into (a) RL whole-body controller, (b) safety projection layer, (c) neural balance/actuator prior, (d) tactile micro-adjustment.
- 🆕 **[[Goal-Image-Conditioned VLAs review|Review-Goal-Image-Conditioning]]** — 15 papers from SuSIE (ICLR 2024) to π0.7 (Apr 2026) on the **"feed a picture of the goal to the policy"** axis. Five mechanism clusters (editing-diffusion subgoal · text-to-video + inverse dynamics · human-video cross-attention · unified co-generation · foundation-world-model-as-prompt) laid out against the four design axes (source / consumption / granularity / cadence). The headline insight: π0.7's BAGEL-14B + per-component dropout + CFG + block-causal attention + async 4-second refresh is the **single loosest-coupled** goal-image VLA published to date — no other paper supports train-time-optional subgoals, multi-view subgoals, or CFG guidance, and no other editing-diffusion method generates plausible subgoals for unseen appliances (air fryer, bagel toaster, French press). Includes a π0.7-vs-field comparison table covering 12 dimensions, a coupling-spectrum mermaid, and a decision guide.
- 🆕 **[[ML Foundations section|ML]]** — basic-ML review of the transformer building blocks underneath every modern VLA/VLM. Two entries: **[[Attention Variants|ML-Attention]]** (full / causal / bidirectional / cross / sliding-window / GQA-MQA-MHA / linear / **Gated DeltaNet** — plus a Qwen3 / Qwen3.5 / π-series / GR00T / DDVLA / RDT-1B / Fast-in-Slow concrete mapping, with `AlternateVLDiT` and block-causal-prefix-KV diagrams) and **[[Normalization Variants|ML-Normalization]]** (LN / RMSNorm / GN / IN / AdaLN / adaptive RMSNorm / QK-Norm / FiLM, pre vs post-norm — including the `vlln` + `vl_self_attention` GR00T progression and π0.7's adaptive-RMSNorm timestep-injection choice). Closes the gap between "what attention does Qwen3 use?" and "why does the GR00T wiki page keep mentioning `vlln`?"
- 🆕 **[[GR00T series in-depth review|Review-GR00T-Series]]** — 4-release NVIDIA humanoid VLA lineage (N1 Mar 2025 → N1.5 Jun 2025 → N1.6 Sep 2025 → **N1.7 Apr 17, 2026 early access**). **Code-level architecture dissection** (read from `n1-release`, `n1.5-release`, `n1.6-release`, `n1.7-release` git tags) of the VLM→DiT connection evolution: N1's famous **`select_layer=12`** mid-layer tap (the LLM is physically truncated with `layers.pop()`), N1.5's shift to last-layer tap + frozen Eagle-2.5 + FLARE aux loss, N1.6's **`vlln` LayerNorm** + 32-layer DiT + **`AlternateVLDiT`** (RDT-1B-style image/text alternation every 2N blocks) + `tune_top_llm_layers` knob, N1.7's new **`vl_self_attention` SelfAttentionTransformer** between LayerNorm and DiT + Qwen3-VL (Cosmos-Reason2-2B) + EgoScale 20kh ego-video + ONNX/TRT export. Per-version tables, π-series comparison, open questions. **N1.7 is the first Apache-2.0-weights generalist humanoid VLA — production-deployable.**
- 🆕 **[[Discrete Diffusion VLA in-depth review|Review-Discrete-Diffusion-VLA]]** — ICLR 2026's flagship "unified token stream" VLA. Paper architecture + paradigm-comparison figures embedded. All LIBERO (96.3% avg), SimplerEnv-Fractal (71.2% visual matching), SimplerEnv-Bridge (54.2%) numbers, ablations (adaptive ordering + re-masking +1.8% over BERT-style parallel; linear temperature decay +1.2% over argmax; T=12 knee point), OOD robustness (−1.4% language-aug vs −8.0% baseline), inference efficiency (**12 NFEs → 2× AR speedup**). Frames DDVLA as the direct alternative to π-series flow matching (no separate action expert, no Knowledge Insulation needed).
- 🆕 **[[Dexterous 5-Finger Manipulation Review|Review-Dexterous-Manipulation]]** — **rewritten with 2024+ focus** covering 70+ papers. Now includes the **RSS 2025 cluster** (Dex1B's 1B demos, DexterityGen foundation RL controller, Dexonomy 31-grasp taxonomy, LEAP v2 $200 hand, RUKA, DOGlove $600 haptic glove, CordViP, ViTaSCOPE, emg2tendon), the **bimanual growth cluster** (HATO, DexMimicGen, OKAMI, DexMan, BiDex, BiDexHD, AsymDex, Twisting Lids Off, Bunny-VisionPro, Fabrica Best Paper), **sim-to-real RL frontier** (DextrAH-G/RGB, AnyRotate, pen-spinning, Lin 2025 humanoid, RobustDexGrasp 250g-disturbance recovery, DexNDM), foundation grasp VLAs (GraspVLA, DexGraspVLA, Dexonomy), tactile cluster (Tactile-VLA, VLA-Touch, TaF-VLA, OmniVTLA, ViTaSCOPE, Tactile Beyond Pixels), compliant hands (LEAP v2, ORCA, RUKA, ADAPT, KineSoft), and industry deployments (Figure Helix-02 4-min dishwasher, π0.5 real homes, Gemini Robotics). Pre-2024 compressed to 6-paper background.
- 🆕 **[[VLM↔Action Connection Review|Review-VLM-Action-Connection]]** — cross-paper review of *the specific architectural question* "how does the VLM condition the action generator?" 7 mechanisms with concrete technical details: π-style same-stack MoE with prefix-KV caching (matched head-dim, layer count); GR00T's cross-attn at **layer 12 of Eagle-2**; RDT-1B's **Alternating Condition Injection**; CogVLA's **double FiLM**; Fast-in-Slow's **last-2-of-32-blocks** sharing; VITA-VLA's **reverse distillation**. Includes the open ablations nobody has done.
- 🆕 **[[Fast-in-Slow in-depth review|Review-Fast-in-Slow]]** — the NeurIPS 2025 embedded-dual-system VLA where System 1 = the last 2 transformer blocks of the VLM, repurposed via partial parameter sharing. Full architecture figure, RLBench and real-robot numbers (+8% sim / +11% real), ablations on shared-block count (2 is optimal), 1:4 frequency ratio, and dual-loss co-training (removing ℒ_slow drops RLBench 69 → 62%). 117.7 Hz control on NVIDIA 4090.
- 🆕 **[[CVPR 2025 survey|CVPR-2025-VLA-Manipulation-Survey]]** — perception-first VLA papers from the vision venue. 19 papers indexed (CoT-VLA, Magma, UniAct, RoboSpatial Oral, OmniManip Highlight, DexGrasp Anything Highlight, 3D-MVP, Lift3D, G3Flow, VidBot, ManipTrans, GenManip, …). Strong cross-venue seed: **CoT-VLA → ICLR 2026 [[dVLA|ICLR-2026-dVLA]]**.
- 🆕 **[[IROS 2025 survey|IROS-2025-VLA-Manipulation-Survey]]** — IROS-specific VLA / manipulation lens. Covers **AgiBot World Colosseo** (Best Paper Finalist, 1M+ trajectories), **Neural MP** (Best Student Paper), **iDP3 humanoid**, **TinyVLA / PD-VLA / ReBot / RPD** (VLA deployment), **HACTS / Bunny-VisionPro / MoMa-Teleop** (teleop hardware), **VTAO-BiManip / RoboDexVLM / LDexMM** (dexterous). Includes 5 distinctive IROS-vs-ML-venue trends.
- 🆕 **[[π0.6 in-depth review|Review-pi06]]** — long-form review of the **production baseline of 2026**. Model-card Figure 1 (architecture) + Figure 2 (static-task accuracy bars), all static/mobile/generalization numbers, Knowledge Insulation mechanics, and a π0.6 → π*0.6 → π0.7 axis-by-axis delta table.
- 🆕 **[[NeurIPS 2025 survey|NeurIPS-2025-VLA-Manipulation-Survey]]** — 33 VLA papers, 9 categories, 3-conference lineage map. Flagship: **Knowledge Insulation** (PI Spotlight — the π0.5 → π0.6 → π0.7 training-recipe bridge). 15 standout per-paper pages (ChatVLA-2, DreamVLA, VLA-OS, Fast-in-Slow, ThinkAct, Chain-of-Action, RTC, ReinFlow, What-Can-RL-Bring, SafeVLA, LPB, Robo2VLM-1, VideoVLA, …).
- 🆕 **[[VLA Architectures Review|Review-VLA-Architecture]]** — **10+ category** cross-paper review covering traditional AR (OpenVLA, VLA-0), flow matching (π-series), continuous diffusion (RDT-1B, DexVLA), discrete diffusion (DDVLA, UDVLA, dVLA), world-model / VAM (Cosmos Policy, DreamGen, mimic-video, Avi), dual-system / MoE (GR00T, HiMoE, WholeBodyVLA), reasoning-augmented (ECoT, MolmoAct, Vlaser), tokenizer-centric (FAST, FASTER, OmniSAT), small/efficient (SmolVLA, RoboMamba, FLOWER), and sensory-augmented (PointVLA, Tactile-VLA, E-VLA).
- 🆕 **[[Cross-Embodiment Training Review|Review-Cross-Embodiment]]** — 27-paper cross-paper review across 7 categories (X-VLA, XR-1, UniVLA, X-Sim, DexUMI, Gemini Robotics 1.5, GR00T, π0.7, …). Frames the π0.7 UR5e zero-shot result against the AnyBody extrapolation falsifier.
- 🆕 **[[VLA Memory Architectures Review|Review-VLA-Memory]]** — 18-paper cross-paper review across 6 categories (MEM, MemoryVLA, HAMLET, MemER, SAM2Act+, ContextVLA, CronusVLA, …). Practical decision guide for shipping VLAs.
- 🆕 **[[π0.7 in-depth review|Review-pi07]]** and **[[VLM4VLA in-depth review|Review-VLM4VLA]]** — long-form per-paper reviews with paper figures, accuracy tables, ablations, limitations.
- 🆕 **[[π0.7|ICLR-2026-pi07]]** *(Apr 16, 2026)* — Physical Intelligence's new steerable generalist. Matches RL-specialist performance out-of-the-box, shows compositional generalization (operates a never-seen air fryer), and zero-shots UR5e laundry folding at expert teleoperator level. See [[π series evolution|pi-series-evolution]] for the π0 → π0.7 side-by-side.
- 🆕 **[[CoRL 2025 — VLA & Manipulation Survey|CoRL-2025-VLA-Manipulation-Survey]]** — retrospective compilation with the flagship [[π0.5|CoRL-2025-pi05]] and 14 standout papers.

## How this wiki is organized

```
Home
├── 1. Conferences (by venue)
│   ├── ICLR
│   │   └── ICLR 2026
│   │       ├── VLA & Manipulation Survey  (overview, trends, reading list)
│   │       └── Per-paper pages           (one wiki page per paper)
│   ├── CoRL
│   │   └── CoRL 2025
│   │       ├── VLA & Manipulation Survey
│   │       └── Per-paper pages
│   └── ICML / CVPR / IROS                 (placeholders)
│
└── 2. In-depth reviews (long-form)
    ├── Cross-paper: Architectures · RL · Memory · Cross-Embodiment
    └── Per-paper:   π0.7 · VLM4VLA
```

Papers are leaf nodes reachable from both axes. A paper published at ICLR 2026 on discrete-diffusion will appear under `ICLR → ICLR 2026` and in the [[Architectures review|Review-VLA-Architecture]].

Per-paper pages follow a fixed format:
- **Metadata** — venue, category, links to arXiv / OpenReview / project page
- **Approach diagram** — a mermaid flowchart describing the paper's pipeline
- **Problem → Method → Results → Significance** — same four-field structure as the survey appendix
- **Links** — pointer to the original paper, project page, and code where available

In-depth review pages go further: they include the original paper's key figures (with attribution), full accuracy tables, ablation breakdowns, stated and inferred limitations, and — for cross-paper reviews — a taxonomy with pros, cons, and a practical decision guide.

## Contributing

When adding a new paper page, follow the template at `_Paper-Template.md`. Each page should:
1. Live at the path `<Venue>-<Year>-<short-name>.md` (e.g., `ICLR-2026-PLD.md`).
2. Use a **mermaid diagram** rather than embedding figures from the original paper (copyright).
3. Link back to the year's survey page.

## Disclaimer

Summaries are compiled from public listings (conference websites, arXiv abstracts, OpenReview, author blogs, project pages) at the time the page was created. They are not substitutes for reading the original papers — verify numbers and technical details against the source before citing.
