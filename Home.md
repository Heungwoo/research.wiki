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

*Pick the question you're facing; each entry routes to the review that answers it.*

### 🏗 Building a policy

| Question | Go to | Current answer in one line |
|---|---|---|
| Which VLA architecture? | [VLA Architectures](Review-VLA-Architecture) | 13 decoder categories; flow-matching experts dominate production |
| How does the VLM connect to the action expert? | [VLM↔Action Connection](Review-VLM-Action-Connection) | 7 wiring patterns; cross-attention vs concatenation still contested |
| How should attention / KV-cache be designed? | [VLA Attention](Review-VLA-Attention) | Per-family masks; streaming & RTC compatibility decide it |
| Should vision be built outside the VLM? | [Independent Visual Representation](Review-Independent-Visual-Representation) | Geometry/prediction/memory encoders as bolt-ons |
| Which training framework / codebase? | [VLA Training Frameworks](Review-VLA-Training-Frameworks) | StarVLA (modular) vs TRI VLA Foundry (full pipeline) |

### ⚡ Running & improving it

| Question | Go to | Current answer in one line |
|---|---|---|
| How do we make inference real-time? | [VLA Attention](Review-VLA-Attention) · [Fast-in-Slow](Review-Fast-in-Slow) · [Legato](RSS-2026-Legato) · [OAT](RSS-2026-OAT) | RSS 2026: chunk continuation is now *trainable* (Legato > RTC); action decoding is *anytime* (OAT) |
| How does a deployed policy improve from experience? 🆕 | [RL for VLA](RL) · [π*0.6 + RECAP](PI-RECAP) | The RSS 2026 headline: advantage conditioning + RL frameworks + reward models + verifier loops |
| How do we handle long-horizon tasks? | [VLA Memory](Review-VLA-Memory) · [System 0/1/2](Review-System-0-1-2) | Memory retrieval, planners, task decomposition |
| Do world models help? | [World Models](Review-World-Models) · [WAM vs VLA](Review-WAM-vs-VLA-Robustness) · [LDA-1B](RSS-2026-LDA-1B) · [mimic-video](RSS-2026-mimic-video) | No longer hypothetical: dynamics-pretrained models beat π0.5-class VLAs on hardware |

### 📊 Data & evaluation

| Question | Go to | Current answer in one line |
|---|---|---|
| Can human video substitute for robot data? 🆕 | [H2R Emergence](RSS-2026-Human2Robot-Emergence) · [Ψ₀](Review-Psi0) · [HoMMI](RSS-2026-HoMMI) | The open fork: co-train & let transfer *emerge* (PI) vs *decouple* representation from control (Ψ₀) |
| What data should we co-train on? 🆕 | [LBM Co-training](Review-LBM-Cotraining) · [RSS 89-policy study](RSS-2026-LBM-Cotraining-Study) | VL + cross-embodiment data compound; discrete action tokens don't (3× replicated) |
| How do we evaluate policies credibly? 🆕 | [PolaRiS](RSS-2026-PolaRiS) · [LIBERO-X](RSS-2026-LIBERO-X) · [OOD manifesto](Review-Qwen-RobotManip) | In-distribution benchmarks can't see pretraining value — real-to-sim + capability-decomposed OOD |

### 🦾 Embodiment

| Question | Go to | Current answer in one line |
|---|---|---|
| How do we improve dexterous manipulation? | [Dexterous Manipulation](Review-Dexterous-Manipulation) · [Tactile VLA](Review-Tactile-VLA) · [ViTacFormer](RSS-2026-ViTacFormer) · [CGP](RSS-2026-Contact-Grounded-Policy) | RSS 2026 shift: *predict* future contact, don't just observe it |
| How do we generalize across robots? | [Cross-Embodiment](Review-Cross-Embodiment) · [DexGrasp-Zero](RSS-2026-DexGrasp-Zero) · [One-Hand](RSS-2026-One-Hand) | Canonical / camera-frame action spaces — now down to 20+-DoF hands (85% zero-shot) |
| How do we run a VLA on a humanoid? | [Humanoid VLA](Review-Humanoid-VLA) · [Ψ₀](Review-Psi0) · [System 0/1/2](Review-System-0-1-2) | Ψ₀ is the open reference stack: VLM + MM-DiT expert + RL lower body |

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
