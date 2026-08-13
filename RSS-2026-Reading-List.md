# RSS 2026 — VLA & Manipulation: Themed Reading List

> The 8-theme annotated reading list for the [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]]. Each theme opens with a 🧠 insight, then lists the in-scope papers with every entry linked to its per-paper page. *(Split out of the survey so both pages render quickly.)*

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Full paper index|RSS-2026-Papers]] · [[Home]]

---

### 1. RL & self-improvement for VLAs

*🧠 Insight — the improvement loop is now fully stocked at every layer: a policy-side interface (advantage tokens), reward sources (learned reward models, VLM verifiers, binary outcomes), and training infrastructure (unified RL frameworks). The differentiator has shifted from "can we RL a flow policy at all" (solved three ways) to "**where does the reward signal come from**" — RECAP bets on cheap binary advantage labels + human corrections, Robometer on trajectory comparisons, the verifier line on visual judgment. What no paper provides yet: a shared metric of improvement efficiency (Δsuccess per robot-hour), so the approaches cannot be compared head-to-head.*
- **[[π*0.6 + RECAP|PI-RECAP]]** (#87) — the flagship; advantage-conditioned RL over heterogeneous deployment experience; 2× throughput / ~½ failures on laundry, box assembly, espresso.
- **[[RLux-VLA|RSS-2026-RLux-VLA]]** (#89) — unified, efficient RL-for-VLA framework (fair comparison across architectures/algorithms).
- **[[Continual RL fine-tuning for long-lived VLAs|RSS-2026-Towards-Long-Lived-Robots]]** (#86)
- **[[Self-Improving Policy w/ Compositional World Model|RSS-2026-Self-Improving-Robot-Policy-with-Compositional]]** (#12)
- **[[BC→Q-functions|RSS-2026-When-Life-Gives-You-BC]]** (#153)
- **[[TMRL|RSS-2026-TMRL]]** (#208)
- **[[Visual verification generator–verifier|RSS-2026-Visual-Verification-Enables-Inference-time-Steering]]** (#79)
- **[[Robometer reward models|RSS-2026-Robometer]]** (#140)
- **[[Latent policy steering via one-step flow|RSS-2026-Latent-Policy-Steering-through-One-Step]]** (#152).

### 2. Human data & cross-embodiment transfer

*🧠 Insight — three mutually incompatible mechanisms now coexist (let transfer **emerge** via co-training diversity · **decouple** representation-from-video / control-from-robot-data · **synthesize** robot data from video), and the right choice tracks two variables: embodiment distance (gripper fleets → emergence; 36-DoF humanoids → decoupling) and robot-data budget (small → decoupling; none → synthesis). All camps converge on the same substrate — hand-pose-annotated egocentric video — making that the no-regret investment regardless of camp. Full analysis: [[Review-Human-Video-Transfer]].*
- **[[Emergence of Human-to-Robot Transfer|RSS-2026-Human2Robot-Emergence]]** (#72, Physical Intelligence) — transfer emerges with pre-training diversity; ~2× on human-only generalization settings.
- **[[Ψ₀|Review-Psi0]]** (#21, in-depth) — the decoupling counter-thesis; open humanoid foundation model.
- **[[HoMMI|RSS-2026-HoMMI]]** (#205, Stanford/TRI) — UMI + egocentric sensing → robot-free whole-body mobile manipulation.
- **[[DexImit|RSS-2026-DexImit]]** (#3)
- **[[TactAlign|RSS-2026-TactAlign]]** (#6)
- **[[EgoVerse|RSS-2026-EgoVerse]]** (#92)
- **[[EgoHumanoid|RSS-2026-Unlocking-In-the-Wild-Loco-Manipulation-with-Robot-Free]]** (#204)
- **[[SoftAct|RSS-2026-Functional-Force-Aware-Retargeting-from-Virtual]]** (#202)
- **[[UMI-Underwater|RSS-2026-UMI-Underwater]]** (#9)
- **[[LAP language-action pretraining for zero-shot …|RSS-2026-LAP]]** (#203)
- **[[X-DiffVLA|RSS-2026-X-DiffVLA]]** (#81).

### 3. Video-action & world models

*🧠 Insight — the unifying technical move is choosing the **right prediction space**: LDA-1B's structured DINO latents and mimic-video's video-model latents both avoid pixel-appearance modeling so dynamics becomes learnable from non-expert and even actionless data. The challengers win biggest exactly where BC data is scarcest (dexterous +48%), suggesting dynamics pre-training is a data-scarcity remedy more than a universal upgrade. The open flank: none of these models yet matches VLM-backbone instruction-following depth. Full analysis: [[Review-World-Models]].*
- **[[mimic-video|RSS-2026-mimic-video]]** (#77) — the VAM-vs-VLA argument; 10× sample efficiency.
- **[[LDA-1B|RSS-2026-LDA-1B]]** (#210) — unified world model at 1B; +21/48/23% over π0.5 on contact-rich/dexterous/long-horizon.
- **[[CauVA causal world modeling|RSS-2026-Causal-World-Modeling-for-Robot]]** (#16)
- **[[Act2Goal|RSS-2026-Act2Goal]]** (#15)
- **[[Interactive World Simulator|RSS-2026-Interactive-World-Simulator-for-Robot]]** (#18)
- **[[HAIC dynamics-aware humanoid interaction|RSS-2026-HAIC]]** (#13)
- **[[Simulation Distillation|RSS-2026-Simulation-Distillation]]** (#17)
- **[[long-horizon EWM consistency|RSS-2026-Collaborating-Visual-and-Parameter-Spaces]]** (#14)
- **[[memory retrieval for visuomotor policies|RSS-2026-Memory-Retrieval-in-Visuomotor-Policies]]** (#10).

### 4. Tactile / contact-grounded manipulation

*🧠 Insight — touch graduated from input modality to **predicted state**: the winning designs make the policy forecast future contact (ViTacFormer) or command contacts directly through a learned contact-to-controller map (CGP), effectively building a world model in contact space where pixel-space models are weakest. Hardware and simulation co-evolve in lockstep (deformation-independent sensing, shear-accurate sim-to-real) — a sign the bottleneck is shifting from sensor availability to representation design. Full analysis: [[Review-Tactile-VLA]].*
- **[[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]]** (#5)
- **[[ViTacFormer|RSS-2026-ViTacFormer]]** (#129) — the two dexterous visuo-tactile flagships.
- **[[TouchGuide|RSS-2026-TouchGuide]]** (#78)
- **[[Contact-Anchored Policies|RSS-2026-Contact-Anchored-Policies]]** (#141)
- **[[Force Policy|RSS-2026-Force-Policy]]** (#128)
- **[[TACTIC whole-arm|RSS-2026-TACTIC]]** (#60)
- **[[Semantic Contact Fields|RSS-2026-Semantic-Contact-Fields-for-Category-Level]]** (#4)
- **[[HydroShear|RSS-2026-HydroShear]]** (#155)
- sensors: **[[LightTact|RSS-2026-LightTact]]** (#193), **[[super-res multi-axis skin|RSS-2026-A-Super-Resolution-and-Multi-Axis-Tactile]]** (#199), **[[ECT proximity+grasp|RSS-2026-A-Dual-Mode-Electrical-Capacitance-Tomography]]** (#197).

### 5. Dexterous hands & cross-hand generalization

*🧠 Insight — the arm world's canonicalization playbook arrived at 20+ DoF: align the morphology first (anatomical graphs or canonical URDFs), and a single policy then transfers zero-shot at 80%+ to unseen hands — retargeting modules disappear entirely. Division of labor is stabilizing: sim-to-real RL keeps pushing the skill frontier (catching, in-hand reorientation, tool use) while IL + canonical representations carry task breadth; the two lines have not yet been combined in one system. Full analysis: [[Review-Cross-Embodiment]] · [[Review-Dexterous-Manipulation]].*
- **[[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]]** (#122)
- **[[One Hand to Rule Them All|RSS-2026-One-Hand]]** (#124) — the cross-embodiment hand pair.
- **[[DexEvolve|RSS-2026-DexEvolve]]** (#59)
- **[[reactive catching sim-to-real|RSS-2026-Zero-Shot-Sim-to-Real-Robot-Learning-A]]** (#148)
- **[[ViserDex 3DGS in-hand reorientation|RSS-2026-ViserDex]]** (#150)
- **[[SimToolReal|RSS-2026-SimToolReal]]** (#151)
- **[[extrinsic dexterity in clutter|RSS-2026-Emerging-Extrinsic-Dexterity-in-Cluttered]]** (#149)
- **[[CRAFT hand|RSS-2026-CRAFT]]** (#192).

### 6. Humanoid loco-manipulation & whole-body control

*🧠 Insight — decomposition currently beats end-to-end: delegating balance to an RL System-0 and formulating manipulation targets in the **world frame** (HiWET) rather than the body frame is what makes long-horizon loco-manipulation trainable at all, and Ψ₀ shows the data argument is efficiency (right data, staged) rather than volume. The cost is capped agility — no VLA-driven stack yet exploits whole-body contact or dynamic bracing. Full analysis: [[Review-Humanoid-VLA]].*
- **[[Ψ₀|Review-Psi0]]** (#21) — see in-depth review.
- **[[HiWET world-frame EE tracking|RSS-2026-HiWET]]** (#30)
- **[[HAIC|RSS-2026-HAIC]]** (#13)
- **[[TeleGate teleop|RSS-2026-TeleGate]]** (#25)
- **[[OmniXtreme high-dynamic tracking|RSS-2026-OmniXtreme]]** (#31)
- **[[perceptive parkour|RSS-2026-Perceptive-Humanoid-Parkour]]** (#20)
- **[[HUSKY skateboarding|RSS-2026-HUSKY]]** (#19)
- **[[X-Loco|RSS-2026-X-Loco]]** (#22)
- **[[pixels-to-locomotion|RSS-2026-Now-You-See-That]]** (#27)
- **[[EgoHumanoid|RSS-2026-Unlocking-In-the-Wild-Loco-Manipulation-with-Robot-Free]]** (#204)
- **[[HoMMI|RSS-2026-HoMMI]]** (#205).

### 7. Action representation & inference mechanics

*🧠 Insight — two orthogonal levers emerged for the latency problem: make the **token space ordered** so decoding is anytime (OAT), or make **chunk continuation native** to training so smoothness needs no inference patch (Legato). Chunk-boundary handling is now a subfield with its own metrics (NSPARC smoothness), and the consistent lesson across papers is that inference-time fixes lose to trained-in properties. Full analysis: [[Review-Realtime-Execution]].*
- **[[OAT|RSS-2026-OAT]]** (#75) — ordered action tokenization: compression + total decodability + causal order, with anytime prefix decoding.
- **[[Legato|RSS-2026-Legato]]** (#58) — training-time native continuation for chunked flow policies; beats RTC by ~10% on smoothness and completion time.
- **[[AR-VLA autoregressive action expert|RSS-2026-AR-VLA]]** (#85)
- **[[Action-to-Action flow matching|RSS-2026-Action-to-Action-Flow-Matching]]** (#209)
- **[[SkillVLA skill reuse for dual-arm|RSS-2026-SkillVLA]]** (#82)
- **[[BagelVLA interleaved VLA generation|RSS-2026-BagelVLA]]** (#83)
- **[[GuidedVLA attention specialization|RSS-2026-GuidedVLA]]** (#84)
- **[[StereoVLA|RSS-2026-StereoVLA]]** (#88)
- **[[PointACT|RSS-2026-PointACT]]** (#73)
- **[[steerable VLA hierarchies|RSS-2026-Steerable-Vision-Language-Action-Policies-for-Embodied]]** (#74)
- **[[DISC instruction/state decoupling|RSS-2026-DISC]]** (#147)
- **[[OrderedMoE / semantically structured MoE|RSS-2026-Semantically-Structured-Mixture-of-Experts-for-Compositional]]** (#57)
- **[[ENAP neural automata|RSS-2026-Emergent-Neural-Automaton-Policies-Learning]]** (#144)
- **[[key-history-frame long-context IL|RSS-2026-Long-Context-Robot-Imitation-Learning-by]]** (#201).

### 8. Evaluation, benchmarks & data infrastructure

*🧠 Insight — evaluation became a systems discipline with three pillars: **reconstruct reality** (PolaRiS's validated real-to-sim), **decompose capability** (LIBERO-X's graded pyramid, RoboTwin-IF's language probes), and **get the statistics right** (beyond binary success). The meta-shift: benchmark papers now must validate their own correlation with reality — an obligation that didn't exist in 2025. The LBM study anchors the data side: recipe questions are settled empirically, at 89-policy scale. Full analysis: [[Review-VLA-Evaluation]].*
- **[[PolaRiS|RSS-2026-PolaRiS]]** (#62)
- **[[LIBERO-X|RSS-2026-LIBERO-X]]** (#97) — the two evaluation flagships.
- **[[LBM co-training study|RSS-2026-LBM-Cotraining-Study]]** (#7, TRI) — the 89-policy data-modality anchor study.
- **[[MolmoSpaces|RSS-2026-MolmoSpaces]]** (#91)
- **[[RoboLab|RSS-2026-RoboLab]]** (#96)
- **[[OopsieVerse|RSS-2026-OopsieVerse]]** (#98)
- **[[Beyond Binary Success|RSS-2026-Beyond-Binary-Success]]** (#76)
- **[[Betting for sim-to-real eval|RSS-2026-Betting-for-Sim-to-Real-Performance-Evaluation]]** (#90)
- **[[GS-Playground|RSS-2026-GS-Playground]]** (#93)
- **[[RoboVista|RSS-2026-RoboVista]]** (#95)
- **[[R2RGen real-to-real 3D data generation|RSS-2026-R2RGen]]** (#121)
- **[[One-shot bimanual demo synthesis|RSS-2026-One-Shot-Real-World-Demonstration-Synthesis-for]]** (#1)
- **[[PolaRiS-style offline eval|RSS-2026-Offline-Policy-Evaluation-for-Manipulation]]** (#154).

---

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[RSS-2026-Papers]] · [[Home]]
