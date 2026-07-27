# 🤖 VLA / Robot AI Research Review Wiki

> A living research wiki for **Vision-Language-Action models · robot manipulation · humanoid intelligence · tactile & force interaction · world models**.

| 📄 **396** pages | 🗓 **8** venues | 📖 **16+** cross-paper reviews | 🔄 updated **2026-07-25** |
|:---:|:---:|:---:|:---:|

**New here? Start with one of these:**
🧭 [[VLA Architectures|Review-VLA-Architecture]] — choose the model family & action decoder · 
📈 [[π Series Evolution|pi-series-evolution]] — the production-VLA baseline lineage · 
🏆 [[RSS 2026 Survey|RSS-2026-VLA-Manipulation-Survey]] — the latest venue survey ("the improvement-loop conference") · 
🕸️ [[Knowledge Graph|Knowledge-Graph]] — the visual map

---

## 🗺 1. Research Decision Map

*Pick the question you're facing. Each topic folds out into the trend arc, the competing approaches with their trade-offs, and the current limitations — click ▶ to expand; the linked reviews hold the full analysis.*

### 🏗 Building a policy

<details>
<summary><b>Which VLA architecture should we use?</b> — flow-matching experts dominate production; ordered tokens gave AR a second life at RSS 2026</summary>

**📈 Trend.** 2024: autoregressive discrete tokens (RT-2, OpenVLA). 2025: flow-matching continuous experts become the production standard (π0.5/0.6, GR00T, LBM). 2026: every flagship ships flow matching (Qwen suite, Ψ₀), the flow-policy RL blocker is solved three independent ways (advantage conditioning, learnable-noise log-probs, ODE→SDE), and AR returns as a live option via **ordered tokenization** ([OAT](RSS-2026-OAT), RSS 2026: 52.3% vs Diffusion Policy 41.0%, with anytime prefix decoding).

**⚖️ Approaches.**
- *AR discrete tokens* (OpenVLA/FAST) — LLM-native, KV-cache reuse, token-level reasoning / lossy discretization, slow sequential decode; OAT fixes the token-structure problem but is single-paper evidence so far.
- *Flow-matching / diffusion expert* (π, GR00T, Qwen, Ψ₀) — continuous precision, multimodal actions, 4–10 denoise steps / no native log-probs, chunk-boundary discontinuities (now addressed by [Legato](RSS-2026-Legato)-class training-time continuation).
- *Discrete diffusion inside the VLM* (DDVLA/dVLA) — parallel decoding, native log-probs / least production traction of the three.

**⚠️ Limitations.** No matched-scale controlled comparison across the three families exists; production papers rarely publish latency; the choice is still made by lab lineage more than by evidence. → [VLA Architectures](Review-VLA-Architecture)
</details>

<details>
<summary><b>How should the VLM connect to the action expert?</b> — 2026 evidence tilts toward last-layer cross-attention, but margins are small</summary>

**📈 Trend.** 2025 was a four-way standoff (π's same-stack MoE + prefix-KV · GR00T's cross-attention · LBM's adaLN single-token · Qwen-VLA's concatenation). 2026 brought the first direct ablations: [Qwen-RobotManip](Review-Qwen-RobotManip) finds last-layer **cross-attention beats concatenation** (87.5 vs 87.0 on LIBERO-Plus, at lower cost), and [Ψ₀](Review-Psi0) finds SD3-style **MM-DiT joint attention beats a naive DiT head** on hardware.

**⚖️ Approaches.** Same-stack MoE (tight integration, KV reuse / backbone coupling, hardest to retrofit) · cross-attention into VLM states (decoupled, small experts ~500M work / one-direction info flow) · concatenation + joint self-attention (simplest / re-attends full VLM state each denoise step) · adaLN single-token (cheapest / information bottleneck).

**⚠️ Limitations.** The ablation margins are ~0.5 pp on one benchmark; no matched-scale head-to-head across labs; notably the two Qwen flagships *disagree with each other* on this axis. → [VLM↔Action Connection](Review-VLM-Action-Connection)
</details>

<details>
<summary><b>How should attention / KV-cache be designed?</b> — streaming & real-time constraints now drive the choice</summary>

**📈 Trend.** Attention design used to follow the backbone; since late 2025 it follows the *runtime*: RTC-compatibility, chunk streaming, and prefix-KV reuse decide the mask. New in 2026: hybrid linear-attention backbones (Qwen3.5's gated DeltaNet + interval GQA) entered VLAs via the Qwen suite — with **zero published ablation** of what linear attention does to control quality.

**⚖️ Approaches.** Prefix-KV + parallel expert branch (π) · full cross-attention re-read (GR00T/RobotManip) · streaming-token designs (Stream-to-Act-class). Trade-off axis: cache reuse vs re-conditioning freshness per chunk.

**⚠️ Limitations.** Latency is the least-reported number in the field; linear-attention-for-control is unvalidated; KV-cache behavior under multi-view high-rate vision remains folklore. → [VLA Attention](Review-VLA-Attention)
</details>

<details>
<summary><b>Should vision be built outside the VLM?</b> — the vision encoder is the proven bottleneck; the fix is action supervision, not more VQA</summary>

**📈 Trend.** [VLM4VLA](Review-VLM4VLA) (ICLR 2026) reframed this: VLM benchmark scores don't predict control; freezing the ViT is catastrophic (−21~42 pp); **action-supervised vision fine-tuning is the one intervention that consistently helps (+18.1 pp)**. 2026 follow-ons split into geometry add-ons (Robo3R, StereoVLA, PointACT at RSS 2026) and dynamics-aligned encoders (DINO-latent in [LDA-1B](RSS-2026-LDA-1B)).

**⚖️ Approaches.** Keep the VLM ViT but fine-tune with action signal (cheap, proven / recipe not standardized) · bolt on metric-3D modules (real spatial grounding / calibration + pipeline complexity) · replace with video-dynamics encoders (physics priors / abandons VLM semantics, see the VAM row below).

**⚠️ Limitations.** In-distribution benchmarks barely register any of these choices — effects show only under OOD/spatial stress; no consensus recipe yet. → [Independent Visual Representation](Review-Independent-Visual-Representation)
</details>

<details>
<summary><b>Which training framework / codebase?</b> — modular vs pipeline; RL support is the new differentiator</summary>

**📈 Trend.** 2025's choice was StarVLA (Lego-modular research iteration) vs TRI VLA Foundry (LLM→VLM→VLA production pipeline). RSS 2026 added the missing tier: **RL-for-VLA frameworks** (RLux-VLA — unified platform for fair algorithm/architecture comparison), reflecting the field's move from training policies to *improving* them.

**⚠️ Limitations.** Fragmentation is real: no framework yet covers pretrain → SFT → RL-from-deployment → evaluation end-to-end; closed flagship recipes (π, Qwen) are not reproducible in any public framework. → [VLA Training Frameworks](Review-VLA-Training-Frameworks)
</details>

### ⚡ Running & improving it

<details>
<summary><b>How do we make inference real-time?</b> — from test-time patches to trained-in continuation</summary>

**📈 Trend.** NeurIPS 2025: RTC patched chunk-boundary discontinuities at inference time. RSS 2026 internalized it — [Legato](RSS-2026-Legato) trains continuation into the flow policy (≈+10% smoothness *and* completion time over RTC), [Ψ₀](Review-Psi0) adopts training-time RTC after finding test-time guidance unstable, and [OAT](RSS-2026-OAT) makes decoding *anytime* (any token prefix is a valid coarse action).

**⚖️ Approaches.** Test-time guidance (drop-in, no retraining / spurious multimodal switching) · training-time continuation (intrinsically smooth / needs retraining, delay-range chosen at training) · anytime tokenization (compute-quality dial / AR-only) · async dual-rate systems ([Fast-in-Slow](Review-Fast-in-Slow), AsyncVLA).

**⚠️ Limitations.** Almost no flagship publishes ms/chunk; edge deployment (quantization, Jetson-class) is measured only in navigation (Qwen-RobotNav: 196–204 ms); the Context-style history conditioning that helps robustness *raises* the denoising-step requirement (RobotManip: 4→10). → **full survey: [Real-Time Execution](Review-Realtime-Execution)**
</details>

<details>
<summary><b>How does a deployed policy improve from its own experience?</b> 🆕 — the RSS 2026 headline question; now production-proven</summary>

**📈 Trend.** 2025: "RL for VLA is impractical" (flow policies have no log-probs). Late 2025–2026: three independent cracks — RECAP's **advantage conditioning** (no log-probs needed), ReinFlow's learnable-noise log-probs, Qwen-VLA's analytic ODE→SDE log-prob. RSS 2026 is the production milestone: [π*0.6](PI-RECAP) runs hours-long laundry/box-assembly/espresso with **2× throughput and ~½ failure rate**, and an ecosystem forms around it (RLux-VLA framework, continual RFT, Robometer reward models, generator–verifier loops).

**⚖️ Approaches.** Advantage conditioning (ingests demos+rollouts+corrections uniformly, supervised-style stability / binarized advantage is coarse, needs a value function) · direct policy-gradient on flow (principled / log-prob machinery, narrower data) · residual RL (PLD — safe, bolt-on / capped by base policy) · world-model RFT (no real rollouts / inherits WM fidelity limits).

**⚠️ Limitations.** All published loops run in narrow domains (single sites or SimplerEnv-class sims); continual-learning forgetting under repeated RL is unsolved; on-robot exploration safety is handled by human oversight, not method. → [RL for VLA](RL)
</details>

<details>
<summary><b>How do we handle long-horizon tasks?</b> — from bigger context windows to agentic decomposition</summary>

**📈 Trend.** 2025 answers were monolithic: memory modules bolted into the policy ([6 architectures](Review-VLA-Memory)). RSS 2026 shifted the frame: selective history (key-frame retrieval beats full context), and — on the navigation side — a working **two-tier agentic pattern** (Qwen-RobotNav: planner decomposes, executor acts, an *evidence notebook* survives context compression; EQA SOTA with 77% fewer steps). Manipulation-side equivalents (task-graph recovery, RSS #180) are earlier-stage.

**⚖️ Approaches.** In-policy memory (end-to-end, fast / context cost, recency shortcuts) · retrieval over history (scales / retrieval quality bounds it) · agentic planner + reactive executor (interpretable, composable / planner latency, interface design becomes the research problem).

**⚠️ Limitations.** Long-horizon *manipulation* benchmarks remain short (current hand-autonomy record: ViTacFormer's 11 stages / 2.5 min); drift and mid-task recovery are barely measured; no agentic-manipulation demo at RobotNav's level exists yet. → [VLA Memory](Review-VLA-Memory) · [System 0/1/2](Review-System-0-1-2)
</details>

<details>
<summary><b>Do world models help VLA?</b> — no longer hypothetical: dynamics pre-training now beats VLAs on hardware</summary>

**📈 Trend.** 2025: world models served VLAs (data engines, evaluators, aux losses). RSS 2026 delivered the challenger evidence: [LDA-1B](RSS-2026-LDA-1B) (unified dynamics+policy+forecasting in DINO latent space, 30k h) beats π0.5 by up to **+48% on dexterous tasks** and monetizes discarded low-quality data; [mimic-video](RSS-2026-mimic-video) (video backbone + inverse-dynamics decoder) claims **10× sample efficiency** — "VLM backbones are blind to physical causality" is now a testable, partially-supported thesis.

**⚖️ Approaches.** WM as data engine (DreamGen, [Qwen-RobotWorld](Review-Qwen-RobotWorld) — safe, scalable / synthesis-fidelity ceiling) · WM as evaluator (kills benchmark drift / can't consume continuous policy actions yet in the language-actioned variant) · video-pretrained backbone / VAM (dynamics priors / loses VLM instruction-following depth) · unified WM+policy (uses *all* data tiers / heaviest to train) · future-latent aux losses (nearly free / weakest signal).

**⚠️ Limitations.** Contact-rich physics fidelity is still the weak spot; VAM claims await matched-scale replication against π/GR00T-class VLAs; compute cost of 20B-class video models excludes most labs. → [World Models](Review-World-Models) · [WAM vs VLA](Review-WAM-vs-VLA-Robustness)
</details>

### 📊 Data & evaluation

<details>
<summary><b>Can human video substitute for robot data?</b> 🆕 — yes, but the field split on <i>how</i> at RSS 2026</summary>

**📈 Trend.** 2024–25: retargeting pipelines and unified action spaces (EgoMimic, EgoVLA). 2026: human video went mainstream as the scaling substrate — and forked. **Emergence camp** ([PI, H2R Emergence](RSS-2026-Human2Robot-Emergence)): co-train raw; transfer *emerges* once robot pre-training is diverse enough (~2× on human-only settings). **Decoupling camp** ([Ψ₀](Review-Psi0)): human and robot action distributions are kinematically incompatible — pre-train representations on video, post-train control on robot data (800 h + 30 h beats >10× corpora by >40 pp). Third path: **synthesize** robot data from video ([RobotManip's 24.8k h H2R pipeline](Review-Qwen-RobotManip), [HoMMI's robot-free interface](RSS-2026-HoMMI)).

**⚖️ Approaches.** Co-training (no pipeline / needs diversity threshold, gripper-class evidence only) · staged decoupling (data-efficient, humanoid-proven / two-stage complexity) · H2R synthesis (unlimited scale / retargeting + inpainting artifacts cap quality).

**⚠️ Limitations.** The fork is unresolved — emergence is shown on gripper fleets, decoupling on a 36-DoF humanoid; nobody has tested both recipes on the same platform. → **full survey: [Human Video → Robot Transfer](Review-Human-Video-Transfer)**
</details>

<details>
<summary><b>What data should we co-train on?</b> 🆕 — settled more than most questions: VL + cross-embodiment compound; discrete tokens don't</summary>

**📈 Trend.** From folklore to measurement: [LBM study #1](Review-LBM-Cotraining) (ICLR 2026) → [the RSS 2026 sequel](RSS-2026-LBM-Cotraining-Study) (89 policies, 58k sim + 2,835 real rollouts). Consistent verdicts: **VL data and cross-embodiment robot data each improve OOD generalization and combine cumulatively; discrete-action-token co-training has no significant benefit** (now 3× replicated — LBM ×2 + the Qwen program's omission). Independently confirmed: Qwen-RobotManip's VL stream is worth +8 pp on OOD; VLM4VLA showed *sequential* embodied-VQA fine-tuning hurts — co-training must be *joint*.

**⚖️ Approaches.** Joint dual-stream co-training (proven / mixture ratio is still art: λ=0.1 for manipulation, 1.0 for navigation in the Qwen suite, undiscussed) · staged curricula (LBM, Ψ₀ — controls interference / more moving parts).

**⚠️ Limitations.** Optimal mixture ratios and scheduling have no theory; results are recipe-level, not per-sample attribution; human-video weighting within the mix is the least-measured axis. → [LBM Co-training](Review-LBM-Cotraining)
</details>

<details>
<summary><b>How do we evaluate policies credibly?</b> 🆕 — the in-distribution benchmark era is ending</summary>

**📈 Trend.** The 2026 indictment, from three directions: from-scratch models match pretrained ones on LIBERO/RoboTwin (RobotManip §6.1); perturbation suites show cliff-edge collapses ([LIBERO-X](RSS-2026-LIBERO-X): 39.4 → 8.2 across its L1→L5 pyramid); and RSS 2026 shipped infrastructure answers — [PolaRiS](RSS-2026-PolaRiS) real-to-sim evals whose rankings actually correlate with reality (validated on 600 real + 93k sim paired rollouts), statistically rigorous comparison methods, damage-aware safety sims.

**⚖️ Approaches.** Static sim benchmarks (cheap, comparable / saturated, memorization-prone) · capability-decomposed perturbation suites (diagnostic / still sim) · real-to-sim reconstruction (anchored to real scenes, scalable / physics fidelity for contact) · real-world rollouts with proper statistics (ground truth / cost, reproducibility).

**⚠️ Limitations.** PolaRiS's real-correlation is validated mostly on π-family policies; contact-rich and deformable tasks still lack faithful sim evaluation; no community norm yet forces OOD reporting. → **full survey: [VLA Evaluation](Review-VLA-Evaluation)**
</details>

### 🦾 Embodiment

<details>
<summary><b>How do we improve dexterous manipulation?</b> — touch moved from observation to <i>prediction</i></summary>

**📈 Trend.** RL sim-to-real still owns in-hand skills (reorientation, catching, tool use — a strong RSS 2026 cluster), but the IL side changed paradigm: [ViTacFormer](RSS-2026-ViTacFormer) makes the policy *forecast future contact* (≈+50% success; 11-stage / 2.5-min long-horizon record on an anthropomorphic hand), and [Contact-Grounded Policy](RSS-2026-Contact-Grounded-Policy) predicts coupled state+tactile trajectories mapped to compliance-controller targets. Contact is becoming the tactile analogue of a world model.

**⚖️ Approaches.** Sim-to-real RL (superhuman reactivity / per-skill engineering, tactile sim gap — HydroShear-class shear models are patching it) · visuo-tactile IL with predictive representations (task breadth / demonstration cost, teleop rigs) · dexterous VLAs (language-conditioned / success rates still trail specialists).

**⚠️ Limitations.** No dexterous foundation model exists yet; hardware fragility dominates practice; precision insertion remains unsolved even for the best stacks (Ψ₀: 2/10 on disc insertion; RSS ARX study: 0/10 screw insertion). → [Dexterous Manipulation](Review-Dexterous-Manipulation) · [Tactile VLA](Review-Tactile-VLA)
</details>

<details>
<summary><b>How do we generalize across robots?</b> — alignment turned out to be the <i>precondition</i> for data scaling</summary>

**📈 Trend.** The question flipped in 2026 from "does cross-embodiment data help?" to "**your action representation decides whether it can**": [Qwen-RobotManip](Review-Qwen-RobotManip) showed misaligned representations produce *no scaling law* while camera-frame delta EEF scales log-linearly and transfers zero-shot to unseen arms (23.9% vs 14.5% joint-space). RSS 2026 extended the agenda to hands: [DexGrasp-Zero](RSS-2026-DexGrasp-Zero) (morphology-aligned graphs, **85% zero-shot on unseen hands**) and [One-Hand](RSS-2026-One-Hand) (canonical URDF + morphology latent, 81.9%).

**⚖️ Approaches.** Canonical padded action tensors + masks (simple, proven at scale / semantics per slot must be curated) · camera-frame delta EEF (visually-aligned, best transfer / requires calibrated cameras at train *and* test) · morphology graphs / canonical URDFs for hands (anatomy-grounded / hand-domain only so far) · embodiment prompts + in-context history (no architecture change / weaker alone).

**⚠️ Limitations.** Joint-space zero-shot transfer still fails (<5%); morphology gaps (7-DoF Franka-class) resist even the best methods; calibration is a hidden deployment tax. → [Cross-Embodiment](Review-Cross-Embodiment)
</details>

<details>
<summary><b>How do we run a VLA on a humanoid?</b> — the triple-system recipe became the open reference</summary>

**📈 Trend.** RSS 2026 was the humanoid loco-manipulation coming-out (Ψ₀, HiWET's world-frame EE tracking, HAIC's dynamics-aware interaction, EgoHumanoid, HoMMI). [Ψ₀](Review-Psi0) sets the open reference: **System-2 VLM (video-pretrained) + System-1 flow expert (robot-data-trained) + System-0 RL lower body**, with data efficiency as the headline (800 h video + 30 h robot > 10× corpora, +40 pp over GR00T N1.6). Data collection is bifurcating: decoupled teleop rigs (Ψ₀) vs robot-free human interfaces (HoMMI, EgoHumanoid).

**⚖️ Approaches.** Whole-body end-to-end policies (maximal expressiveness / stability and data cost) · decoupled triple-system (stable lower body for free, data-efficient / the RL controller caps agility, e.g. no dynamic bracing) · teleop-heavy (GR00T-style scale / cost) vs human-video-first (cheap / embodiment gap).

**⚠️ Limitations.** Per-task fine-tuning is still inside every published loop (Ψ₀: 80 demos/task); payload and hand-DoF limits cap task difficulty; no humanoid OOD-generalization protocol exists yet — evaluation lags the arm world by a full generation. → [Humanoid VLA](Review-Humanoid-VLA) · [System 0/1/2](Review-System-0-1-2)
</details>

---

## 🆕 2. Latest Updates

*Newest first — full history in [[Changelog]].*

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

**→ [[Full catalog|Reviews]]** — every topic review, lab program, and per-paper long-form in one page.

| | Most-used entries |
|---|---|
| **Topic reviews** | [[VLA Architectures|Review-VLA-Architecture]] · [[VLM↔Action|Review-VLM-Action-Connection]] · [[RL for VLA|RL]] · [[World Models|Review-World-Models]] · [[Dexterous|Review-Dexterous-Manipulation]] · [[Tactile|Review-Tactile-VLA]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[Humanoid|Review-Humanoid-VLA]] · [[Memory|Review-VLA-Memory]] |
| **Lab programs** | [[π series|pi-series-evolution]] · [[GR00T N1→N1.7|Review-GR00T-Series]] · [[Qwen VLA program|Review-Qwen-Team-VLA]] · [[Ψ₀|Review-Psi0]] 🆕 |
| **ML foundations** | [[ML hub|ML]] · [[Attention Variants|ML-Attention]] · [[Normalization|ML-Normalization]] |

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
| [CoRL](CoRL) | 2025 | [Survey](CoRL-2025-VLA-Manipulation-Survey) | Robot learning / benchmarks |
| [IROS](IROS) | 2025 | [Survey](IROS-2025-VLA-Manipulation-Survey) | Hardware, systems, deployment |

---

## 📌 5. Foundational References

[[OpenVLA|CoRL-2024-OpenVLA]] (open 7B AR baseline) · [[ReKep|CoRL-2024-ReKep]] (training-free keypoint constraints) · [[AgiBot World Colosseo|IROS-2025-AgiBot-World]] (1M+ trajectory dataset) · [[RoboBrain 2.0|RoboBrain-2]] (embodied-reasoning VLM)

---

<sub>🛠 Contributing: page templates & house rules → [[Maintenance]]. Summaries are compiled from public sources and are not substitutes for the original papers — verify numbers before citing.</sub>
