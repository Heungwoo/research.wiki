# 🤖 VLA / Robot AI Research Review Wiki

> A living research wiki for **Vision-Language-Action models · robot manipulation · humanoid intelligence · tactile & force interaction · world models**.

| 📄 **396** pages | 🗓 **8** venues | 📖 **16+** cross-paper reviews | 🔄 updated **2026-07-25** |
|:---:|:---:|:---:|:---:|

**New here? Start with one of these:**
🧭 [[VLA Architectures|Review-VLA-Architecture]] — choose the model family & action decoder · 
📈 [[π Series Evolution|pi-series-evolution]] — the production-VLA baseline lineage · 
🏆 [[IROS 2026 Survey|IROS-2026-VLA-Manipulation-Survey]] 🆕 · [[RSS 2026 Survey|RSS-2026-VLA-Manipulation-Survey]] — the latest venue surveys · 
🆕 [[Latest Papers|Latest-Papers]] — preprint tracker (pre-publication reviews) · 
🕸️ [[Knowledge Graph|Knowledge-Graph]] — the visual map

---

## 🗺 1. Research Decision Map

*Pick your question → open the fold-out for a 4-line orientation → follow the **📄 deep-dive link** for the full survey (trend arc · approach taxonomy · limitations). Every deep-dive page carries a matching "State of the Field" section, updated Aug 2026.*

### 🏗 Building a policy

<details>
<summary><b>Which VLA architecture should we use?</b> — flow matching dominates; ordered tokens revived AR</summary>

> ### 📄 Deep dive → **[VLA Architectures](Review-VLA-Architecture)**

| | |
|---|---|
| **📈 Trend** | AR tokens (2024) → flow-matching experts standard (2025) → flow universal in flagships + AR revived via [OAT](RSS-2026-OAT)'s anytime prefix decoding (2026) |
| **⚖️ Approaches** | AR discrete tokens *(LLM-native / lossy, slow)* · flow-matching expert *(precise, production-proven / no native log-probs)* · discrete diffusion in-VLM *(parallel decode / little traction)* |
| **⚠️ Open** | No matched-scale comparison across the three families; latency rarely published |

</details>

<details>
<summary><b>How should the VLM connect to the action expert?</b> — evidence tilts to cross-attention, margins small</summary>

> ### 📄 Deep dive → **[VLM↔Action Connection](Review-VLM-Action-Connection)**

| | |
|---|---|
| **📈 Trend** | 2025 four-way standoff → first direct ablations in 2026: cross-attention wins in [RobotManip](Review-Qwen-RobotManip) (87.5 vs 87.0) and MM-DiT beats naive DiT in [Ψ₀](Review-Psi0) |
| **⚖️ Approaches** | same-stack MoE+prefix-KV *(tight / hard to retrofit)* · cross-attention *(decoupled, small experts / one-way)* · concatenation *(simplest / re-attends per step)* · adaLN token *(cheapest / bottleneck)* |
| **⚠️ Open** | ~0.5 pp margins on one benchmark; the two Qwen flagships disagree internally |

</details>

<details>
<summary><b>How should attention / KV-cache be designed?</b> — the runtime now drives the choice</summary>

> ### 📄 Deep dive → **[VLA Attention](Review-VLA-Attention)**

| | |
|---|---|
| **📈 Trend** | Design follows the runtime since 2025 (RTC/streaming/prefix-KV); 2026 adds linear-attention backbones (Qwen3.5) with zero control-quality ablation |
| **⚖️ Approaches** | prefix-KV + expert branch *(cache reuse)* · full re-attention per chunk *(freshness)* · streaming-token designs |
| **⚠️ Open** | Latency is the field's least-reported number; multi-view KV behavior is folklore |

</details>

<details>
<summary><b>Should vision be built outside the VLM?</b> — the ViT is the proven bottleneck; fix = action supervision</summary>

> ### 📄 Deep dive → **[Independent Visual Representation](Review-Independent-Visual-Representation)**

| | |
|---|---|
| **📈 Trend** | [VLM4VLA](Review-VLM4VLA): VLM scores don't predict control; frozen ViT −21~42 pp; action-supervised vision FT **+18.1 pp** — the one proven fix. 2026 splits into geometry add-ons vs dynamics encoders |
| **⚖️ Approaches** | action-align the VLM ViT *(cheap, proven)* · bolt-on metric 3D *(spatial gains / calibration tax)* · video-dynamics encoders *(physics priors / loses VLM semantics)* |
| **⚠️ Open** | Effects visible only under OOD stress; no standardized recipe |

</details>

<details>
<summary><b>Which training framework / codebase?</b> — modular vs pipeline; RL support is the new differentiator</summary>

> ### 📄 Deep dive → **[VLA Training Frameworks](Review-VLA-Training-Frameworks)**

| | |
|---|---|
| **📈 Trend** | StarVLA (modular) vs TRI VLA Foundry (pipeline) → RSS 2026 adds the RL tier (RLux-VLA) |
| **⚠️ Open** | Nothing covers pretrain→SFT→RL→evaluation end-to-end; flagship recipes irreproducible in public stacks |

</details>

### ⚡ Running & improving it

<details>
<summary><b>How do we make inference real-time?</b> — from test-time patches to trained-in continuation</summary>

> ### 📄 Deep dive → **[Real-Time Execution](Review-Realtime-Execution)**

| | |
|---|---|
| **📈 Trend** | RTC (test-time, 2025) → training-time RTC → [Legato](RSS-2026-Legato) native continuation (beats RTC ~10%) + [OAT](RSS-2026-OAT) anytime decoding (2026) |
| **⚖️ Approaches** | test-time guidance *(drop-in / unstable on some models)* · trained continuation *(smooth / retrain)* · anytime tokens *(compute dial / AR-only)* · async dual-rate *(decoupled rates / complexity)* |
| **⚠️ Open** | ms/chunk almost never published; robustness features raise the denoise-step bill (4→10) |

</details>

<details>
<summary><b>How does a deployed policy improve from experience?</b> 🆕 — production-proven at RSS 2026</summary>

> ### 📄 Deep dive → **[RL for VLA](RL)**

| | |
|---|---|
| **📈 Trend** | "Impractical" (2025) → log-prob wall cracked 3 ways → [π*0.6/RECAP](PI-RECAP) in production: 2× throughput, ~½ failures on laundry/boxes/espresso |
| **⚖️ Approaches** | advantage conditioning *(no log-probs, eats corrections / coarse credit)* · direct PG on flow *(principled / machinery)* · residual RL *(safe / capped)* · world-model RFT *(no rollouts / WM fidelity)* |
| **⚠️ Open** | Loops are domain-narrow; exploration safety procedural; forgetting is milder than feared (ICML Oral: pretrained VLAs resist it) but untested under repeated RL |

</details>

<details>
<summary><b>How do we handle long-horizon tasks?</b> — from bigger context to agentic decomposition</summary>

> ### 📄 Deep dive → **[VLA Memory](Review-VLA-Memory)** · [System 0/1/2](Review-System-0-1-2)

| | |
|---|---|
| **📈 Trend** | In-policy memory modules (2025) → selective key-frame history + agentic planner/executor with notebook memory (RobotNav: EQA SOTA, −77% steps) |
| **⚖️ Approaches** | in-policy memory *(fast / shortcut risk)* · episodic retrieval *(scales / retrieval-bound)* · agentic notebook *(auditable / planner latency)* |
| **⚠️ Open** | Manipulation autonomy record is 11 stages / 2.5 min; no agentic-manipulation demo yet |

</details>

<details>
<summary><b>Do world models help VLA?</b> — no longer hypothetical: dynamics pre-training beats VLAs on hardware</summary>

> ### 📄 Deep dive → **[World Models](Review-World-Models)** · [WAM vs VLA](Review-WAM-vs-VLA-Robustness)

| | |
|---|---|
| **📈 Trend** | Serving role (2025) → challenger evidence at RSS 2026: [LDA-1B](RSS-2026-LDA-1B) +48% dexterous over π0.5; [mimic-video](RSS-2026-mimic-video) 10× sample efficiency |
| **⚖️ Approaches** | data engine *(mature / fidelity ceiling)* · evaluator *(promising / action-input gap — ICML's dWorldEval is the first crack)* · VAM backbone *(dynamics priors / loses VLM depth)* · unified WM+policy *(all data tiers / heaviest)* · aux losses *(free / weak)* |
| **⚠️ Open** | Contact physics fidelity; VAM claims await matched-scale replication; 20B video models price out labs |

</details>

### 📊 Data & evaluation

<details>
<summary><b>Can human video substitute for robot data?</b> 🆕 — yes; the field split on <i>how</i></summary>

> ### 📄 Deep dive → **[Human Video → Robot Transfer](Review-Human-Video-Transfer)**

| | |
|---|---|
| **📈 Trend** | Retargeting pipelines (2024–25) → three camps at RSS 2026: **emergence** (PI: co-train, ~2× above a diversity threshold) vs **decoupling** (Ψ₀: 800 h + 30 h beats 10× corpora) vs **synthesis** (RobotManip: 24.8k h H2R) |
| **⚖️ Approaches** | co-train *(no pipeline / threshold, gripper-only evidence)* · staged decouple *(data-efficient, humanoid-proven / 2-stage)* · synthesize *(unlimited scale / artifact ceiling)* |
| **⚠️ Open** | Nobody has run both recipes on the same platform — the field's most valuable missing experiment |

</details>

<details>
<summary><b>What data should we co-train on?</b> 🆕 — the most settled question on this map</summary>

> ### 📄 Deep dive → **[LBM Co-training](Review-LBM-Cotraining)** (+ [RSS 89-policy sequel](RSS-2026-LBM-Cotraining-Study))

| | |
|---|---|
| **📈 Trend** | Folklore → measurement: two LBM studies (89 policies, 58k+2,835 rollouts) + independent Qwen/VLM4VLA confirmations |
| **✅ Verdicts** | VL + cross-embodiment data help cumulatively · discrete *robot*-action tokens don't (3× replicated; *latent*-action tokens as VLM supervision do — ICML Oral) · co-training must be *joint*, not sequential |
| **⚠️ Open** | Mixture ratios are art (λ=0.1 vs 1.0, undiscussed); no per-sample attribution |

</details>

<details>
<summary><b>How do we evaluate policies credibly?</b> 🆕 — the in-distribution era is ending</summary>

> ### 📄 Deep dive → **[VLA Evaluation](Review-VLA-Evaluation)**

| | |
|---|---|
| **📈 Trend** | Triple indictment (from-scratch ≈ pretrained in-distribution; [LIBERO-X](RSS-2026-LIBERO-X) 39.4→8.2 collapse; weak sim-real correlation) → RSS 2026 infrastructure: [PolaRiS](RSS-2026-PolaRiS) real-to-sim with validated rank correlation |
| **⚖️ Approaches** | static sim *(cheap / saturated)* · perturbation pyramids *(diagnostic / still sim)* · real-to-sim *(reality-anchored / contact physics)* · rigorous real stats *(ground truth / cost)* |
| **⚠️ Open** | Contact-rich sim evaluation missing everywhere; OOD reporting still voluntary |

</details>

### 🦾 Embodiment

<details>
<summary><b>How do we improve dexterous manipulation?</b> — touch moved from observation to <i>prediction</i></summary>

> ### 📄 Deep dive → **[Dexterous Manipulation](Review-Dexterous-Manipulation)** · [Tactile VLA](Review-Tactile-VLA)

| | |
|---|---|
| **📈 Trend** | RL still owns in-hand skills; IL changed paradigm at RSS 2026 — [ViTacFormer](RSS-2026-ViTacFormer) forecasts future contact (+50%, 11-stage record); [CGP](RSS-2026-Contact-Grounded-Policy) commands contacts, not poses |
| **⚖️ Approaches** | sim-to-real RL *(reactive / per-skill, tactile sim gap)* · predictive visuo-tactile IL *(breadth / rig cost)* · dexterous VLAs *(language / trails specialists)* |
| **⚠️ Open** | No dexterous foundation model; precision insertion unsolved everywhere (Ψ₀ 2/10, screws 0/10) |

</details>

<details>
<summary><b>How do we generalize across robots?</b> — alignment is the <i>precondition</i> for data scaling</summary>

> ### 📄 Deep dive → **[Cross-Embodiment](Review-Cross-Embodiment)**

| | |
|---|---|
| **📈 Trend** | Question flipped in 2026: [RobotManip](Review-Qwen-RobotManip) showed misaligned action spaces produce *no scaling law*; camera-frame EEF scales + transfers zero-shot. RSS extended to hands ([DexGrasp-Zero](RSS-2026-DexGrasp-Zero) 85% zero-shot, [One-Hand](RSS-2026-One-Hand) 81.9%) |
| **⚖️ Approaches** | canonical padded tensors *(simple, proven / curated slots)* · camera-frame delta EEF *(best transfer / calibration tax)* · morphology graphs/URDFs *(anatomy-grounded / hands-only)* · prompts + history *(no arch change / weak alone)* |
| **⚠️ Open** | Joint-space zero-shot <5%; Franka-class morphology gaps resist; gripper↔hand untried |

</details>

<details>
<summary><b>How do we run a VLA on a humanoid?</b> — the triple-system recipe became the open reference</summary>

> ### 📄 Deep dive → **[Humanoid VLA](Review-Humanoid-VLA)** · [System 0/1/2](Review-System-0-1-2)

| | |
|---|---|
| **📈 Trend** | RSS 2026 = humanoid loco-manipulation's coming-out; [Ψ₀](Review-Psi0)'s VLM + MM-DiT + RL-lower-body triple system beats 10×-data baselines by +40 pp |
| **⚖️ Approaches** | whole-body end-to-end *(expressive / unstable, data-hungry)* · triple-system *(stable, data-efficient / agility capped)* · teleop rigs vs robot-free human interfaces *(quality vs scale)* |
| **⚠️ Open** | Per-task fine-tuning in every loop; no humanoid OOD protocol — evaluation lags arms by a generation |

</details>

---

## 🆕 2. Latest Updates

*Newest first — full history in [[Changelog]]. Pre-publication preprint reviews live in [[Latest Papers|Latest-Papers]].*

| Date | Page | What it adds |
|---|---|---|
| 07-25 | [RSS 2026 survey](RSS-2026-VLA-Manipulation-Survey) + 15 paper pages | Sydney; 210 papers, ~116 in scope; π*0.6/RECAP flagship; figure-illustrated reviews |
| 07-25 | [Ψ₀ (in-depth)](Review-Psi0) | Open humanoid foundation model — 800 h human video + 30 h robot data beats 10× corpora |
| 07-24 | [Qwen Team's VLA Program](Review-Qwen-Team-VLA) | Cross-paper: VLM4VLA → Qwen-VLA → Qwen-Robot Suite (5 in-depth reviews) |
| 07-24 | [Qwen-RobotManip](Review-Qwen-RobotManip) · [RobotNav](Review-Qwen-RobotNav) · [RobotWorld](Review-Qwen-RobotWorld) | The Qwen-Robot Suite, deep-read |
| 06-11 | [VLA Training Frameworks](Review-VLA-Training-Frameworks) | StarVLA vs TRI VLA Foundry |
| 06-10 | [RoboMME (in-depth)](Review-RoboMME) | Memory-implementation breakdown |

---

## 📖 3. In-Depth Reviews

**→ [[Topic reviews catalog|Reviews]]** — cross-paper topic reviews, lab programs, latest-paper reviews · **[[Per-paper long-forms|Reviews-Per-Paper]]** — single-paper deep-dives.

| | Most-used entries |
|---|---|
| **Topic reviews** | [[VLA Architectures\|Review-VLA-Architecture]] · [[VLA Hybrid Architectures\|Review-VLA-Hybrid-Architectures]] 🆕 · [[Multi-Task VLA\|Review-Multitask-VLA]] 🆕 · [[VLM↔Action\|Review-VLM-Action-Connection]] · [[RL for VLA\|RL]] · [[World Models\|Review-World-Models]] · [[Dexterous\|Review-Dexterous-Manipulation]] · [[Dex-Hand Data Pyramid\|Review-Dexterous-Hand-Data-Pyramid]] 🆕 · [[Tactile\|Review-Tactile-VLA]] · [[Cross-Embodiment\|Review-Cross-Embodiment]] · [[Single-Checkpoint Multi-Robot\|Review-Single-Checkpoint-Multi-Robot]] 🆕 · [[Egocentric Video Pre-Training\|Review-Egocentric-Video-Pretraining]] 🆕 · [[Humanoid\|Review-Humanoid-VLA]] · [[Memory\|Review-VLA-Memory]] · [[In-Context Imitation\|Review-In-Context-Imitation]] 🆕 |
| **Lab programs** | [[π series\|pi-series-evolution]] · [[GR00T N1→N1.7\|Review-GR00T-Series]] · [[RoboTTT (context scaling)\|Review-RoboTTT]] 🆕 · [[Qwen VLA program\|Review-Qwen-Team-VLA]] · [[Ψ₀\|Review-Psi0]] · [[DreamZero\|Review-DreamZero]] 🆕 |
| **ML foundations** | [[ML hub\|ML]] · [[Attention Variants\|ML-Attention]] · [[Normalization\|ML-Normalization]] |

---

## 🗓 4. Conference Surveys

| Venue | Year | Survey / Index | Character |
|---|---:|---|---|
| [RSS](RSS) | 2026 | [Survey](RSS-2026-VLA-Manipulation-Survey) 🆕 | Method frontier — the improvement loop, humanoids, hands, evaluation (210 papers) |
| [ICRA](ICRA) | 2026 | [Survey](ICRA-2026-VLA-Manipulation-Survey) | Deployment & sensors at scale (728 in-scope papers, 12 topic pages) |
| [ICML](ICML) | 2026 | [Index](ICML-2026) | 99 manipulation papers + 🏅 Top-20 |
| [CVPR](CVPR) | 2026 | [Survey](CVPR-2026-VLA-Manipulation-Survey) | Vision-first VLA / perception (also [2025](CVPR-2025-VLA-Manipulation-Survey)) |
| [ICLR](ICLR) | 2026 | [Survey](ICLR-2026-VLA-Manipulation-Survey) | Architecture & representation (~211 papers) |
| [NeurIPS](NeurIPS) | 2025 | [Survey](NeurIPS-2025-VLA-Manipulation-Survey) | Foundation-model training methods |
| [CoRL](CoRL) | 2026 | [Survey](CoRL-2026-VLA-Manipulation-Survey) 🆕 | Robot learning (687 accepted; preliminary — official list pending) |
| [CoRL](CoRL) | 2025 | [Survey](CoRL-2025-VLA-Manipulation-Survey) | Robot learning / benchmarks |
| [IROS](IROS) | 2026 | [Survey](IROS-2026-VLA-Manipulation-Survey) 🆕 | Robustness/efficiency/deployment of learned & VLA policies (1,900+ papers; titles-level, pre-conf) |
| [IROS](IROS) | 2025 | [Survey](IROS-2025-VLA-Manipulation-Survey) | Hardware, systems, deployment |

---

## 📌 5. Foundational References

[[OpenVLA|CoRL-2024-OpenVLA]] (open 7B AR baseline) · [[ReKep|CoRL-2024-ReKep]] (training-free keypoint constraints) · [[AgiBot World Colosseo|IROS-2025-AgiBot-World]] (1M+ trajectory dataset) · [[RoboBrain 2.0|RoboBrain-2]] (embodied-reasoning VLM)

---

<sub>🛠 Contributing: page templates & house rules → [[Maintenance]]. Summaries are compiled from public sources and are not substitutes for the original papers — verify numbers before citing.</sub>
