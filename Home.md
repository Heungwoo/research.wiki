# VLA / Robot AI Research Review Wiki

A living research wiki for **Vision-Language-Action models, robot manipulation, humanoid intelligence, tactile/force interaction, world models, and robot-AI systems**.

*394 pages · 8 venues · ~16 cross-paper reviews · updated 2026-07-25. The sidebar holds full navigation; this page routes you to the right entry.*

> **Start here:**
> - [[VLA Architectures|Review-VLA-Architecture]] — choose the model family / action decoder
> - [[π Series Evolution|pi-series-evolution]] — production-oriented VLA baseline evolution
> - [[RSS 2026 Survey|RSS-2026-VLA-Manipulation-Survey]] — latest venue survey (the "improvement-loop" conference)
> - 🕸️ [[Knowledge Graph|Knowledge-Graph]] — visual map of topics and papers

---

## 1. Research Decision Map

| Question | Go to | Why it matters |
|---|---|---|
| Which VLA architecture should we use? | [VLA Architectures](Review-VLA-Architecture) | Decoder, action representation, VLM–action coupling |
| How should the VLM connect to the action expert? | [VLM↔Action Connection](Review-VLM-Action-Connection) | Early fusion, cross-attention, adapter, expert design |
| How should attention / KV-cache be designed? | [VLA Attention](Review-VLA-Attention) | Runtime, memory, streaming, RTC compatibility |
| How do we make inference real-time / faster? | [VLA Attention](Review-VLA-Attention) · [Fast-in-Slow](Review-Fast-in-Slow) · [Legato](RSS-2026-Legato) · [OAT](RSS-2026-OAT) | Async/dual-rate decoding; RSS 2026 made chunk continuation *trainable* (Legato beats RTC) and action decoding *anytime* (OAT prefix decoding) |
| How does a deployed policy improve from its own experience? 🆕 | [RL for VLA](RL) · [π*0.6 + RECAP](PI-RECAP) · [RSS 2026 thread 1](RSS-2026-VLA-Manipulation-Survey) | The RSS 2026 headline question — advantage conditioning (RECAP), RL frameworks (RLux-VLA), reward models, verifier loops |
| Can human video substitute for robot data? 🆕 | [H2R Emergence](RSS-2026-Human2Robot-Emergence) · [Ψ₀](Review-Psi0) · [HoMMI](RSS-2026-HoMMI) | The open fork: PI says transfer *emerges* with pre-training diversity; Ψ₀ says *decouple* (representation from human video, control from robot data) — pick per embodiment class |
| What data should we co-train on? 🆕 | [LBM Co-training (ICLR)](Review-LBM-Cotraining) · [RSS 89-policy study](RSS-2026-LBM-Cotraining-Study) | VL + cross-embodiment data help cumulatively; discrete action tokens don't (triply replicated) |
| How do we evaluate policies credibly? 🆕 | [PolaRiS](RSS-2026-PolaRiS) · [LIBERO-X](RSS-2026-LIBERO-X) · [RobotManip's OOD manifesto](Review-Qwen-RobotManip) | In-distribution benchmarks can't see pretraining value — use real-to-sim evals and capability-decomposed OOD protocols |
| How do we handle long-horizon tasks? | [VLA Memory](Review-VLA-Memory) · [System 0/1/2](Review-System-0-1-2) | Memory, planning, task decomposition |
| Do world models help VLA? | [World Models](Review-World-Models) · [WAM vs VLA Robustness](Review-WAM-vs-VLA-Robustness) · [LDA-1B](RSS-2026-LDA-1B) · [mimic-video](RSS-2026-mimic-video) | No longer hypothetical: dynamics-pretrained models now beat π0.5-class VLAs on hardware (+48% dexterous, 10× sample efficiency) |
| How do we improve dexterous manipulation? | [Dexterous Manipulation](Review-Dexterous-Manipulation) · [Tactile VLA](Review-Tactile-VLA) · [ViTacFormer](RSS-2026-ViTacFormer) · [Contact-Grounded Policy](RSS-2026-Contact-Grounded-Policy) | Hand, tactile, force, in-hand — RSS 2026 shift: predict *future contact*, don't just observe it |
| How do we generalize across robots? | [Cross-Embodiment](Review-Cross-Embodiment) · hands: [DexGrasp-Zero](RSS-2026-DexGrasp-Zero) · [One-Hand](RSS-2026-One-Hand) | Embodiment transfer via canonical/camera-frame action spaces ([RobotManip](Review-Qwen-RobotManip)); now extended to 20+-DoF hands (85% zero-shot on unseen hardware) |
| How do we run a VLA on a humanoid? | [Humanoid VLA](Review-Humanoid-VLA) · [Ψ₀](Review-Psi0) · [System 0/1/2](Review-System-0-1-2) | Bipedal balance, whole-body DoF, data collection — Ψ₀ is the open reference stack (VLM + MM-DiT + RL lower body) |
| Should vision be built outside the VLM? | [Independent Visual Representation](Review-Independent-Visual-Representation) | Geometry, prediction, memory, dense encoders |
| Which training framework / codebase? | [VLA Training Frameworks](Review-VLA-Training-Frameworks) | StarVLA (modular) vs TRI VLA Foundry (full pipeline) |

---

## 2. Latest Updates

*Newest first. Full history → [[Changelog]].*

| Date | Page | Why it was added |
|---|---|---|
| 2026-07-25 | [RSS 2026 survey](RSS-2026-VLA-Manipulation-Survey) | Sydney; 210 papers, ~116 in scope; π*0.6/RECAP flagship; 6 threads + 15 per-paper pages |
| 2026-07-25 | [Ψ₀ (in-depth)](Review-Psi0) | Open humanoid loco-manip foundation model — 800 h human video + 30 h robot data beats 10× corpora |
| 2026-07-24 | [Qwen-RobotNav](Review-Qwen-RobotNav) · [Qwen-RobotWorld](Review-Qwen-RobotWorld) | In-depth reviews completing the Qwen-Robot Suite (nav specialist + language-actioned world model) |
| 2026-07-24 | [Qwen Team's VLA Program](Review-Qwen-Team-VLA) | Cross-paper: VLM4VLA → Qwen-VLA → Qwen-Robot Suite — the vision, bets, contradictions |
| 2026-07-24 | [Qwen-RobotManip (in-depth)](Review-Qwen-RobotManip) | Qwen's 2nd VLA — alignment-first scaling, camera-frame EEF, RoboChallenge #1 |
| 2026-06-11 | [VLA Training Frameworks](Review-VLA-Training-Frameworks) | StarVLA vs TRI VLA Foundry — structure, pros/cons |

---

## 3. Core Topic Reviews

*Cross-paper landings — taxonomy, comparison tables, and a decision guide each.*

### VLA Core
- [[VLA Architectures|Review-VLA-Architecture]] — 13 action-decoder categories; the canonical "what architecture?" review
- [[Independent Visual Representation|Review-Independent-Visual-Representation]] 🆕 — when vision is built *outside* the VLM (geometry / prediction / memory / dense)
- [[VLM↔Action Connection|Review-VLM-Action-Connection]] — 7 ways the VLM conditions the action expert
- [[VLA Attention|Review-VLA-Attention]] — per-family attention masks (π · GR00T · StarVLA · Qwen-VL)
- [[VLA Memory|Review-VLA-Memory]] — 6 memory architectures + decision guide
- [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]] — goal/subgoal-image VLAs vs π0.7

### Learning & Training
- [[RL for VLA|RL]] — residual · RL-token · outcome-conditioned · world-model RFT
- [[VLA Training Frameworks|Review-VLA-Training-Frameworks]] 🆕 — StarVLA (Lego-modular) vs TRI VLA Foundry (LLM→VLM→VLA)

### Robot Capability & Sensing
- [[Dexterous Manipulation|Review-Dexterous-Manipulation]] — 70+ papers; "RL is still the dex core"
- [[Tactile VLA|Review-Tactile-VLA]] — how touch enters the policy × sensor hardware × 2026 trends
- [[Cross-Embodiment|Review-Cross-Embodiment]] — one policy, many bodies (AnyBody falsifier)
- [[World Models|Review-World-Models]] — what a world model predicts × how robotics uses it
- [[System 0 / 1 / 2|Review-System-0-1-2]] — the cognitive-tier framing for humanoid stacks
- [[Humanoid VLA|Review-Humanoid-VLA]] 🆕 — whole-body & bipedal loco-manipulation: balance × high-DoF action space × data collection

### Evaluation & Robustness
- [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] — first controlled world-model-vs-VLA benchmark
- [[NVIDIA WAM thesis + Cosmos 3|Review-NVIDIA-WAM-Cosmos3]] 🆕 — NVIDIA's "imagine→act" blog + Cosmos 3 deep-dive (figures/tables)

**ML foundations:** [[ML hub|ML]] · [[Attention Variants|ML-Attention]] · [[Normalization Variants|ML-Normalization]]

---

## 4. Conference Surveys

| Venue | Year | Survey / Index | Focus |
|---|---:|---|---|
| [RSS](RSS) | 2026 | [Survey](RSS-2026-VLA-Manipulation-Survey) 🆕 | Method frontier: VLA improvement loop, humanoids, hands, evaluation (210 papers, ~116 in scope) |
| [ICRA](ICRA) | 2026 | [Survey](ICRA-2026-VLA-Manipulation-Survey) | Manipulation, deployment, sensors (728 papers) |
| [CVPR](CVPR) | 2026 | [Survey](CVPR-2026-VLA-Manipulation-Survey) | Vision-first VLA / robot perception (also [2025](CVPR-2025-VLA-Manipulation-Survey)) |
| [ICLR](ICLR) | 2026 | [Survey](ICLR-2026-VLA-Manipulation-Survey) | Learning methods, representation (~211 papers) |
| [NeurIPS](NeurIPS) | 2025 | [Survey](NeurIPS-2025-VLA-Manipulation-Survey) | Foundation-model training methods |
| [CoRL](CoRL) | 2025 | [Survey](CoRL-2025-VLA-Manipulation-Survey) | Robot learning / VLA benchmarks |
| [IROS](IROS) | 2025 | [Survey](IROS-2025-VLA-Manipulation-Survey) | Hardware, systems, deployment |
| [ICML](ICML) | 2026 | [Index](ICML-2026) | Manipulation papers at ICML (99 papers + 🏅 Top-20) |

---

## 5. Key Paper / Series Deep-Dives

*Per-paper / per-series pages — Problem → Method → Results → Significance.*

### Production / Generalist VLA
- [[π0.7|Review-pi07]] · [[π0.6|Review-pi06]] · [[π Series Evolution|pi-series-evolution]] · [[GR00T N1→N1.7|Review-GR00T-Series]] · [[Qwen-VLA|Review-Qwen-VLA]] · [[Qwen-RobotManip|Review-Qwen-RobotManip]] · [[Qwen-RobotNav|Review-Qwen-RobotNav]] · [[Qwen Team's VLA Program|Review-Qwen-Team-VLA]] · [[Ψ₀ humanoid foundation model|Review-Psi0]] 🆕

### Action Generation / Runtime
- [[AsyncVLA|Review-AsyncVLA]] · [[Discrete Diffusion VLA|Review-Discrete-Diffusion-VLA]] · [[Fast-in-Slow|Review-Fast-in-Slow]] · [[DuoCore-FS|Review-DuoCore-FS]] · [[Steerable Policies|Review-Steerable-Policies]]

### Data / Training / Evaluation
- [[LBM Co-training (TRI)|Review-LBM-Cotraining]] · [[VLM4VLA|Review-VLM4VLA]] · [[RoboMME (memory benchmark)|Review-RoboMME]] · [[Action Space: EEF vs Joint|Review-Demystifying-Action-Space]]

### Systems / World-model
- [[Genesis GENE-26.5|Review-Genesis-GENE]] · [[OmniVTA (visuo-tactile WM)|Review-OmniVTA]] · [[Qwen-RobotWorld|Review-Qwen-RobotWorld]] 🆕

---

## 6. Foundational References

- [[OpenVLA|CoRL-2024-OpenVLA]] — open autoregressive 7B VLA baseline
- [[ReKep|CoRL-2024-ReKep]] — training-free keypoint constraints
- [[AgiBot World Colosseo|IROS-2025-AgiBot-World]] — 1M+ trajectory robot dataset
- [[RoboBrain 2.0|RoboBrain-2]] — embodied-reasoning VLM

---

## 7. Page Format / Maintenance Rule

**Per-paper pages** follow a fixed format:

1. Metadata (venue · category · affiliations · traction)
2. Mermaid architecture diagram
3. Problem
4. Method
5. Results
6. Significance
7. Links to original paper / code / project
8. Links back to the venue survey and topic review

**Cross-paper reviews** should include:

1. Taxonomy
2. Comparison table
3. Design trade-offs
4. Recommended decision guide
5. Open questions

To add a page, follow `_Paper-Template.md` (path `<Venue>-<Year>-<short-name>.md`). Record additions in [[Changelog]].

> **Disclaimer.** Summaries are compiled from public listings (conference sites, arXiv, OpenReview, blogs) and are *not* substitutes for the original papers — verify numbers against the source before citing.
