# CoRL 2026 — VLA & Manipulation Survey *(preliminary, community-sourced)*

> **Venue:** 10th Conference on Robot Learning (CoRL) 2026 · **Austin, TX (JW Marriott) · Nov 9–12, 2026** (workshops Nov 9, main Nov 10–12).
> **Scale:** **687 papers accepted · 32.8% acceptance · 2,094 active submissions** (decisions announced; official per-paper program on OpenReview **not yet public**).
> **⚠️ Sourcing caveat.** There is **no official accepted-papers list yet**. This page is a **preliminary, community-sourced** selection of robot-manipulation papers whose CoRL 2026 acceptance is either **explicitly stated by the authors** (✅) or **reported/announced but not yet independently verified** (⚠️). Every listed paper is a **real arXiv preprint**; the *acceptance* is what carries the caveat. To be replaced by a full survey once the official program publishes.
> **Legend:** ✅ = author-confirmed CoRL 2026 · ⚠️ = reported/likely, unverified.

---

## 1. At a glance

- **687 accepted / 2,094 submitted (32.8%)** — CoRL stays selective and single-track. The manipulation/VLA/humanoid/WAM slice is large but not yet enumerable pre-program.
- **What the *confirmed* papers signal (§2–3):** the 2026 threads the wiki tracks are all present — **World-Action Models in a geometry-aware policy space** (SG-WAM), **visual-tactile dexterity distilled from human video** (Dex-X), **tactile-driven imitation** (Touch2Trace), **robustness-preserving VLA fine-tuning** (FiberTune), plus **whole-body humanoid loco-manipulation** and **in-context VLA**.
- **Not in scope here:** this is manipulation-centric; CoRL's locomotion/navigation/theory tracks are excluded.

---

## 2. Papers by theme *(✅ confirmed · ⚠️ reported)*

### 2.1 World-Action Models / world-model policies
- ✅ **SG-WAM: Self-Guided World Modeling in Geometry-Aware Policy Space** ([2608.01397](https://arxiv.org/abs/2608.01397)) — aligns world modeling with action generation by **predicting future dynamics in a geometry-aware, policy-derived representation space** (not pixels). A **0.9B** model with **no large-scale embodied pretraining** hits **LIBERO 98.5% / LIBERO-Plus 73%** and beats baselines in ID *and* OOD real-world eval. → the latent/representation-space WAM corner ([[World Models|Review-World-Models]], [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]]).

### 2.2 Vision-Language-Action models
- ✅ **FiberTune: Preserving Action-Fiber Visual Residuals in VLA Fine-Tuning** ([2606.08653](https://arxiv.org/abs/2606.08653)) — action-supervised fine-tuning constrains only action-changing directions and lets action-equivalent **visual structure collapse**; FiberTune adds a **training-time objective** (online action probe → filter action-predictive directions → align residuals to a **frozen visual teacher** + rank regularization), **no inference overhead**. Gains on π0.5 and OpenVLA-OFT (e.g. **+10.7 pp SR(5) on CALVIN ABC→D**; SO-101 72.7%→78.1%). → the VLA-robustness/fine-tuning thread.
- ⚠️ **StellaVLA: In-Context Structured Demonstration for Generalizable VLA** ([2608.11671](https://arxiv.org/abs/2608.11671)) — conditions on **one retrieved demo** auto-converted offline into a **structured demo** (task plan + sub-goals + verbalized 3D motion), so the policy **reasons rather than mimics pixels**; transferable across real-robot / human-hand / XR demos. Reported **#1 on VLA-Arena (0.63 vs 0.44/0.22)**. → [[In-Context Imitation|Review-In-Context-Imitation]].

### 2.3 Dexterous & visuo-tactile manipulation
- ✅ **Dex-X: Learning Visual-Tactile Dexterous Manipulation from Human Videos with Simulated Interaction** ([2609.07747](https://arxiv.org/abs/2609.07747)) — reconstructs hand-object interaction **in simulation** where physically-grounded contact gives **tactile supervision**; teacher **65.9%** (6 tasks, sim) distilled to a visual-tactile policy: **93%** real cube-picking, **53%** table-cleaning. → [[egocentric-video pretraining|Review-Egocentric-Video-Pretraining]] × [[tactile|Review-Tactile-VLA]] × [[data pyramid|Review-Dexterous-Hand-Data-Pyramid]].
- ✅ **Touch2Trace: Tactile-Driven Imitation Learning for Dexterous Cable Tracing** ([2609.15921](https://arxiv.org/abs/2609.15921)) — tactile-driven IL for **dexterous cable tracing** on a real hand: **93%** success, **zero-shot** to unseen cables/routing. → tactile-first manipulation.

### 2.4 Humanoid whole-body loco-manipulation
- ⚠️ **Coordinated Humanoid Manipulation with Choice Policies** ([2512.25072](https://arxiv.org/abs/2512.25072), Berkeley — Qi, Wang, Lin, Yi, Ma, Sreenath, **Malik**; [project](https://choice-policy.github.io/)) — **Choice Policy** = generate multiple candidate actions and **learn to score them** (fast inference + multimodal behavior), on a **modular teleop + scalable learning** stack; validated on **dishwasher loading** and **whole-body whiteboard wiping**. → [[Humanoid VLA|Review-Humanoid-VLA]].
- ⚠️ **Weave: Whole-Body Dexterous Loco-Manipulation from Human-Object Interactions** ([2609.16683](https://arxiv.org/abs/2609.16683)) — **contact-aware retargeting** of human-object interactions → jointly commands **29 body + 12 finger joints**; **92.5%** on trained interactions, **65.0%** zero-shot on unseen sequences (9 objects). → whole-body dexterity.

---

## 3. Early insights (from the confirmed set)

1. **WAM converges on *geometry-aware latent* policy spaces, not pixels.** SG-WAM predicts future dynamics in a **policy-derived geometry-aware** representation and wins OOD at **0.9B without embodied pretraining** — reinforcing the wiki's [[latent/reactive WAM|Review-World-Models]] trend and the IROS-2026 "WAM-as-scaffold/representation" read ([[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]]).
2. **Visual-tactile dexterity increasingly bootstraps from human video via sim.** Dex-X's *reconstruct-in-sim → tactile supervision → distill* pipeline is the CoRL face of the [[data-pyramid|Review-Dexterous-Hand-Data-Pyramid]] L1→L5 bridge (video → sim-tactile → policy), and tactile-first IL (Touch2Trace) keeps maturing.
3. **VLA fine-tuning is being made *robustness-preserving*.** FiberTune's "don't let action-loss collapse visual structure" is a training-time regularizer echoing the multi-task/instruction-collapse concerns in [[Multi-Task VLA|Review-Multitask-VLA]].
4. **Whole-body humanoid manipulation is a first-class CoRL 2026 theme** — coordinated multi-limb (Choice Policies) and human-interaction-retargeted whole-body dexterity (Weave) both target **body + hands together**, the [[Humanoid VLA|Review-Humanoid-VLA]] frontier.

*(Caveat: these insights rest on the small confirmed set; they should be revisited against the full program.)*

---

## 4. Caveats & how to extend

- **Acceptance verification:** ✅ entries have an author/explicit CoRL-2026 statement; ⚠️ entries are reported/likely and should be re-checked against the official OpenReview list. **ManiFlow** (2509.01819) is **CoRL 2025**, not 2026 — deliberately excluded.
- **Coverage is partial by construction** — 687 papers accepted; this lists a handful whose acceptance is publicly traceable now. Expect major gaps (grasping, sim-to-real, planning, multi-robot, mobile manipulation).
- **Next step:** promote to a full session-taxonomy survey (like [[IROS 2026|IROS-2026-VLA-Manipulation-Survey]]) once CoRL publishes the program; add per-paper in-depth pages for the flagship accepts.

---

## 5. Links

- **Official:** [corl.org](https://www.corl.org/) · [Call for Papers](https://www.corl.org/contributions/call-for-papers) · [Workshops](https://www.corl.org/program/workshops)
- **Confirmed papers:** [SG-WAM](https://arxiv.org/abs/2608.01397) · [FiberTune](https://arxiv.org/abs/2606.08653) · [Dex-X](https://arxiv.org/abs/2609.07747) · [Touch2Trace](https://arxiv.org/abs/2609.15921)
- **Related topic reviews:** [[World Models|Review-World-Models]] · [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]] · [[Multi-Task VLA|Review-Multitask-VLA]] · [[In-Context Imitation|Review-In-Context-Imitation]] · [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] · [[Humanoid VLA|Review-Humanoid-VLA]] · [[Egocentric Video Pre-Training|Review-Egocentric-Video-Pretraining]]
- **Other venue surveys:** [[IROS 2026|IROS-2026-VLA-Manipulation-Survey]] · [[RSS 2026|RSS-2026-VLA-Manipulation-Survey]] · [[ICML 2026|ICML-2026]] · [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[CVPR 2026|CVPR-2026-VLA-Manipulation-Survey]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[Reviews]] · [[Home]]
