# IROS 2026 — VLA & Manipulation Survey

> **Venue:** IEEE/RSJ IROS 2026 · **Pittsburgh, USA · Sep 27 – Oct 1, 2026** · David L. Lawrence Convention Center.
> **Source:** the **official IROS 2026 program** ([2026.ieee-iros.org/program](https://2026.ieee-iros.org/program/), public, login-free). Paper decisions announced **Jun 16, 2026**; **1,900+ contributed papers**, each presented as **both a talk and a poster** across 15 focused + 8 lightning rooms.
> **⚠️ Sourcing caveat.** Compiled **before the conference** (Sep 2026): the program lists **titles + authors + sessions** but **abstracts are not yet public** (they publish to IEEE Xplore at/after the conference). This survey is therefore **title- and session-level, verified against the official program** — not abstract-verified like the [[RSS 2026|RSS-2026-VLA-Manipulation-Survey]] / [[ICML 2026|ICML-2026]] surveys. Per-paper deep dives await Xplore.

---

## 1. At a glance

- **1,900+ papers** total; manipulation, dexterity, imitation/policy learning, and VLA/LLM are a **major slice** of the technical program.
- **The program is organized into named focused sessions** (the venue's topical taxonomy) — §2 maps the in-scope ones. This is the most reliable pre-conference signal of what IROS 2026 emphasizes.
- **Theme of the keynotes:** *"Open Problems and Perspective Shifts,"* plus a plenary panel on the **Specialist/Generalist debate** — directly relevant to the VLA generalist-policy thread.
- **The manipulation center of gravity (from session names):** *policy learning at scale*, *VLA robustness/efficiency*, *in-context & demonstration-efficient imitation*, *dexterous grasping*, and *LLM/language in the control loop*.

---

## 2. The in-scope session taxonomy (official focused sessions)

IROS 2026 names its sessions around specific topics; these are the manipulation/VLA-relevant ones (≈40 focused + lightning sessions):

**A. Learning & policy for manipulation**
Shaping the Learning Problem for Robot Control · Making Imitation Learning Faster and Leaner · RL for Contact-Rich Manipulation Skills (×2) · Planning Manipulation for Assembly and Deformable Objects · Humans in the Robot Learning Loop · Building Robustness into Learned Robot Control · Generalization and Robustness in Learned Manipulation · Learning and Stress-Testing Robot Skill Models · Force and Motion in Learning from Demonstration · Data-Efficient Policy Learning for Manipulation · Representations for Generalizable Manipulation Policies · Learning Smarter Policies for Robot Manipulation · Scaling Up Robot Policy Learning · Advancing Policy Learning for Robotic Manipulation · Making RL Practical for Manipulation · Refining Learned Policies for Precision Contact Tasks

**B. VLA / LLM / foundation models**
**Extending Vision-Language-Action Model Capabilities** · **Building Memory into Vision-Language Robot Agents** · Putting Language Models in the Control Loop · LLM Agents Reasoning Through Robot Tasks · Constraint-Guided Reasoning for Long-Horizon Manipulation · Verification and Safety for LLM-Guided Planning

**C. Dexterous & grasping**
Generalizable Dexterous Grasping · Building Dexterous Manipulation Skills · Contact Sensing and Design for Dexterous Hands · Sensing Touch for Smarter Grasping · Sensing Contact for Steadier Grasping · Perception and Staging for In-Hand Manipulation · Sharpening Perception for Robotic Grasping · Grounding Manipulation Policies in 3D Perception · Dexterous Hands and Wrists for Assistive Robotics · Building Better Interfaces for Dexterous Teleoperation

**D. Contact-rich & perception-for-manipulation**
Planning Contact-Rich Manipulation Sequences · Perception and Learning for Robot/Robust Manipulation · Sensing Contact for Smarter Manipulation · Planning Manipulation Under Uncertainty and Constraints

---

## 3. Sampled papers by theme *(extracted from the official program; titles verified, abstracts pending)*

### 3.1 Vision-Language-Action models — *"Extending VLA Capabilities"* session
- **AnyCamVLA** (#359) — zero-shot **camera/viewpoint** adaptation for viewpoint-robust VLAs.
- **LangGap** (#522) — diagnosing and **closing the language gap** in VLAs (the instruction-following pathology — cf. [[Multi-Task VLA|Review-Multitask-VLA]], [[LangForce|ICML-2026-LangForce]]).
- **OG-VLA** (#3972) — **orthographic image generation** for a 3D-aware VLA.
- **BFA++** (#215) — hierarchical best-feature-aware **token pruning** for multi-view VLA (efficiency).
- **Safe-Night VLA** (#2899) — **thermal-perceptive** VLA for safety-critical low-light tasks.
- **From Code to Action** (#2158) — hierarchical learning of **diffusion-VLM** policies.
- *(efficiency cross-listed)* **Fast Enough to Act** — spatio-temporal **visual-token merging** for low-latency robotic VLMs/VLAs.

### 3.2 Scaling & RL for policy learning — *"Scaling Up Robot Policy Learning"*
- **VLA-RL** (#4707) — masterful, general manipulation via **scalable reinforcement learning** on a VLA.
- **Trajectory-Consistent Flow Matching** (#3959) — robust **visuomotor flow-matching** policy learning.
- **LAR-MoE** (#1956) — **latent-aligned routing for Mixture-of-Experts** in robotic imitation (cf. [[Multi-Task VLA|Review-Multitask-VLA]] MoE cluster).
- **Compositional Average-Velocity Modeling** (#4500) — efficient **diffusion offline RL**.

### 3.3 In-context & demonstration-efficient imitation — *"Making Imitation Learning Faster and Leaner"* + scaling
- **RoboSSM** (#3133) — **scalable in-context imitation learning via state-space models** (cf. [[In-Context Imitation|Review-In-Context-Imitation]]).
- **ICLR: In-Context Imitation Learning with Visual Reasoning** — in-context demo-following with visual reasoning.
- **IMLE-VLA** — **fast single-step** action generation for VLA policies (real-time).
- **ESPADA** — semantics-aware **demonstration downsampling** for faster imitation.
- **What Can Robot Foundation Models Learn from Limited Human Demonstrations?** — fine-tuning with **human task priors**.

### 3.4 Manipulation policy — *"Advancing Policy Learning for Robotic Manipulation"*
- **MaskVLA** — **visual masking against trajectory overfitting** of a VLA.
- **SynthLA** — **synthetic language-action** multi-task policies for zero-shot real-world manipulation.
- **Jointly Learning Predicates and Actions** — zero-shot **skill composition**.
- **RobustFuzz** — semantic-disturbance **benchmark** for learned embodied policies.
- **Prior Reinforce** — goal-conditioned dynamic manipulation with limited trials.

### 3.5 Language / reasoning in the loop — *"Putting Language Models in the Control Loop"* / LLM-agents
- **NL2SpaTiaL** — geometric **spatio-temporal logic specs from natural language** for manipulation.
- **AURORA** — dual-verification with adaptive rollback for **LLM agents**.
- *(session also covers)* Constraint-Guided Reasoning for Long-Horizon Manipulation · Verification & Safety for LLM-Guided Planning.

---

## 4. What IROS 2026 signals (from the session structure)

1. **VLA has its own dedicated sessions** (Extending VLA Capabilities; Building Memory into VL Robot Agents) — VLA is now a first-class IROS track, not scattered. The emphasis skews to **robustness (viewpoint, language gap, adversarial), efficiency (token pruning/merging, single-step), and memory** — maturity concerns, not just new backbones.
2. **Policy-learning at scale is the largest cluster** (~16 sessions) — **scaling, data-efficiency, generalization/robustness, RL-made-practical** dominate over novel action-head architectures. VLA-RL and MoE-routing (LAR-MoE) echo the [[Multi-Task VLA|Review-Multitask-VLA]] fixes.
3. **In-context / demonstration-efficient imitation is a visible sub-theme** (RoboSSM, ICLR-visual-reasoning, ESPADA, human-task-prior fine-tuning) — converging with the [[In-Context Imitation|Review-In-Context-Imitation]] and [[egocentric-video pretraining|Review-Egocentric-Video-Pretraining]] threads.
4. **Dexterous manipulation stays hardware-and-contact-heavy** (10 sessions) — grasping, tactile/contact sensing, in-hand, teleop interfaces — the applied counterpart to the [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]].
5. **The Specialist/Generalist plenary debate** frames IROS 2026's meta-question — exactly the [[single-checkpoint multi-robot|Review-Single-Checkpoint-Multi-Robot]] / generalist-VLA tension.

**Positioning vs other 2026 venues:** where ICLR/ICML/RSS 2026 pushed *new architectures & representations*, **IROS 2026 reads as the robustness/efficiency/deployment counterpart** — the manipulation program is heavy on making learned & VLA policies *work reliably, efficiently, and from little data*.

---

## 5. Caveats & how to extend this page

- **Titles verified against the official program; abstracts, author lists, and per-paper detail are pending IEEE Xplore** (publishes at/after the conference). Numbers like `#359` are the program paper IDs.
- **Coverage:** §3 samples the most VLA/manipulation-central sessions; the full in-scope set is ~40 sessions (§2). This page can be upgraded to a full per-paper index (like [[RSS 2026 Papers|RSS-2026-Papers]]) once Xplore abstracts are available.
- Intermediates saved during extraction: `iros26/sessions.md` (scratchpad).

---

## 6. Links

- **Official program:** [2026.ieee-iros.org/program](https://2026.ieee-iros.org/program/) · [Contributed talks](https://2026.ieee-iros.org/program/contributed_talks/) · [Poster sessions](https://2026.ieee-iros.org/program/poster_sessions/)
- **Related topic reviews:** [[Multi-Task VLA|Review-Multitask-VLA]] · [[In-Context Imitation|Review-In-Context-Imitation]] · [[Egocentric Video Pre-Training|Review-Egocentric-Video-Pretraining]] · [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] · [[Single-Checkpoint Multi-Robot|Review-Single-Checkpoint-Multi-Robot]] · [[Real-Time Execution|Review-Realtime-Execution]]
- **Other venue surveys:** [[RSS 2026|RSS-2026-VLA-Manipulation-Survey]] · [[ICRA 2026|ICRA-2026-VLA-Manipulation-Survey]] · [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[CVPR 2026|CVPR-2026-VLA-Manipulation-Survey]] · [[ICML 2026|ICML-2026]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[Reviews]] · [[Home]]
