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

*🧠 Insight — the improvement loop is now fully stocked at every layer: a policy-side interface (advantage tokens), reward sources (learned reward models, VLM verifiers, binary outcomes), and training infrastructure (unified RL frameworks). The differentiator has shifted from "can we RL a flow policy at all" (solved three ways) to "**where does the reward signal come from**" — RECAP bets on cheap binary advantage labels + human corrections, Robometer on trajectory comparisons, the verifier line on visual judgment. What no paper provides yet: a shared metric of improvement efficiency (Δsuccess per robot-hour), so the approaches cannot be compared head-to-head.*
- **[[π*0.6 + RECAP|PI-RECAP]]** (#87) — the flagship; advantage-conditioned RL over heterogeneous deployment experience; 2× throughput / ~½ failures on laundry, box assembly, espresso.
- **[[RLux-VLA|RSS-2026-RLux-VLA]]** (#89) — unified, efficient RL-for-VLA framework (fair comparison across architectures/algorithms).
- **[[Continual RL fine-tuning for long-lived VLAs|RSS-2026-Towards-Long-Lived-Robots]]** (#86) · **[[Self-Improving Policy w/ Compositional World Model|RSS-2026-Self-Improving-Robot-Policy-with-Compositional]]** (#12) · **[[BC→Q-functions|RSS-2026-When-Life-Gives-You-BC]]** (#153) · **[[TMRL|RSS-2026-TMRL]]** (#208) · **[[Visual verification generator–verifier|RSS-2026-Visual-Verification-Enables-Inference-time-Steering]]** (#79) · **[[Robometer reward models|RSS-2026-Robometer]]** (#140) · **[[Latent policy steering via one-step flow|RSS-2026-Latent-Policy-Steering-through-One-Step]]** (#152).

### 2. Human data & cross-embodiment transfer

*🧠 Insight — three mutually incompatible mechanisms now coexist (let transfer **emerge** via co-training diversity · **decouple** representation-from-video / control-from-robot-data · **synthesize** robot data from video), and the right choice tracks two variables: embodiment distance (gripper fleets → emergence; 36-DoF humanoids → decoupling) and robot-data budget (small → decoupling; none → synthesis). All camps converge on the same substrate — hand-pose-annotated egocentric video — making that the no-regret investment regardless of camp. Full analysis: [[Review-Human-Video-Transfer]].*
- **[[Emergence of Human-to-Robot Transfer|RSS-2026-Human2Robot-Emergence]]** (#72, Physical Intelligence) — transfer emerges with pre-training diversity; ~2× on human-only generalization settings.
- **[[Ψ₀|Review-Psi0]]** (#21, in-depth) — the decoupling counter-thesis; open humanoid foundation model.
- **[[HoMMI|RSS-2026-HoMMI]]** (#205, Stanford/TRI) — UMI + egocentric sensing → robot-free whole-body mobile manipulation.
- **[[DexImit|RSS-2026-DexImit]]** (#3) · **[[TactAlign|RSS-2026-TactAlign]]** (#6) · **[[EgoVerse|RSS-2026-EgoVerse]]** (#92) · **[[EgoHumanoid|RSS-2026-Unlocking-In-the-Wild-Loco-Manipulation-with-Robot-Free]]** (#204) · **[[SoftAct|RSS-2026-Functional-Force-Aware-Retargeting-from-Virtual]]** (#202) · **[[UMI-Underwater|RSS-2026-UMI-Underwater]]** (#9) · **[[LAP language-action pretraining for zero-shot …|RSS-2026-LAP]]** (#203) · **[[X-DiffVLA|RSS-2026-X-DiffVLA]]** (#81).

### 3. Video-action & world models

*🧠 Insight — the unifying technical move is choosing the **right prediction space**: LDA-1B's structured DINO latents and mimic-video's video-model latents both avoid pixel-appearance modeling so dynamics becomes learnable from non-expert and even actionless data. The challengers win biggest exactly where BC data is scarcest (dexterous +48%), suggesting dynamics pre-training is a data-scarcity remedy more than a universal upgrade. The open flank: none of these models yet matches VLM-backbone instruction-following depth. Full analysis: [[Review-World-Models]].*
- **[[mimic-video|RSS-2026-mimic-video]]** (#77) — the VAM-vs-VLA argument; 10× sample efficiency.
- **[[LDA-1B|RSS-2026-LDA-1B]]** (#210) — unified world model at 1B; +21/48/23% over π0.5 on contact-rich/dexterous/long-horizon.
- **[[CauVA causal world modeling|RSS-2026-Causal-World-Modeling-for-Robot]]** (#16) · **[[Act2Goal|RSS-2026-Act2Goal]]** (#15) · **[[Interactive World Simulator|RSS-2026-Interactive-World-Simulator-for-Robot]]** (#18) · **[[HAIC dynamics-aware humanoid interaction|RSS-2026-HAIC]]** (#13) · **[[Simulation Distillation|RSS-2026-Simulation-Distillation]]** (#17) · **[[long-horizon EWM consistency|RSS-2026-Collaborating-Visual-and-Parameter-Spaces]]** (#14) · **[[memory retrieval for visuomotor policies|RSS-2026-Memory-Retrieval-in-Visuomotor-Policies]]** (#10).

### 4. Tactile / contact-grounded manipulation

*🧠 Insight — touch graduated from input modality to **predicted state**: the winning designs make the policy forecast future contact (ViTacFormer) or command contacts directly through a learned contact-to-controller map (CGP), effectively building a world model in contact space where pixel-space models are weakest. Hardware and simulation co-evolve in lockstep (deformation-independent sensing, shear-accurate sim-to-real) — a sign the bottleneck is shifting from sensor availability to representation design. Full analysis: [[Review-Tactile-VLA]].*
- **[[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]]** (#5) · **[[ViTacFormer|RSS-2026-ViTacFormer]]** (#129) — the two dexterous visuo-tactile flagships.
- **[[TouchGuide|RSS-2026-TouchGuide]]** (#78) · **[[Contact-Anchored Policies|RSS-2026-Contact-Anchored-Policies]]** (#141) · **[[Force Policy|RSS-2026-Force-Policy]]** (#128) · **[[TACTIC whole-arm|RSS-2026-TACTIC]]** (#60) · **[[Semantic Contact Fields|RSS-2026-Semantic-Contact-Fields-for-Category-Level]]** (#4) · **[[HydroShear|RSS-2026-HydroShear]]** (#155) · sensors: **[[LightTact|RSS-2026-LightTact]]** (#193), **[[super-res multi-axis skin|RSS-2026-A-Super-Resolution-and-Multi-Axis-Tactile]]** (#199), **[[ECT proximity+grasp|RSS-2026-A-Dual-Mode-Electrical-Capacitance-Tomography]]** (#197).

### 5. Dexterous hands & cross-hand generalization

*🧠 Insight — the arm world's canonicalization playbook arrived at 20+ DoF: align the morphology first (anatomical graphs or canonical URDFs), and a single policy then transfers zero-shot at 80%+ to unseen hands — retargeting modules disappear entirely. Division of labor is stabilizing: sim-to-real RL keeps pushing the skill frontier (catching, in-hand reorientation, tool use) while IL + canonical representations carry task breadth; the two lines have not yet been combined in one system. Full analysis: [[Review-Cross-Embodiment]] · [[Review-Dexterous-Manipulation]].*
- **[[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]]** (#122) · **[[One Hand to Rule Them All|RSS-2026-One-Hand]]** (#124) — the cross-embodiment hand pair.
- **[[DexEvolve|RSS-2026-DexEvolve]]** (#59) · **[[reactive catching sim-to-real|RSS-2026-Zero-Shot-Sim-to-Real-Robot-Learning-A]]** (#148) · **[[ViserDex 3DGS in-hand reorientation|RSS-2026-ViserDex]]** (#150) · **[[SimToolReal|RSS-2026-SimToolReal]]** (#151) · **[[extrinsic dexterity in clutter|RSS-2026-Emerging-Extrinsic-Dexterity-in-Cluttered]]** (#149) · **[[CRAFT hand|RSS-2026-CRAFT]]** (#192).

### 6. Humanoid loco-manipulation & whole-body control

*🧠 Insight — decomposition currently beats end-to-end: delegating balance to an RL System-0 and formulating manipulation targets in the **world frame** (HiWET) rather than the body frame is what makes long-horizon loco-manipulation trainable at all, and Ψ₀ shows the data argument is efficiency (right data, staged) rather than volume. The cost is capped agility — no VLA-driven stack yet exploits whole-body contact or dynamic bracing. Full analysis: [[Review-Humanoid-VLA]].*
- **[[Ψ₀|Review-Psi0]]** (#21) — see in-depth review.
- **[[HiWET world-frame EE tracking|RSS-2026-HiWET]]** (#30) · **[[HAIC|RSS-2026-HAIC]]** (#13) · **[[TeleGate teleop|RSS-2026-TeleGate]]** (#25) · **[[OmniXtreme high-dynamic tracking|RSS-2026-OmniXtreme]]** (#31) · **[[perceptive parkour|RSS-2026-Perceptive-Humanoid-Parkour]]** (#20) · **[[HUSKY skateboarding|RSS-2026-HUSKY]]** (#19) · **[[X-Loco|RSS-2026-X-Loco]]** (#22) · **[[pixels-to-locomotion|RSS-2026-Now-You-See-That]]** (#27) · **[[EgoHumanoid|RSS-2026-Unlocking-In-the-Wild-Loco-Manipulation-with-Robot-Free]]** (#204) · **[[HoMMI|RSS-2026-HoMMI]]** (#205).

### 7. Action representation & inference mechanics

*🧠 Insight — two orthogonal levers emerged for the latency problem: make the **token space ordered** so decoding is anytime (OAT), or make **chunk continuation native** to training so smoothness needs no inference patch (Legato). Chunk-boundary handling is now a subfield with its own metrics (NSPARC smoothness), and the consistent lesson across papers is that inference-time fixes lose to trained-in properties. Full analysis: [[Review-Realtime-Execution]].*
- **[[OAT|RSS-2026-OAT]]** (#75) — ordered action tokenization: compression + total decodability + causal order, with anytime prefix decoding.
- **[[Legato|RSS-2026-Legato]]** (#58) — training-time native continuation for chunked flow policies; beats RTC by ~10% on smoothness and completion time.
- **[[AR-VLA autoregressive action expert|RSS-2026-AR-VLA]]** (#85) · **[[Action-to-Action flow matching|RSS-2026-Action-to-Action-Flow-Matching]]** (#209) · **[[SkillVLA skill reuse for dual-arm|RSS-2026-SkillVLA]]** (#82) · **[[BagelVLA interleaved VLA generation|RSS-2026-BagelVLA]]** (#83) · **[[GuidedVLA attention specialization|RSS-2026-GuidedVLA]]** (#84) · **[[StereoVLA|RSS-2026-StereoVLA]]** (#88) · **[[PointACT|RSS-2026-PointACT]]** (#73) · **[[steerable VLA hierarchies|RSS-2026-Steerable-Vision-Language-Action-Policies-for-Embodied]]** (#74) · **[[DISC instruction/state decoupling|RSS-2026-DISC]]** (#147) · **[[OrderedMoE / semantically structured MoE|RSS-2026-Semantically-Structured-Mixture-of-Experts-for-Compositional]]** (#57) · **[[ENAP neural automata|RSS-2026-Emergent-Neural-Automaton-Policies-Learning]]** (#144) · **[[key-history-frame long-context IL|RSS-2026-Long-Context-Robot-Imitation-Learning-by]]** (#201).

### 8. Evaluation, benchmarks & data infrastructure

*🧠 Insight — evaluation became a systems discipline with three pillars: **reconstruct reality** (PolaRiS's validated real-to-sim), **decompose capability** (LIBERO-X's graded pyramid, RoboTwin-IF's language probes), and **get the statistics right** (beyond binary success). The meta-shift: benchmark papers now must validate their own correlation with reality — an obligation that didn't exist in 2025. The LBM study anchors the data side: recipe questions are settled empirically, at 89-policy scale. Full analysis: [[Review-VLA-Evaluation]].*
- **[[PolaRiS|RSS-2026-PolaRiS]]** (#62) · **[[LIBERO-X|RSS-2026-LIBERO-X]]** (#97) — the two evaluation flagships.
- **[[LBM co-training study|RSS-2026-LBM-Cotraining-Study]]** (#7, TRI) — the 89-policy data-modality anchor study.
- **[[MolmoSpaces|RSS-2026-MolmoSpaces]]** (#91) · **[[RoboLab|RSS-2026-RoboLab]]** (#96) · **[[OopsieVerse|RSS-2026-OopsieVerse]]** (#98) · **[[Beyond Binary Success|RSS-2026-Beyond-Binary-Success]]** (#76) · **[[Betting for sim-to-real eval|RSS-2026-Betting-for-Sim-to-Real-Performance-Evaluation]]** (#90) · **[[GS-Playground|RSS-2026-GS-Playground]]** (#93) · **[[RoboVista|RSS-2026-RoboVista]]** (#95) · **[[R2RGen real-to-real 3D data generation|RSS-2026-R2RGen]]** (#121) · **[[One-shot bimanual demo synthesis|RSS-2026-One-Shot-Real-World-Demonstration-Synthesis-for]]** (#1) · **[[PolaRiS-style offline eval|RSS-2026-Offline-Policy-Evaluation-for-Manipulation]]** (#154).

## Full in-scope session tables

*Every paper links to its own page. **Bolded** entries have figure-illustrated analysis pages; all others are verified-abstract reference pages (verbatim program abstract + context links).*

### VLA Models (session, 9)

| # | Paper | One-line takeaway |
|---|---|---|
| 81 | [[X-DiffVLA|RSS-2026-X-DiffVLA]] | Cross-embodied diffusion action heads to avoid per-embodiment fine-tuning |
| 82 | [[SkillVLA|RSS-2026-SkillVLA]] | Skill reuse against combinatorial diversity in dual-arm tasks |
| 83 | [[BagelVLA|RSS-2026-BagelVLA]] | Interleaved vision-language-action generation for long-horizon manipulation |
| 84 | [[GuidedVLA|RSS-2026-GuidedVLA]] | Plug-and-play action-attention specialization against visual shortcuts |
| 85 | [[AR-VLA|RSS-2026-AR-VLA]] | Autoregressive action expert with persistent history + refreshable VL prefixes |
| 86 | [[Continual RL fine-tuning|RSS-2026-Towards-Long-Lived-Robots]] | RFT as the anti-forgetting adaptation mechanism for long-lived VLAs |
| **87** | **[[π*0.6 + RECAP\|PI-RECAP]]** | RL from deployment experience: 2× throughput, ~½ failures |
| 88 | [[StereoVLA|RSS-2026-StereoVLA]] | Stereo geometric cues into the VLA visual stack |
| 89 | [[RLux-VLA|RSS-2026-RLux-VLA]] | Unified RL-for-VLA framework (platform + efficiency) |

### Manipulation 1–3 (27)

| # | Paper | One-line takeaway |
|---|---|---|
| 1 | [[BiDemoSyn|RSS-2026-One-Shot-Real-World-Demonstration-Synthesis-for]] | One-shot real-world demo synthesis for bimanual manipulation |
| 2 | [[Surgical MoE|RSS-2026-Supervised-Mixture-of-Experts-for-Surgical-Grasping]] | Supervised MoE for phase-structured surgical grasping/retraction |
| 3 | [[DexImit|RSS-2026-DexImit]] | Bimanual dexterous skills from monocular human videos |
| 4 | [[Semantic Contact Fields|RSS-2026-Semantic-Contact-Fields-for-Category-Level]] | Category-level contact representation for tool manipulation |
| **5** | **[[Contact-Grounded Policy\|RSS-2026-Contact-Grounded-Policy]]** | Generative contact grounding for dexterous visuotactile control |
| 6 | [[TactAlign|RSS-2026-TactAlign]] | Human-to-robot transfer via tactile-signal alignment |
| **7** | **[[LBM co-training study\|RSS-2026-LBM-Cotraining-Study]]** | 89 policies, 5 modalities: what co-training actually helps |
| 8 | [[SID|RSS-2026-SID]] | Sliding into distribution for few-demonstration robustness |
| 9 | [[UMI-Underwater|RSS-2026-UMI-Underwater]] | Underwater manipulation without underwater teleop |
| 54 | [[CoRAL|RSS-2026-CoRAL]] | LLM-based adaptive control for contact-rich manipulation |
| 55 | [[GHOST|RSS-2026-GHOST]] | Hierarchical 3D sub-goal policies for OOD generalization |
| 56 | [[Robo3R|RSS-2026-Robo3R]] | Manipulation-ready feed-forward metric 3D reconstruction |
| 57 | [[Structured MoE|RSS-2026-Semantically-Structured-Mixture-of-Experts-for-Compositional]] | Semantically structured experts for compositional manipulation |
| **58** | **[[Legato\|RSS-2026-Legato]]** | Training-time native continuation for chunked flow policies |
| 59 | [[DexEvolve|RSS-2026-DexEvolve]] | Evolutionary dexterous grasp synthesis across morphologies |
| 60 | [[TACTIC|RSS-2026-TACTIC]] | Tactile+vision contact-centric whole-arm manipulation |
| 61 | [[Stein DR control|RSS-2026-Distributionally-Robust-Control-via-Stein]] | Distributionally robust contact-rich control, few-sample regime |
| **62** | **[[PolaRiS\|RSS-2026-PolaRiS]]** | Real-to-sim evaluation that actually ranks generalist policies |
| 121 | [[R2RGen|RSS-2026-R2RGen]] | Real-to-real 3D data generation for spatial generalization |
| **122** | **[[DexGrasp-Zero\|RSS-2026-DexGrasp-Zero]]** | 85% zero-shot grasping on unseen dexterous hands |
| 123 | [[Minimalist Compliance|RSS-2026-Minimalist-Compliance-Control]] | Compliance control without F/T sensors or RL complexity |
| **124** | **[[One Hand to Rule Them All\|RSS-2026-One-Hand]]** | Canonical parameterized representation unifying hand morphologies |
| 125 | [[AxisGuide|RSS-2026-AxisGuide]] | Grounding the action coordinate system in RGB for robustness |
| 126 | [[Task-Level ILC|RSS-2026-Learning-Deformable-Object-Manipulation-Using]] | Iterative learning control for dynamic deformable manipulation |
| 127 | [[CLAMP|RSS-2026-CLAMP]] | Contrastive 3D multi-view action-conditioned pretraining |
| 128 | [[Force Policy|RSS-2026-Force-Policy]] | Hybrid force–position policy in the interaction frame |
| **129** | **[[ViTacFormer\|RSS-2026-ViTacFormer]]** | Visuo-tactile cross-modal latents + tactile prediction; ~50% ↑ |

### Imitation Learning 1–3 (28)

| # | Paper | One-line takeaway |
|---|---|---|
| **72** | **[[H2R Emergence\|RSS-2026-Human2Robot-Emergence]]** | Human-to-robot transfer emerges with pre-training diversity |
| 73 | [[PointACT|RSS-2026-PointACT]] | Multi-scale point-action interaction for 3D grounding |
| 74 | [[Steerable VLA policies|RSS-2026-Steerable-Vision-Language-Action-Policies-for-Embodied]] | Hierarchical steering of VLAs for embodied reasoning |
| **75** | **[[OAT\|RSS-2026-OAT]]** | Ordered action tokenization with anytime prefix decoding |
| 76 | [[Beyond Binary Success|RSS-2026-Beyond-Binary-Success]] | Statistically rigorous, sample-efficient policy comparison |
| **77** | **[[mimic-video\|RSS-2026-mimic-video]]** | Video-action models: video backbone + IDM decoder, 10× sample-efficient |
| 78 | [[TouchGuide|RSS-2026-TouchGuide]] | Inference-time touch guidance for pretrained policies |
| 79 | [[Visual verification|RSS-2026-Visual-Verification-Enables-Inference-time-Steering]] | Generator–verifier loop for autonomous policy improvement |
| 80 | [[Set-Supervised DP|RSS-2026-Set-Supervised-Diffusion-Policy]] | Learning action-chunking diffusion from corrections |
| 139 | [[Tune to Learn|RSS-2026-Tune-to-Learn]] | Controller gains as a first-class policy-learning variable |
| 140 | [[Robometer|RSS-2026-Robometer]] | Reward models from trajectory comparisons at scale |
| 141 | [[Contact-Anchored Policies|RSS-2026-Contact-Anchored-Policies]] | Contact conditioning instead of language conditioning |
| 142 | [[Act/Ask/Learn|RSS-2026-When-to-Act-Ask-or-Learn]] | Uncertainty-aware policy steering with VLM verifiers |
| 143 | [[ReSteer|RSS-2026-ReSteer]] | Quantifying and refining multitask policy steerability |
| 144 | [[ENAP|RSS-2026-Emergent-Neural-Automaton-Policies-Learning]] | Emergent neural automata: symbolic structure from trajectories |
| 145 | [[Universal Pose Pretraining|RSS-2026-Universal-Pose-Pretraining-for-Generalizable]] | Pose-supervised pretraining against VLA feature collapse |
| 146 | [[EigenSafe|RSS-2026-EigenSafe]] | Spectral learned safety assessment for stochastic systems |
| 147 | [[DISC|RSS-2026-DISC]] | Policy generation decoupling instruction from state control |
| 201 | [[Key History Frames|RSS-2026-Long-Context-Robot-Imitation-Learning-by]] | Long-context IL by attending to key past frames |
| 202 | [[SoftAct|RSS-2026-Functional-Force-Aware-Retargeting-from-Virtual]] | Force-aware retargeting from VR human demos to soft hands |
| 203 | [[LAP|RSS-2026-LAP]] | Language-action pretraining for zero-shot cross-embodiment |
| 204 | [[EgoHumanoid|RSS-2026-Unlocking-In-the-Wild-Loco-Manipulation-with-Robot-Free]] | Robot-free egocentric demos for in-the-wild loco-manipulation |
| **205** | **[[HoMMI\|RSS-2026-HoMMI]]** | UMI+egocentric sensing → whole-body mobile manipulation |
| 206 | [[Mimic Intent|RSS-2026-Mimic-Intent-Not-Just-Trajectories]] | Intent-level imitation over raw-trajectory cloning |
| 207 | [[TAIL-Safe|RSS-2026-TAIL-Safe]] | Task-agnostic safety monitoring for IL policies |
| 208 | [[TMRL|RSS-2026-TMRL]] | Timestep-modulated diffusion pretraining for RL exploration |
| 209 | [[A2A Flow Matching|RSS-2026-Action-to-Action-Flow-Matching]] | Action-to-action flow: skip Gaussian re-noising for low latency |
| **210** | **[[LDA-1B\|RSS-2026-LDA-1B]]** | 1B unified world model over 30k h; +48% dexterous vs π0.5 |

### Humanoids (13)

| # | Paper | First line of abstract |
|---|---|---|
| 19 | [[HUSKY|RSS-2026-HUSKY]] | While current humanoid whole-body control frameworks predominantly rely on the static environment assumptions, addressing tasks characterized by high … |
| 20 | [[Perceptive Humanoid Parkour|RSS-2026-Perceptive-Humanoid-Parkour]] | While recent advances in humanoid locomotion have achieved stable walking on varied terrains, capturing the agility and adaptivity of highly dynamic h… |
| 21 | **[[Ψ₀|Review-Psi0]]** | We introduce Ψ₀ (Psi-Zero), an open foundation model to address challenging humanoid loco-manipulation tasks. |
| 22 | [[X-Loco|RSS-2026-X-Loco]] | While recent advances have demonstrated strong performance in individual humanoid skills such as upright locomotion, fall recovery and whole-body coor… |
| 23 | [[Learning to Evolve|RSS-2026-Learning-to-Evolve]] | Achieving safe manipulation-oriented navigation for humanoid robots is fundamentally challenged by two factors: locomotion-induced perceptual distorti… |
| 24 | [[MOBIUS|RSS-2026-MOBIUS]] | This paper presents the MOBIUS platform, a bipedal robot capable of walking, crawling, climbing, and rolling. |
| 25 | [[TeleGate|RSS-2026-TeleGate]] | Real-time whole-body teleoperation is a critical method for humanoid robots to perform complex tasks in unstructured environments. |
| 26 | [[Generalizing from References using a Multi-Task Reference …|RSS-2026-Generalizing-from-References-using-a]] | Learning agile humanoid behaviors from human motion offers a powerful route to natural, coordinated control, but existing approaches face a persistent… |
| 27 | [[Now You See That|RSS-2026-Now-You-See-That]] | Achieving robust vision-based humanoid locomotion remains challenging due to two fundamental issues: the sim-toreal gap introduces significant percept… |
| 28 | [[Mind Your Steps|RSS-2026-Mind-Your-Steps]] | Enabling humanoid robots to operate in complex, dynamic environments remains a critical challenge, fundamentally limited by the ability to navigate ro… |
| 29 | [[PRIME|RSS-2026-PRIME]] | Humanoid and legged robots interact with the environment through intermittent contacts, making accurate motion estimation fundamentally dependent on r… |
| 30 | [[HiWET|RSS-2026-HiWET]] | Humanoid loco-manipulation requires executing precise manipulation tasks while maintaining dynamic stability amid base motion and impacts. |
| 31 | [[OmniXtreme|RSS-2026-OmniXtreme]] | High-fidelity motion tracking serves as the ultimate litmus test for generalizable, human-level motor skills. |

### World Models & Memory (9)

| # | Paper | First line of abstract |
|---|---|---|
| 10 | [[Memory Retrieval in Visuomotor Policies for Long-Horizon …|RSS-2026-Memory-Retrieval-in-Visuomotor-Policies]] | General-purpose robots operating in partially observable environments such as homes require memory to support long-term autonomy. |
| 11 | [[RAG-Diff|RSS-2026-RAG-Diff]] | Robots operating in unstructured environments must satisfy dynamic constraints that can change across tasks and even within a single execution. |
| 12 | [[Self-Improving Robot Policy with Compositional World …|RSS-2026-Self-Improving-Robot-Policy-with-Compositional]] | Despite the sustained scaling on model capacity and data acquisition, Vision–Language–Action (VLA) models remain brittle in contact-rich and dynamic m… |
| 13 | [[HAIC|RSS-2026-HAIC]] | Humanoid robots exhibit significant potential for executing complex whole-body interaction tasks in unstructured environments. |
| 14 | [[Collaborating Visual and Parameter Spaces for Consistent …|RSS-2026-Collaborating-Visual-and-Parameter-Spaces]] | Embodied World Models (EWMs) have emerged as a scalable and risk-free paradigm for evaluating Vision-Language-Action (VLA) systems. |
| 15 | [[Act2Goal|RSS-2026-Act2Goal]] | Specifying robotic manipulation tasks in a manner that is both expressive and precise remains a central challenge. |
| 16 | [[Causal World Modeling for Robot Control|RSS-2026-Causal-World-Modeling-for-Robot]] | This work highlights that video world modeling, alongside vision-language pre-training, establishes a distinct foundation for robot learning. |
| 17 | [[Simulation Distillation|RSS-2026-Simulation-Distillation]] | Simulation-to-real transfer remains a central challenge in robotics, as mismatches between simulated and real-world dynamics often lead to failures. |
| 18 | [[Interactive World Simulator for Robot Policy Training and …|RSS-2026-Interactive-World-Simulator-for-Robot]] | Action-conditioned video prediction models (often referred to as world models) have shown strong potential for robotics applications, but existing wor… |

### RL (9)

| # | Paper | First line of abstract |
|---|---|---|
| 148 | [[Zero-Shot Sim-to-Real Robot Learning|RSS-2026-Zero-Shot-Sim-to-Real-Robot-Learning-A]] | Dexterous manipulation is physics-intensive and highly sensitive to modeling errors and perception noise, making sim-to-real transfer prohibitively ch… |
| 149 | [[Emerging Extrinsic Dexterity in Cluttered Scenes via …|RSS-2026-Emerging-Extrinsic-Dexterity-in-Cluttered]] | Extrinsic dexterity leverages environmental contact to overcome the limitations of prehensile manipulation. |
| 150 | [[ViserDex|RSS-2026-ViserDex]] | In-hand object reorientation requires precise estimation of the object pose to handle complex task dynamics. |
| 151 | [[SimToolReal|RSS-2026-SimToolReal]] | The ability to manipulate tools significantly expands the set of tasks a robot can perform. |
| 152 | [[Latent Policy Steering through One-Step Flow Policies|RSS-2026-Latent-Policy-Steering-through-One-Step]] | Offline reinforcement learning (RL) should be ideal for robotics, allowing learning from dataset without risky exploration. |
| 153 | [[When Life Gives You BC, Make Q-functions|RSS-2026-When-Life-Gives-You-BC]] | Behavior Cloning (BC) has emerged as a highly effective paradigm for robot learning. |
| 154 | [[Offline Policy Evaluation for Manipulation Policies via …|RSS-2026-Offline-Policy-Evaluation-for-Manipulation]] | Policy evaluation is a fundamental component of the development and deployment pipeline for robotic policies. |
| 155 | [[HydroShear|RSS-2026-HydroShear]] | In this paper, we address the problem of tactile sim-to-real policy transfer for contact-rich tasks. |
| 156 | [[Toward Reliable Sim-to-Real Predictability for MoE-based …|RSS-2026-Toward-Reliable-Sim-to-Real-Predictability-for]] | Reinforcement learning has shown strong promise for quadrupedal agile locomotion, even with proprioception-only sensing. |

### Datasets and Benchmarks (9)

| # | Paper | First line of abstract |
|---|---|---|
| 90 | [[Betting for Sim-to-Real Performance Evaluation|RSS-2026-Betting-for-Sim-to-Real-Performance-Evaluation]] | This paper studies the problem of robot performance evaluation, focusing on how to obtain accurate and efficient estimates of real-world behavior unde… |
| 91 | [[MolmoSpaces|RSS-2026-MolmoSpaces]] | Deploying robots at scale demands robustness to the long tail of everyday situations. |
| 92 | [[EgoVerse|RSS-2026-EgoVerse]] | Robot learning increasingly depends on large and diverse data, yet robot data collection remains expensive and difficult to scale. |
| 93 | [[GS-Playground|RSS-2026-GS-Playground]] | Embodied AI research is undergoing a shift toward vision-centric perceptual paradigms. |
| 94 | [[High Fidelity Capture, Reconstruction, and Transfer of …|RSS-2026-High-Fidelity-Capture-Reconstruction-and]] | Despite the demand for robots in high-value clinical tasks like bathing, contemporary systems still lack the safety and reliability required for compl… |
| 95 | [[RoboVista|RSS-2026-RoboVista]] | Diverse applications for robotics, such as industry and agriculture, require robots to operate across various embodiments, changing visual conditions,… |
| 96 | [[RoboLab|RSS-2026-RoboLab]] | The pursuit of general-purpose robotics has yielded impressive foundation models, yet simulation-based benchmarking remains a bottleneck due to rapid … |
| 97 | [[LIBERO-X|RSS-2026-LIBERO-X]] | Reliable benchmarking is critical for advancing Vision–Language–Action (VLA) models, as it reveals their generalization, robustness, and alignment of … |
| 98 | [[OopsieVerse|RSS-2026-OopsieVerse]] | While robotic manipulation capabilities have advanced rapidly, physical safety remains a major barrier to deploying household robots: task success is … |

### Hands, tactile & contact picks from other sessions (12)

| # | Paper | First line of abstract |
|---|---|---|
| 192 | [[CRAFT|RSS-2026-CRAFT]] | We introduce CRAFT Hand, a tendon-driven anthropomorphic hand with hybrid hard-soft compliance for contact-rich manipulation. |
| 193 | [[LightTact|RSS-2026-LightTact]] | Contact often occurs without macroscopic surface deformation, such as during interaction with liquids, semi-liquids, or ultra-soft materials. |
| 195 | [[Latent Diffeomorphic Co-Design of End-Effectors for …|RSS-2026-Latent-Diffeomorphic-Co-Design-of-End-Effectors]] | Manipulating deformable and fragile objects remains a fundamental challenge in robotics due to complex contact dynamics and strict requirements on obj… |
| 197 | [[A Dual-Mode Electrical Capacitance Tomography Sensor for …|RSS-2026-A-Dual-Mode-Electrical-Capacitance-Tomography]] | Tactile and proximity sensing is fundamental for achieving autonomous robotic manipulation and safe human-robot interaction. |
| 199 | [[A Super-Resolution and Multi-Axis Tactile Sensor with Soft …|RSS-2026-A-Super-Resolution-and-Multi-Axis-Tactile]] | To achieve human-like skin tactile perception with super-resolution, the method of introducing a soft layer on sensing array has attracted increasing … |
| 200 | [[Active Surface-Driven Reconfigurable Gripper|RSS-2026-Active-Surface-Driven-Reconfigurable-Gripper-Robust]] | Robotic grippers face substantial challenges in grasping and manipulating thin objects. |
| 167 | [[More with LESS – Local Scene Representations for Tactile …|RSS-2026-More-with-LESS-Local-Scene]] | Tactile imaging seeks to reconstruct the internal structure of soft objects through touch sensing, with applications in medical diagnosis and robotic … |
| 177 | [[Relaxation-Aware Multimodal Sensing of Soft Gripper Driven …|RSS-2026-Relaxation-Aware-Multimodal-Sensing-of-Soft]] | Achieving stable, sustained grasping with soft robotic hands remains a fundamental challenge. |
| 178 | [[CoCo-InEKF|RSS-2026-CoCo-InEKF]] | Robust state estimation for highly dynamic motion of legged robots remains challenging, especially in dynamic, contact-rich scenarios. |
| 180 | [[From Reaction to Anticipation|RSS-2026-From-Reaction-to-Anticipation]] | Recent advances in robotic manipulation remain hindered by the inevitability of task failures, particularly in dynamic and unstructured environments. |
| 190 | [[Certifiable Gradient-Based Contact-Rich Manipulation via …|RSS-2026-Certifiable-Gradient-Based-Contact-Rich-Manipulation-via]] | While gradient-based methods can efficiently optimize trajectories and controllers by exploiting physical priors and differentiable simulators, contac… |
| 163 | [[IMPACT|RSS-2026-IMPACT]] | Contact-implicit trajectory optimization (CITO) has attracted growing attention as a unified framework for planning and control in contact-rich roboti… |

## How RSS 2026 relates to the other 2026 venues

- **vs ICRA 2026:** ICRA carried the sensor/deployment breadth (728 in-scope papers); RSS concentrates the *method* frontier — nearly every RSS manipulation paper would headline an ICRA session.
- **vs ICLR/ICML 2026:** the ML venues debated architectures and representations; RSS closes the loop with hardware evidence — RECAP, Ψ₀, ViTacFormer, and the LBM study are all real-robot-first results.
- **Continuity:** RTC ([[NeurIPS 2025|NeurIPS-2025-Real-Time-Chunking]]) spawns Legato and Ψ₀'s training-time variant; [[LBM co-training|Review-LBM-Cotraining]] (ICLR) gets its large-scale sequel (#7); [[EgoDex|ICLR-2026-EgoDex]] becomes the pre-training corpus of choice (Ψ₀); the [[Qwen-RobotManip|Review-Qwen-RobotManip]] evaluation manifesto finds its infrastructure answers (PolaRiS, LIBERO-X, RoboLab); and the discrete-action-token negative result is now triply replicated.

## Related pages

- Per-paper pages: [[PI-RECAP]] · [[Review-Psi0]] · [[RSS-2026-LDA-1B]] · [[RSS-2026-Human2Robot-Emergence]] · [[RSS-2026-mimic-video]] · [[RSS-2026-LBM-Cotraining-Study]] · [[RSS-2026-ViTacFormer]] · [[RSS-2026-DexGrasp-Zero]] · [[RSS-2026-One-Hand]] · [[RSS-2026-Contact-Grounded-Policy]] · [[RSS-2026-PolaRiS]] · [[RSS-2026-LIBERO-X]] · [[RSS-2026-OAT]] · [[RSS-2026-Legato]] · [[RSS-2026-HoMMI]]
- Venue hub: [[RSS]] · Other venues: [[ICRA-2026-VLA-Manipulation-Survey]] · [[ICLR-2026-VLA-Manipulation-Survey]] · [[CVPR-2026-VLA-Manipulation-Survey]] · [[ICML-2026]] · [[CoRL-2025-VLA-Manipulation-Survey]]
- Topic reviews: [[Review-Dexterous-Manipulation]] · [[Review-Tactile-VLA]] · [[Review-Humanoid-VLA]] · [[Review-Cross-Embodiment]] · [[Review-World-Models]] · [[RL]]

← Back to [[Home]]
