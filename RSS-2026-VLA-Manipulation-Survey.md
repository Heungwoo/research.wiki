# RSS 2026 — VLA & Manipulation Survey

> **Venue:** Robotics: Science and Systems (RSS) 2026 · **Sydney, Australia · July 13–17, 2026**
> Compiled from the official accepted-papers program ([roboticsconference.org/program/papers](https://roboticsconference.org/program/papers/), July 2026 snapshot; all abstracts verified against the per-paper program pages).

## At a glance

- **210 accepted papers** across 21 oral sessions — RSS stays deliberately small and selective (contrast [[ICRA 2026|ICRA-2026-VLA-Manipulation-Survey]]'s ~2,820).
- **Manipulation is the center of gravity: ~116 of 210 papers (~55%)** fall in scope for this wiki — three dedicated Manipulation sessions (27), a VLA Models session (9), three Imitation Learning sessions (28), Humanoids (13), World Models & Memory (9), plus manipulation-heavy papers throughout RL, Datasets & Benchmarks, Robot & Sensor Design, Perception, and Planning.
- **The flagship:** [[π*0.6 + RECAP|PI-RECAP]] — Physical Intelligence's "a VLA That Learns From Experience" — headlines the VLA session: hours-long laundry folding in real homes, factory box assembly, and espresso making, with RL from deployment experience more than doubling throughput and roughly halving failure rates on the hardest tasks.
- **Session census (in-scope):** Manipulation 1–3 · VLA Models · Imitation Learning 1–3 · Humanoids · World Models & Memory · RL (7/9 papers dexterity- or manipulation-relevant) · Datasets & Benchmarks (9/9 relevant) · plus hands/tactile hardware in Robot & Sensor Design.

## The research flow — what RSS 2026 says the field is doing

Where [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] was the architecture conference, [[CVPR 2026|CVPR-2026-VLA-Manipulation-Survey]] the perception conference, and [[ICRA 2026|ICRA-2026-VLA-Manipulation-Survey]] the deployment conference, **RSS 2026 is the *improvement-loop* conference**: the dominant question is no longer "how do we build a VLA?" but "**how does a deployed policy get better — from its own experience, from human video, from touch, and how do we even measure that it did?**"

Six threads carry the program:

1. **RL-from-experience reaches production VLAs.** π*0.6/RECAP (#87) is the anchor: advantage-conditioned policies ingesting demonstrations, rollouts, and corrections at deployment scale. Around it, a full ecosystem forms — RLux-VLA (#89, a unified RL-for-VLA training framework), continual-learning VLAs via reinforcement fine-tuning (#86), self-improving policies through compositional world models (#12), Q-functions extracted from BC for on-robot RL (#153), diffusion-timestep-modulated pretraining for exploration (#208), generator–verifier autonomous improvement (#79), and Robometer's trajectory-comparison reward models (#140). The "VLA improvement loop" is now a first-class research object, not a workshop topic.
2. **Human video → robot skill transfer matures — and bifurcates.** One camp shows *emergence*: PI's co-training study (#72) finds human-to-robot transfer emerges once robot pre-training is diverse enough, nearly doubling generalization on human-only settings. The other camp shows *decoupling*: [[Ψ₀|Review-Psi0]] (#21) argues co-training human and humanoid action distributions is suboptimal and wins with staged training (800 h human video + 30 h robot data beating 10× corpora by >40 pp). Around them: DexImit (#3, monocular human video → bimanual dexterity), TactAlign (#6, tactile-glove H2R transfer), EgoVerse (#92, the global egocentric dataset — also in [[Qwen-RobotManip|Review-Qwen-RobotManip]]'s corpus), EgoHumanoid (#204), [[HoMMI|RSS-2026-HoMMI]] (#205, robot-free whole-body mobile-manipulation data), SoftAct (#202), and UMI-Underwater (#9). The shared bet: the demonstration bottleneck breaks on humans, not teleop fleets.
3. **Video/world models challenge the VLA backbone itself.** [[mimic-video|RSS-2026-mimic-video]] (#77) makes the frontal argument — VLM backbones are "blind to physical causality"; a video-pretrained backbone + inverse-dynamics action decoder yields 10× sample efficiency. [[LDA-1B|RSS-2026-LDA-1B]] (#210) scales a unified world-model formulation (dynamics + policy + forecasting in DINO latent space) to 1B on 30k hours and beats π0.5 by up to 48% on dexterous tasks. CauVA (#16), Act2Goal (#15), the Interactive World Simulator (#18), and simulation-distilled world models (#17) round out a session arguing that *dynamics knowledge, not just semantics, belongs in pre-training* — the same thesis as [[Review-World-Models]]'s WAM line.
4. **Touch and contact become policy-level citizens.** Not sensors bolted onto VLAs (the ICRA framing) but contact as *representation*: [[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]] (#5) predicts coupled robot-state + tactile trajectories and grounds them through a contact-consistency map; [[ViTacFormer|RSS-2026-ViTacFormer]] (#129) learns cross-attended visuo-tactile latents with autoregressive tactile *prediction* (~50% higher success, 11-stage long-horizon dexterity); TouchGuide (#78) steers pretrained visuomotor policies with touch at inference time; Contact-Anchored Policies (#141) replace language conditioning with contact points; Force Policy (#128), TACTIC (#60, whole-arm contact), Semantic Contact Fields (#4), and HydroShear (#155, shear-accurate tactile sim-to-real) complete the picture.
5. **Dexterous hands go cross-embodiment.** The hand community adopts the cross-embodiment agenda wholesale: [[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]] (#122) hits 85% zero-shot grasp success on unseen hands via morphology-aligned graphs; [[One Hand to Rule Them All|RSS-2026-One-Hand]] (#124) canonicalizes hand URDFs into a parameterized representation with a learnable morphology latent (81.9% zero-shot on an unseen 3-finger hand); DexEvolve (#59) scales grasp-synthesis data evolutionarily; sim-to-real RL delivers reactive catching (#148), in-hand reorientation from monocular RGB via 3DGS (#150), zero-shot tool use (#151), and extrinsic dexterity in clutter (#149). Hardware keeps pace (CRAFT tendon hand #192, LightTact #193, super-resolution skin #199).
6. **The evaluation crisis gets institutional answers.** The community's response to benchmark distrust (cf. [[RobotManip's manifesto|Review-Qwen-RobotManip]]): [[PolaRiS|RSS-2026-PolaRiS]] (#62) turns phone scans into simulation evals that actually rank real-world generalist policies (600 real + 93k sim rollouts of validation); [[LIBERO-X|RSS-2026-LIBERO-X]] (#97) rebuilds LIBERO with hierarchical perturbation protocols; RoboLab (#96), MolmoSpaces (#91, AllenAI's open manipulation+navigation ecosystem), OopsieVerse (#98, damage-aware safety), Beyond Binary Success (#76, statistically rigorous policy comparison), Betting-based sim-to-real evaluation (#90), and offline policy evaluation via discounted liveness (#154). Evaluation methodology is now a publishable contribution class of its own.

**Cross-cutting observation:** the [[TRI LBM co-training study|RSS-2026-LBM-Cotraining-Study]] (#7 — 89 policies, 58k sim + 2,835 real rollouts) lands as the definitive empirical anchor for the field's data-mixing questions, confirming at scale what [[the ICLR study|Review-LBM-Cotraining]] began: VL and cross-embodiment co-training deliver cumulative generalization gains, while **discrete action tokens again show no significant benefit** — the third independent nail (after LBM-1 and the Qwen program's omission) in the discrete-action-token coffin.

## Themed reading list

### 1. RL & self-improvement for VLAs
- **[[π*0.6 + RECAP|PI-RECAP]]** (#87) — the flagship; advantage-conditioned RL over heterogeneous deployment experience; 2× throughput / ~½ failures on laundry, box assembly, espresso.
- **RLux-VLA** (#89) — unified, efficient RL-for-VLA framework (fair comparison across architectures/algorithms).
- **Continual RL fine-tuning for long-lived VLAs** (#86) · **Self-Improving Policy w/ Compositional World Model** (#12) · **BC→Q-functions** (#153) · **TMRL** (#208) · **Visual verification generator–verifier** (#79) · **Robometer reward models** (#140) · **Latent policy steering via one-step flow** (#152).

### 2. Human data & cross-embodiment transfer
- **[[Emergence of Human-to-Robot Transfer|RSS-2026-Human2Robot-Emergence]]** (#72, Physical Intelligence) — transfer emerges with pre-training diversity; ~2× on human-only generalization settings.
- **[[Ψ₀|Review-Psi0]]** (#21, in-depth) — the decoupling counter-thesis; open humanoid foundation model.
- **[[HoMMI|RSS-2026-HoMMI]]** (#205, Stanford/TRI) — UMI + egocentric sensing → robot-free whole-body mobile manipulation.
- **DexImit** (#3) · **TactAlign** (#6) · **EgoVerse** (#92) · **EgoHumanoid** (#204) · **SoftAct** (#202) · **UMI-Underwater** (#9) · **LAP language-action pretraining for zero-shot cross-embodiment** (#203) · **X-DiffVLA** (#81).

### 3. Video-action & world models
- **[[mimic-video|RSS-2026-mimic-video]]** (#77) — the VAM-vs-VLA argument; 10× sample efficiency.
- **[[LDA-1B|RSS-2026-LDA-1B]]** (#210) — unified world model at 1B; +21/48/23% over π0.5 on contact-rich/dexterous/long-horizon.
- **CauVA causal world modeling** (#16) · **Act2Goal** (#15) · **Interactive World Simulator** (#18) · **HAIC dynamics-aware humanoid interaction** (#13) · **Simulation Distillation** (#17) · **long-horizon EWM consistency** (#14) · **memory retrieval for visuomotor policies** (#10).

### 4. Tactile / contact-grounded manipulation
- **[[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]]** (#5) · **[[ViTacFormer|RSS-2026-ViTacFormer]]** (#129) — the two dexterous visuo-tactile flagships.
- **TouchGuide** (#78) · **Contact-Anchored Policies** (#141) · **Force Policy** (#128) · **TACTIC whole-arm** (#60) · **Semantic Contact Fields** (#4) · **HydroShear** (#155) · sensors: **LightTact** (#193), **super-res multi-axis skin** (#199), **ECT proximity+grasp** (#197).

### 5. Dexterous hands & cross-hand generalization
- **[[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]]** (#122) · **[[One Hand to Rule Them All|RSS-2026-One-Hand]]** (#124) — the cross-embodiment hand pair.
- **DexEvolve** (#59) · **reactive catching sim-to-real** (#148) · **ViserDex 3DGS in-hand reorientation** (#150) · **SimToolReal** (#151) · **extrinsic dexterity in clutter** (#149) · **CRAFT hand** (#192).

### 6. Humanoid loco-manipulation & whole-body control
- **[[Ψ₀|Review-Psi0]]** (#21) — see in-depth review.
- **HiWET world-frame EE tracking** (#30) · **HAIC** (#13) · **TeleGate teleop** (#25) · **OmniXtreme high-dynamic tracking** (#31) · **perceptive parkour** (#20) · **HUSKY skateboarding** (#19) · **X-Loco** (#22) · **pixels-to-locomotion** (#27) · **EgoHumanoid** (#204) · **[[HoMMI|RSS-2026-HoMMI]]** (#205).

### 7. Action representation & inference mechanics
- **[[OAT|RSS-2026-OAT]]** (#75) — ordered action tokenization: compression + total decodability + causal order, with anytime prefix decoding.
- **[[Legato|RSS-2026-Legato]]** (#58) — training-time native continuation for chunked flow policies; beats RTC by ~10% on smoothness and completion time.
- **AR-VLA autoregressive action expert** (#85) · **Action-to-Action flow matching** (#209) · **SkillVLA skill reuse for dual-arm** (#82) · **BagelVLA interleaved VLA generation** (#83) · **GuidedVLA attention specialization** (#84) · **StereoVLA** (#88) · **PointACT** (#73) · **steerable VLA hierarchies** (#74) · **DISC instruction/state decoupling** (#147) · **OrderedMoE / semantically structured MoE** (#57) · **ENAP neural automata** (#144) · **key-history-frame long-context IL** (#201).

### 8. Evaluation, benchmarks & data infrastructure
- **[[PolaRiS|RSS-2026-PolaRiS]]** (#62) · **[[LIBERO-X|RSS-2026-LIBERO-X]]** (#97) — the two evaluation flagships.
- **[[LBM co-training study|RSS-2026-LBM-Cotraining-Study]]** (#7, TRI) — the 89-policy data-modality anchor study.
- **MolmoSpaces** (#91) · **RoboLab** (#96) · **OopsieVerse** (#98) · **Beyond Binary Success** (#76) · **Betting for sim-to-real eval** (#90) · **GS-Playground** (#93) · **RoboVista** (#95) · **R2RGen real-to-real 3D data generation** (#121) · **One-shot bimanual demo synthesis** (#1) · **PolaRiS-style offline eval** (#154).

## Full in-scope session tables

*Per-paper pages exist for bolded entries; all others are one-line summaries from verified abstracts.*

### VLA Models (session, 9)

| # | Paper | One-line takeaway |
|---|---|---|
| 81 | X-DiffVLA | Cross-embodied diffusion action heads to avoid per-embodiment fine-tuning |
| 82 | SkillVLA | Skill reuse against combinatorial diversity in dual-arm tasks |
| 83 | BagelVLA | Interleaved vision-language-action generation for long-horizon manipulation |
| 84 | GuidedVLA | Plug-and-play action-attention specialization against visual shortcuts |
| 85 | AR-VLA | Autoregressive action expert with persistent history + refreshable VL prefixes |
| 86 | Continual RL fine-tuning | RFT as the anti-forgetting adaptation mechanism for long-lived VLAs |
| **87** | **[[π*0.6 + RECAP\|PI-RECAP]]** | RL from deployment experience: 2× throughput, ~½ failures |
| 88 | StereoVLA | Stereo geometric cues into the VLA visual stack |
| 89 | RLux-VLA | Unified RL-for-VLA framework (platform + efficiency) |

### Manipulation 1–3 (27)

| # | Paper | One-line takeaway |
|---|---|---|
| 1 | BiDemoSyn | One-shot real-world demo synthesis for bimanual manipulation |
| 2 | Surgical MoE | Supervised MoE for phase-structured surgical grasping/retraction |
| 3 | DexImit | Bimanual dexterous skills from monocular human videos |
| 4 | Semantic Contact Fields | Category-level contact representation for tool manipulation |
| **5** | **[[Contact-Grounded Policy\|RSS-2026-Contact-Grounded-Policy]]** | Generative contact grounding for dexterous visuotactile control |
| 6 | TactAlign | Human-to-robot transfer via tactile-signal alignment |
| **7** | **[[LBM co-training study\|RSS-2026-LBM-Cotraining-Study]]** | 89 policies, 5 modalities: what co-training actually helps |
| 8 | SID | Sliding into distribution for few-demonstration robustness |
| 9 | UMI-Underwater | Underwater manipulation without underwater teleop |
| 54 | CoRAL | LLM-based adaptive control for contact-rich manipulation |
| 55 | GHOST | Hierarchical 3D sub-goal policies for OOD generalization |
| 56 | Robo3R | Manipulation-ready feed-forward metric 3D reconstruction |
| 57 | Structured MoE | Semantically structured experts for compositional manipulation |
| **58** | **[[Legato\|RSS-2026-Legato]]** | Training-time native continuation for chunked flow policies |
| 59 | DexEvolve | Evolutionary dexterous grasp synthesis across morphologies |
| 60 | TACTIC | Tactile+vision contact-centric whole-arm manipulation |
| 61 | Stein DR control | Distributionally robust contact-rich control, few-sample regime |
| **62** | **[[PolaRiS\|RSS-2026-PolaRiS]]** | Real-to-sim evaluation that actually ranks generalist policies |
| 121 | R2RGen | Real-to-real 3D data generation for spatial generalization |
| **122** | **[[DexGrasp-Zero\|RSS-2026-DexGrasp-Zero]]** | 85% zero-shot grasping on unseen dexterous hands |
| 123 | Minimalist Compliance | Compliance control without F/T sensors or RL complexity |
| **124** | **[[One Hand to Rule Them All\|RSS-2026-One-Hand]]** | Canonical parameterized representation unifying hand morphologies |
| 125 | AxisGuide | Grounding the action coordinate system in RGB for robustness |
| 126 | Task-Level ILC | Iterative learning control for dynamic deformable manipulation |
| 127 | CLAMP | Contrastive 3D multi-view action-conditioned pretraining |
| 128 | Force Policy | Hybrid force–position policy in the interaction frame |
| **129** | **[[ViTacFormer\|RSS-2026-ViTacFormer]]** | Visuo-tactile cross-modal latents + tactile prediction; ~50% ↑ |

### Imitation Learning 1–3 (28)

| # | Paper | One-line takeaway |
|---|---|---|
| **72** | **[[H2R Emergence\|RSS-2026-Human2Robot-Emergence]]** | Human-to-robot transfer emerges with pre-training diversity |
| 73 | PointACT | Multi-scale point-action interaction for 3D grounding |
| 74 | Steerable VLA policies | Hierarchical steering of VLAs for embodied reasoning |
| **75** | **[[OAT\|RSS-2026-OAT]]** | Ordered action tokenization with anytime prefix decoding |
| 76 | Beyond Binary Success | Statistically rigorous, sample-efficient policy comparison |
| **77** | **[[mimic-video\|RSS-2026-mimic-video]]** | Video-action models: video backbone + IDM decoder, 10× sample-efficient |
| 78 | TouchGuide | Inference-time touch guidance for pretrained policies |
| 79 | Visual verification | Generator–verifier loop for autonomous policy improvement |
| 80 | Set-Supervised DP | Learning action-chunking diffusion from corrections |
| 139 | Tune to Learn | Controller gains as a first-class policy-learning variable |
| 140 | Robometer | Reward models from trajectory comparisons at scale |
| 141 | Contact-Anchored Policies | Contact conditioning instead of language conditioning |
| 142 | Act/Ask/Learn | Uncertainty-aware policy steering with VLM verifiers |
| 143 | ReSteer | Quantifying and refining multitask policy steerability |
| 144 | ENAP | Emergent neural automata: symbolic structure from trajectories |
| 145 | Universal Pose Pretraining | Pose-supervised pretraining against VLA feature collapse |
| 146 | EigenSafe | Spectral learned safety assessment for stochastic systems |
| 147 | DISC | Policy generation decoupling instruction from state control |
| 201 | Key History Frames | Long-context IL by attending to key past frames |
| 202 | SoftAct | Force-aware retargeting from VR human demos to soft hands |
| 203 | LAP | Language-action pretraining for zero-shot cross-embodiment |
| 204 | EgoHumanoid | Robot-free egocentric demos for in-the-wild loco-manipulation |
| **205** | **[[HoMMI\|RSS-2026-HoMMI]]** | UMI+egocentric sensing → whole-body mobile manipulation |
| 206 | Mimic Intent | Intent-level imitation over raw-trajectory cloning |
| 207 | TAIL-Safe | Task-agnostic safety monitoring for IL policies |
| 208 | TMRL | Timestep-modulated diffusion pretraining for RL exploration |
| 209 | A2A Flow Matching | Action-to-action flow: skip Gaussian re-noising for low latency |
| **210** | **[[LDA-1B\|RSS-2026-LDA-1B]]** | 1B unified world model over 30k h; +48% dexterous vs π0.5 |

### Humanoids (13) · World Models & Memory (9) · RL (9) · Datasets & Benchmarks (9)

| # | Paper | One-line takeaway |
|---|---|---|
| 13 | HAIC | Dynamics-aware world model for agile humanoid–object interaction |
| 19–20, 22–29, 31 | HUSKY · Parkour · X-Loco · MOBIUS · TeleGate · multi-task RL · pixel locomotion · foothold tracking · PRIME · OmniXtreme | Locomotion/whole-body control stack (see [[Humanoid VLA review|Review-Humanoid-VLA]]) |
| **21** | **[[Ψ₀\|Review-Psi0]]** | Open humanoid loco-manipulation foundation model (in-depth) |
| 30 | HiWET | World-frame end-effector tracking beats body-frame formulations |
| 10–12, 14–18 | Memory retrieval · RAG-Diff · compositional WM self-improvement · EWM consistency · Act2Goal · CauVA · sim distillation · Interactive World Simulator | The world-model-for-policy session (thread 3 above) |
| 148–155 | Reactive catching · extrinsic dexterity · ViserDex · SimToolReal · latent steering · BC→Q · liveness OPE · HydroShear | Dexterous sim-to-real + on-robot RL cluster |
| 90–98 | Betting eval · MolmoSpaces · EgoVerse · GS-Playground · bathing capture · RoboVista · RoboLab · **[[LIBERO-X\|RSS-2026-LIBERO-X]]** · OopsieVerse | The evaluation-infrastructure session (thread 6 above) |

## How RSS 2026 relates to the other 2026 venues

- **vs ICRA 2026:** ICRA carried the sensor/deployment breadth (728 in-scope papers); RSS concentrates the *method* frontier — nearly every RSS manipulation paper would headline an ICRA session.
- **vs ICLR/ICML 2026:** the ML venues debated architectures and representations; RSS closes the loop with hardware evidence — RECAP, Ψ₀, ViTacFormer, and the LBM study are all real-robot-first results.
- **Continuity:** RTC ([[NeurIPS 2025|NeurIPS-2025-Real-Time-Chunking]]) spawns Legato and Ψ₀'s training-time variant; [[LBM co-training|Review-LBM-Cotraining]] (ICLR) gets its large-scale sequel (#7); [[EgoDex|ICLR-2026-EgoDex]] becomes the pre-training corpus of choice (Ψ₀); the [[Qwen-RobotManip|Review-Qwen-RobotManip]] evaluation manifesto finds its infrastructure answers (PolaRiS, LIBERO-X, RoboLab); and the discrete-action-token negative result is now triply replicated.

## Related pages

- Per-paper pages: [[PI-RECAP]] · [[Review-Psi0]] · [[RSS-2026-LDA-1B]] · [[RSS-2026-Human2Robot-Emergence]] · [[RSS-2026-mimic-video]] · [[RSS-2026-LBM-Cotraining-Study]] · [[RSS-2026-ViTacFormer]] · [[RSS-2026-DexGrasp-Zero]] · [[RSS-2026-One-Hand]] · [[RSS-2026-Contact-Grounded-Policy]] · [[RSS-2026-PolaRiS]] · [[RSS-2026-LIBERO-X]] · [[RSS-2026-OAT]] · [[RSS-2026-Legato]] · [[RSS-2026-HoMMI]]
- Venue hub: [[RSS]] · Other venues: [[ICRA-2026-VLA-Manipulation-Survey]] · [[ICLR-2026-VLA-Manipulation-Survey]] · [[CVPR-2026-VLA-Manipulation-Survey]] · [[ICML-2026]] · [[CoRL-2025-VLA-Manipulation-Survey]]
- Topic reviews: [[Review-Dexterous-Manipulation]] · [[Review-Tactile-VLA]] · [[Review-Humanoid-VLA]] · [[Review-Cross-Embodiment]] · [[Review-World-Models]] · [[RL]]

← Back to [[Home]]
