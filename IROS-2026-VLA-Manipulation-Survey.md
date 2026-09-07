# IROS 2026 — VLA & Manipulation Survey

> **Venue:** IEEE/RSJ IROS 2026 · **Pittsburgh, USA · Sep 27 – Oct 1, 2026** · David L. Lawrence Convention Center.
> **Source:** the **official IROS 2026 program** ([2026.ieee-iros.org/program](https://2026.ieee-iros.org/program/), public, login-free). Paper decisions announced **Jun 16, 2026**; **1,900+ contributed papers**, each presented as **both a talk and a poster** across 15 focused + 8 lightning rooms.
> **Sourcing note.** Compiled from the official program **before the conference** (Sep 2026). The program's searchable index exposes **titles + authors + affiliations + abstracts** (searches run locally in-browser), so summaries here are **abstract-informed and program-verified**. Final IEEE Xplore versions publish at/after the conference; treat paper IDs (`#…`) as program IDs.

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

> **Out of scope — navigation & mobility.** IROS 2026 also runs a large **navigation** cluster (*Learning Robust Control for Visual Navigation · Safe and Predictive Robot Navigation · Modeling Motion and Environment for Navigation · Understanding and Navigating Crowded Social Spaces · Anticipating and Navigating Around Humans · New Signals and Maps for Drone Navigation*, plus VLN/social-nav and world-model-for-navigation work like NavThinker). This survey is manipulation-scoped; the **manipulation↔navigation crossover** (mobile manipulation, loco-manipulation, joint nav+manip planning) is where the two meet — see the navigation links in §7.

---

## 3. Sampled papers by theme *(extracted from the official program; titles + authors + abstracts available)*

### 3.1 Vision-Language-Action models — *"Extending VLA Capabilities"* session
- **AnyCamVLA** (#359) — zero-shot **camera/viewpoint** adaptation for viewpoint-robust VLAs.
- **LangGap** (#522) — diagnosing and **closing the language gap** in VLAs (the instruction-following pathology — cf. [[Multi-Task VLA|Review-Multitask-VLA]], [[LangForce|ICML-2026-LangForce]]).
- **OG-VLA** (#3972) — **orthographic image generation** for a 3D-aware VLA.
- **BFA++** (#215) — hierarchical best-feature-aware **token pruning** for multi-view VLA (efficiency).
- **Safe-Night VLA** (#2899) — **thermal-perceptive** VLA for safety-critical low-light tasks.
- **From Code to Action** (#2158) — hierarchical learning of **diffusion-VLM** policies.
- **[[AtomVLA|IROS-2026-AtomVLA]]** (#33) 📄 — subtask-aware VLA + **latent world-model scoring** for offline GRPO post-training (LIBERO 97.0%). *(full-paper analysis)*
- *(efficiency cross-listed)* **[[IMLE-VLA|IROS-2026-IMLE-VLA]]** (#4624) 📄 — single-step action head (55 Hz, LIBERO 98.0%) · **Fast Enough to Act** — spatio-temporal **visual-token merging** for low-latency VLAs.

### 3.2 Scaling & RL for policy learning — *"Scaling Up Robot Policy Learning"*
- **[[VLA-RL|IROS-2026-VLA-RL]]** (#4707) 📄 — masterful, general manipulation via **scalable reinforcement learning** on a VLA (OpenVLA-7B +4.5% LIBERO; real 60→90%). *(full-paper analysis)*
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

## 3.6 ⭐ Representative papers by technical theme (full-coverage selection)

**Selection criterion:** one **technically representative** paper per distinct *technical theme* across the in-scope program — chosen for **methodological distinctiveness** (a clearly different mechanism), not by lab/vendor prestige or citation. The aim is to cover the **technical space** of IROS 2026 manipulation; each has an in-depth full-paper analysis (📄).

| Technical theme | Representative paper | Core mechanism |
|---|---|---|
| VLA efficiency / real-time | **[[IMLE-VLA\|IROS-2026-IMLE-VLA]]** 📄 | single-step cIMLE action head (55 Hz) |
| Scalable online RL for VLA | **[[VLA-RL\|IROS-2026-VLA-RL]]** 📄 | trajectory-as-conversation + VLM process-reward |
| WM as offline critic (post-training) | **[[AtomVLA\|IROS-2026-AtomVLA]]** 📄 | latent-WM scoring → offline GRPO |
| WM as cross-embodiment interface | **[[Scaling Cross-Embodiment WM\|IROS-2026-Cross-Embodiment-WM]]** 📄 | particle-based shared WM + MPC |
| WM as humanoid distillation scaffold | **[[DreamMimic\|IROS-2026-DreamMimic]]** 📄 | RSSM latent dynamics as distillation supervision |
| Bimanual — unified 3D policy | **[[3D FlowMatch Actor\|IROS-2026-3D-FlowMatch-Actor]]** 📄 | 3D-scene-token flow matching, single+dual-arm |
| Bimanual — symmetry prior | **[[EquiBim\|IROS-2026-EquiBim]]** 📄 | bilateral-equivariant policy |
| In-context imitation — long context | **[[RoboSSM\|IROS-2026-RoboSSM]]** 📄 | state-space model (linear, extrapolates) |
| In-context imitation — intent | **[[ICLR: Visual Reasoning\|IROS-2026-ICLR-Visual-Reasoning]]** 📄 | image-space reasoning traces |
| Long-horizon memory (retrofit) | **[[TempoFit\|IROS-2026-TempoFit]]** 📄 | training-free KV-cache memory |
| Dexterous grasping — keypoint VLA | **[[DexKP-VLA\|IROS-2026-DexKP-VLA]]** 📄 | VLM semantics → keypoints → optimizer, zero-shot |
| Dexterous grasping — reasoning | **[[VCoT-Grasp\|IROS-2026-VCoT-Grasp]]** 📄 | end-to-end grasp FM + visual chain-of-thought |
| Deformable + tactile-in-loop | **[[MrGrasp\|IROS-2026-MrGrasp]]** 📄 | multi-rate VTLA, fast tactile loop under VLM planner |
| In-hand reorientation | **[[Proprioceptive Transformer\|IROS-2026-Proprioceptive-Transformer]]** 📄 | joint-sensing-only cube rotation (award finalist) |
| Sim-to-real + articulated objects | **[[Articulated-Tools Sim2Real\|IROS-2026-Articulated-Tools-Sim2Real]]** 📄 | sim base + hardware-demo tactile refinement |
| Force-from-demonstration | **[[FILIC\|IROS-2026-FILIC]]** 📄 | dual-loop force-guided IL + impedance, no F/T sensor |

*Coverage note:* this set now spans **17 technical themes** — efficiency · RL · WM-as-scaffold (3 modes) · bimanual (2) · in-context (2) · memory · dexterous grasping (2) · deformable+tactile · in-hand · sim-to-real · force-LfD. This covers the manipulation program's core technical space; the remaining sessions in §2 are variations within these themes.

---

## 4. What IROS 2026 signals (from the session structure)

1. **VLA has its own dedicated sessions** (Extending VLA Capabilities; Building Memory into VL Robot Agents) — VLA is now a first-class IROS track, not scattered. The emphasis skews to **robustness (viewpoint, language gap, adversarial), efficiency (token pruning/merging, single-step), and memory** — maturity concerns, not just new backbones.
2. **Policy-learning at scale is the largest cluster** (~16 sessions) — **scaling, data-efficiency, generalization/robustness, RL-made-practical** dominate over novel action-head architectures. VLA-RL and MoE-routing (LAR-MoE) echo the [[Multi-Task VLA|Review-Multitask-VLA]] fixes.
3. **In-context / demonstration-efficient imitation is a visible sub-theme** (RoboSSM, ICLR-visual-reasoning, ESPADA, human-task-prior fine-tuning) — converging with the [[In-Context Imitation|Review-In-Context-Imitation]] and [[egocentric-video pretraining|Review-Egocentric-Video-Pretraining]] threads.
4. **Dexterous manipulation stays hardware-and-contact-heavy** (10 sessions) — grasping, tactile/contact sensing, in-hand, teleop interfaces — the applied counterpart to the [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]].
5. **The Specialist/Generalist plenary debate** frames IROS 2026's meta-question — exactly the [[single-checkpoint multi-robot|Review-Single-Checkpoint-Multi-Robot]] / generalist-VLA tension.

**Positioning vs other 2026 venues:** where ICLR/ICML/RSS 2026 pushed *new architectures & representations*, **IROS 2026 reads as the robustness/efficiency/deployment counterpart** — the manipulation program is heavy on making learned & VLA policies *work reliably, efficiently, and from little data*.

---

## 5. Trend deep-dives (three requested lenses)

### 5.1 World-Action Models — *WAMs move from generation to manipulation policy & data*
IROS 2026 has a substantial world-model manipulation cluster, and the center of gravity has shifted from *pretty video generation* toward **using the WAM as policy, evaluator, or data engine**:
- **WAM as VLA post-training / policy:** **[[AtomVLA|IROS-2026-AtomVLA]]** 📄 — scalable post-training for manipulation via **predictive *latent* world models** used as a critic for **offline GRPO** (reconstruction-free, deployable corner — cf. [[ω-0|Review-Omega0]], [[DYNA-2|Review-Dyna2]]); **RoDyn** — an interactive **robot-dynamic 2.5D world model** for manipulation; **Generalizable Robotic Insertion with World Models** (contact-rich). *(AtomVLA has a full-paper analysis)*
- **WAM × cross-embodiment / dexterity:** **[[Scaling Cross-Embodiment World Models|IROS-2026-Cross-Embodiment-WM]]** 📄 — a **particle-based WM as a *shared geometric interface*** across human/robot hands + MPC (cf. [[Cross-Embodiment|Review-Cross-Embodiment]]).
- **WAM × humanoid:** **[[DreamMimic|IROS-2026-DreamMimic]]** 📄 — whole-body loco-manipulation via a WM used as **distillation supervision + representation** (RSSM repurposed, not for planning); **Learning Versatile Humanoid Manipulation with Touch Dreaming** — a *tactile* world model.
- **WAM as data factory / evaluator:** **RoboDream** — **compositional world models for scalable robot data synthesis**; **GrndCtrl** — grounding world models via self-supervised reward alignment; plus surgical-policy online evaluation via a world foundation model.

**Insight:** IROS 2026 confirms the [[World Models|Review-World-Models]] thesis at the *systems* level — the live questions are **latent-vs-pixel** (AtomVLA's latent WAM), **cross-embodiment scaling**, and **WAM-as-data/eval**, not whether WAMs help. The reconstruction-free **latent** WAM (deployable, low-latency) is the ascendant flavor, echoing [[ω-0|Review-Omega0]]/[[DYNA-2|Review-Dyna2]].

**🆕 WAM-vs-VLA trend update (from the full-coverage set).** A sharper pattern emerges once you look across *all* the IROS 2026 WAM papers: **the world model is being pushed out of the inference loop and into the training/representation scaffold.** Not one of the representative WAM papers runs the WM as the *deployed* policy —
- **[[AtomVLA|IROS-2026-AtomVLA]]:** WM = **offline RL critic** (scores chunks, absent at deploy);
- **[[DreamMimic|IROS-2026-DreamMimic]]:** WM = **distillation supervisor + representation** (RSSM repurposed away from planning; student is a plain vision policy);
- **[[Scaling Cross-Embodiment WM|IROS-2026-Cross-Embodiment-WM]]:** WM = **shared cross-embodiment interface** feeding classical **MPC**, not an end-to-end VLA.

This **extends** (not overturns) the convergence story in [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]] and [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]]: the 2025 debate was "WAM-backbone (imagine→act, in-path, 3–4× latency) vs VLA." IROS 2026 answers by **dissolving the versus** — the WAM survives as **critic / distillation-teacher / shared-representation / MPC-model**, i.e. a *training-time or representational* component, while the *deployed controller stays a reactive VLA/policy*. So the honest read is **not "WAM beats VLA" but "the WAM is being absorbed as scaffolding around a reactive VLA"** — the in-path generative WAM (DreamZero/Cosmos-Policy) is now the minority position, and the latency objection ([[Review-WAM-vs-VLA-Robustness]]) is sidestepped by construction.

### 5.2 Memory & In-Context Learning — *a first-class IROS track*
IROS 2026 gives memory its own focused session (**"Building Memory into Vision-Language Robot Agents"**) plus an in-context-imitation thread — the applied face of [[VLA Memory|Review-VLA-Memory]], [[RoboMME|Review-RoboMME]], and [[In-Context Imitation|Review-In-Context-Imitation]]:
- **Long-horizon memory representations:** **GaussMemory** — task-driven **3D Gaussian scene memory**; **PROMPT** — **probabilistic memory trees** for efficient skill reuse; **[[TempoFit|IROS-2026-TempoFit]]** 📄 — plug-and-play **layer-wise temporal KV memory** for long-horizon VLA (the KV-cache-as-memory route, cf. [[RoboTTT|Review-RoboTTT]]).
- **In-context imitation (watch-a-demo, no per-task FT):** **[[RoboSSM|IROS-2026-RoboSSM]]** 📄 — scalable in-context imitation via **state-space models** (linear-cost long context); **[[ICLR|IROS-2026-ICLR-Visual-Reasoning]]** (USC) 📄 — in-context imitation with **visual reasoning traces** (jointly generate anticipated image-space trajectories + actions), improving unseen-task generalization. *(full-paper analysis)*
- **Demonstration efficiency:** **[[IMLE-VLA|IROS-2026-IMLE-VLA]]** 📄 — single-step action generation (55 Hz, LIBERO **98.0%**), **ESPADA** — semantics-aware demo downsampling (~2× speedup), **"What Can Robot FMs Learn from Limited Human Demonstrations?"** (Toyota) — human-task-prior fine-tuning.

**Insight:** the memory field is bifurcating into **explicit structured memory** (3D-Gaussian scene, memory trees) vs **parametric/context memory** (KV-cache, state-space, fast-weights) — exactly the [[In-Context Imitation §2|Review-In-Context-Imitation]] taxonomy, now with hardware-facing instances. **State-space models (RoboSSM) and KV-memory (TempoFit) are the efficiency answer to the long-context latency wall** that [[RoboTTT|Review-RoboTTT]] attacks with fast weights.

### 5.3 Bimanual & Humanoid manipulation — *whole-body + two-hand coordination goes mainstream*
Two-arm and humanoid manipulation are a large, distinct cluster:
- **Bimanual policy & coordination:** **[[EquiBim|IROS-2026-EquiBim]]** 📄 — **symmetry-equivariant** bimanual policy; **[[3D FlowMatch Actor|IROS-2026-3D-FlowMatch-Actor]]** 📄 (CMU/NVIDIA) — one 3D policy for single **and** dual-arm, **+41.4%** on PerAct2, ~30× faster; **Unified Learning of Temporal Task Structure and Action Timing** for bimanual; **Grasp, Handover, Rotate** — bimanual reorientation via **compositional diffusion + energy-based** models; **HapticVLA** — contact-rich bimanual VLA that needs **no inference-time tactile**. *(EquiBim & 3DFA have full-paper analyses)*
- **Bimanual planning / language:** **Grounded Vision-Language Interpreter for Long-Horizon Bimanual TAMP**; **Prompt-To-Product** — generative **assembly** via bimanual manipulation.
- **Bimanual data & retargeting:** **Scalable Multi-Task Data Generation via RL for Language-Conditioned Bimanual Dexterous** manipulation; **SPIDER** — scalable **physics-informed dexterous retargeting** (cf. [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] L4).
- **Humanoid whole-body loco-manipulation:** **ULTRA** — unified multimodal whole-body control; **CEER** — compliant end-effector + root as a **unified hierarchical interface**; **OmniDP** — **beyond-FOV** large-workspace humanoid manipulation via omnidirectional 3D perception; **AGILE** (workflow), **SteadyTray** (residual-RL balancing); **Responsibility-Induced Specialized Experts** — a **MoE-VLA** for humanoid loco-manipulation (cf. [[Multi-Task VLA|Review-Multitask-VLA]], [[HiMoE-VLA|Review-HiMoE-VLA]]).

**Insight:** the frontier is **coordination structure**, not just adding a second arm — symmetry/equivariance (EquiBim), unified single/dual-arm policies (3D FlowMatch), explicit temporal-timing models, and **whole-body interfaces** that fold locomotion + two-hand manipulation into one controller (ULTRA/CEER). **Data is the bottleneck** — hence RL-based bimanual data generation and physics-informed retargeting (SPIDER). This is the hardware-grounded counterpart to [[Ψ₀|Review-Psi0]]/[[Humanoid VLA|Review-Humanoid-VLA]], and MoE-for-humanoid-VLA shows the [[multi-task interference|Review-Multitask-VLA]] fixes reaching whole-body control.

---

## 6. Caveats & how to extend this page

- **Titles + authors + abstracts are program-verified** (the program's local search exposes them); final camera-ready versions land on IEEE Xplore at/after the conference. Numbers like `#359` are program paper IDs.
- **Coverage:** §3 and §5 sample the most VLA/manipulation-central sessions and the three requested lenses (WAM, memory/in-context, bimanual/humanoid); the full in-scope set is ~40 sessions (§2). This page can be upgraded to a full per-paper index (like [[RSS 2026 Papers|RSS-2026-Papers]]) with abstract summaries per paper.
- Intermediates saved during extraction: `iros26/sessions.md` (scratchpad).

---

## 7. Links

- **Official program:** [2026.ieee-iros.org/program](https://2026.ieee-iros.org/program/) · [Contributed talks](https://2026.ieee-iros.org/program/contributed_talks/) · [Poster sessions](https://2026.ieee-iros.org/program/poster_sessions/)
- **Related topic reviews:** [[Multi-Task VLA|Review-Multitask-VLA]] · [[In-Context Imitation|Review-In-Context-Imitation]] · [[Egocentric Video Pre-Training|Review-Egocentric-Video-Pretraining]] · [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] · [[Single-Checkpoint Multi-Robot|Review-Single-Checkpoint-Multi-Robot]] · [[Real-Time Execution|Review-Realtime-Execution]]
- **Navigation & mobility (adjacent — out of this survey's manipulation scope):** [[Qwen-RobotNav|Review-Qwen-RobotNav]] · [[Embodied-Nav Foundation Model|ICLR-2026-Embodied-Nav-FM]] · [[OmniVLA-Nav|ICRA-2026-OmniVLA-Nav]] · [[CompassNav|ICLR-2026-CompassNav]] · [[CE-Nav|ICLR-2026-CE-Nav]] · [[Executable-3DGS-Nav|ICLR-2026-Executable-3DGS-Nav]] · **crossover:** [[Joint Navigation & Manipulation Planning|ICML-2026-Joint-Navigation-and-Manipulation-Planning]] · [[Humanoid loco-manipulation|Review-Humanoid-VLA]]
- **Other venue surveys:** [[RSS 2026|RSS-2026-VLA-Manipulation-Survey]] · [[ICRA 2026|ICRA-2026-VLA-Manipulation-Survey]] · [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[CVPR 2026|CVPR-2026-VLA-Manipulation-Survey]] · [[ICML 2026|ICML-2026]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[Reviews]] · [[Home]]
