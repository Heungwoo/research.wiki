# In-Depth Review — Dexterous 5-Finger Manipulation (2024 → 2026)

> Compiled April 2026 · **Cross-venue refresh June 2026** (adds the ICML 2026 dex/tactile cluster — §4c) · Focus: the **2024–2026 wave** of dexterous manipulation research — multi-finger humanoid hands (Shadow, Allegro, LEAP v1/v2, Psyonic Ability, Inspire, ORCA, RUKA, humanoid OEM). Pre-2024 foundations are compressed to a short appendix; the body of the review is the 70+ papers published since 2024 that define the current state.
>
> Companion reviews: [[VLA Architectures|Review-VLA-Architecture]] · [[RL for VLA|RL]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[VLM↔Action Connection|Review-VLM-Action-Connection]].

---

## 1. TL;DR — what changed in 2024+

**Dexterous manipulation had its biggest single year of growth in 2024–2025.** Six structural shifts (the sixth added in the June 2026 cross-venue refresh):

1. **Scale arrived.** The dex dataset landscape went from DexYCB-scale (~1k grasps) to **billion-scale** — **Dex1B** (RSS 2025, 1B synthesized demos across Shadow / Inspire / Ability), **SynGrasp-1B** underlying **GraspVLA**, **DexMimicGen** (60 human demos → 20K bimanual demos automatically).
2. **Foundation controllers, not just foundation grasp.** **DexterityGen** (RSS 2025, Meta FAIR + Berkeley) introduces the first RL-pretrained *controller* over motion primitives (in-hand rotation, translation) that can be *steered by teleop* — distinct from a task policy. 10–100× stability gains on dex tool use.
3. **Hardware democratized.** **LEAP Hand v2** ($200, <2 h assembly) · **ORCA Hand** ($2K, 17 DoF, tendon-driven) · **RUKA** (3D-printed 15-DoF tendon hand) · **DOGlove** ($600 haptic glove). Dex stopped being a Shadow-Hand-only field.
4. **VLAs entered dex — but RL stayed the core.** DexVLA / UniHM / WholeBodyVLA / RFS / DexGraspVLA all add dex to generalist VLAs. **But in every 2024–26 dex-capable generalist, RL is still the internal mechanism** (teacher for distillation, residual corrector, outcome-conditioned refinement). Unlike tabletop, dex was not absorbed by VLA.
5. **ICRA 2026 stress-tested all of this on real hardware — at volume — and confirmed it.** 75 dexterous + 92 tactile + 50 bimanual papers (Vienna, June 2026) ratify shifts 1–4 and add two ICRA-specific signatures: **cross-embodiment grasp foundation models** (CEDex's 500K-object / 4-gripper / 20M-grasp set, T(R,O)-Grasp, bimanual UltraDexGrasp) and **smart-glasses human-video data pipelines** (AINA on Aria Gen 2). The thesis held: even the reference open dex-VLA — [[Dexora|ICRA-2026-Dexora]] (36-DoF dual-arm/dual-hand, **66.7%** vs GR00T N1's 51.7%) — keeps privileged-state RL distillation as its internal engine, and **force-without-a-sensor** ([[FD-VLA|ICRA-2026-FD-VLA]], a distilled force token that reportedly beats real F/T readings) reframes tactile/force as a *representation* problem. Deep-dive in §4b; full lists in [[ICRA Dexterous|ICRA-2026-Topic-Dexterous]] · [[Tactile|ICRA-2026-Topic-Tactile-Force]] · [[Bimanual|ICRA-2026-Topic-Bimanual]].

6. **ICML 2026 added the *methods* layer (June 2026 refresh, §4c).** The methods venue contributed algorithm/representation/theory work rather than new hardware: **[[DexMachina|ICML-2026-DexMachina]]** (decaying virtual-controller curriculum for bimanual functional retargeting, Stanford + NVIDIA), **[[DECO|ICML-2026-DECO]]** (decoupled tactile-adapter diffusion transformer + DECO-50), **[[Tabero|ICML-2026-Tabero]]** (language-modulated grip force, −70% under "gently"), **[[CTSRL|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]]** (cross-sensor tactile representations), and **[[Joint-Space Empowerment|ICML-2026-Joint-Space-Empowerment-as-a-Theory]]** (an information-theoretic *theory* of dexterity). The thesis still holds — RL/retargeting/contact remain load-bearing.

**The headline 2024+ papers:** Dex1B · DexterityGen · RobustDexGrasp · DextrAH-G/RGB · AnyRotate · DexNDM · π0.5 (long-horizon in homes) · Figure Helix-02 (4-min dishwasher demo) · Gemini Robotics · **DexMachina** (ICML 2026 bimanual retargeting).

**Production-relevant deployment milestone:** Figure Helix-02's **4-minute autonomous dishwasher loading** on a humanoid is the longest-horizon real-world dex demo shipped in 2025. π0.5 cleans real kitchens/bedrooms; Gemini Robotics runs on bi-arm Franka + Apollo humanoid.

---

## 2. Why dex is its own problem

Parallel-gripper manipulation is a ≤7-DoF planning problem with discrete contact modes. A dex hand is **16–24 DoF**; contacts are sliding/rolling/re-grasping; sub-mm finger placement changes whether the object stays in hand. This breaks three common VLA assumptions:

1. **Action chunks are short and smooth.** Dex in-hand re-orientation runs 30–90 s with hundreds of contact transitions — no action chunk captures it.
2. **Sparse reward from task success is trainable.** Dex tasks need stage-aware / contact-based shaping ([[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]], DextrAH, AnyRotate).
3. **Sim-to-real is solvable by vanilla domain randomization.** It isn't — 2025–26 trend is **learned corrections** ([[DexNDM|ICLR-2026-DexNDM]]) and **real-to-sim tuning** (Lin et al. 2025) replacing brute DR.

The problem looks much more like "hard RL with a really good simulator" than "scale imitation until it works." That framing explains why VLAs arrived late here and why they piggy-back on RL.

---

## 3. The 2024+ landscape

```mermaid
flowchart TB
  A[A. Foundation<br/>RL controllers<br/>DexterityGen]
  B[B. Foundation<br/>grasp VLAs<br/>GraspVLA/DexGraspVLA]
  C[C. Bimanual dex<br/>HATO · DexMimicGen · OKAMI]
  D[D. Generalist VLA<br/>w/ dex support<br/>DexVLA · UniHM · RFS]
  E[E. Sim-to-real RL<br/>DextrAH-G/RGB · DexNDM · AnyRotate]
  F[F. Human-video /<br/>MoCap imitation<br/>DexUMI · ManipTrans]
  G[G. Tactile-heavy dex<br/>Tactile-VLA · DexSkin]
  H[H. Compliant /<br/>soft hands<br/>KineSoft · RUKA · ORCA]

  Q{What's your constraint?}
  Q -- want a steerable dex primitive library --> A
  Q -- open-vocab grasp anything --> B
  Q -- need two-handed --> C
  Q -- language-conditioned long-horizon --> D
  Q -- in-hand reorient on real hardware --> E
  Q -- no robot data, only videos --> F
  Q -- contact-rich / fingertip-critical --> G
  Q -- cheap hardware / under-actuated --> H
```

§5–§12 detail each family with 2024+ papers.

---

## 4. RSS 2025 — the dex conference year

RSS 2025 had more flagship dex papers than any prior venue. The workshop + main-track cluster:

| Paper | Affiliation | arXiv | Headline |
|---|---|---|---|
| **Dex1B** | UCSD (Ye, Gao et al.) | [2506.17198](https://arxiv.org/abs/2506.17198) | **1 billion generated demonstrations** across Shadow / Inspire / Ability hands via DexSimple generative model. Largest dex dataset ever. |
| **DexterityGen (DexGen)** | Meta FAIR + Berkeley (Yin et al.) | [2502.04307](https://arxiv.org/abs/2502.04307) | **Foundation RL controller** over motion primitives (in-hand rotation/translation); teleop-steerable; 10–100× stability gains; pen/syringe/screwdriver dex tool use |
| **Dexonomy** | PKU-EPIC (Chen, Wang et al.) | [2504.18829](https://arxiv.org/abs/2504.18829) | Synthesizes **all 31 grasp types** from the GRASP taxonomy; 10.7K objects, 9.5M grasps, **82.3% real-world** |
| **DOGlove** | Tsinghua (Zhang, Xu et al.) | [2502.07730](https://arxiv.org/abs/2502.07730) | **<$600 open-source haptic force-feedback glove**; 21-DoF capture, 5-DoF force feedback |
| **CordViP** | PKU (Fu, Dong et al.) | [2502.08449](https://arxiv.org/abs/2502.08449) | **Correspondence-based visuomotor policy**: 6D pose + interaction-aware point clouds + diffusion; real-world SOTA on 6 dex tasks |
| **RUKA** | NYU (Zorin, Pinto et al.) | [2504.13165](https://arxiv.org/abs/2504.13165) | **3D-printed tendon-driven 15-DoF 5-finger humanoid hand**; learns joint-to-actuator models from MANUS mocap |
| **LEAP Hand v2** demo paper | CMU (Shaw, Pathak) | [v2.leaphand.com](https://v2.leaphand.com/) | **$200 hybrid rigid-soft 8-DoF hand**, under 2 h assembly. v2 Adv also exists |
| **ViTaSCOPE** | Michigan (Lee, Fazeli) | [2506.12239](https://arxiv.org/abs/2506.12239) | **Visuo-tactile implicit representation** (SDF + shear neural fields) for joint in-hand pose + extrinsic contact estimation |
| **emg2tendon** | Sagar Verma | [2508.08269](https://arxiv.org/abs/2508.08269) | First large-scale **sEMG→tendon-control** dataset (193 subjects, 370 h, MyoHand); diffusion regression baseline |
| **AMO** (Adaptive Motion Optimization) | Open-TeleVision team | [github](https://github.com/OpenTeleVision/AMO) | Humanoid whole-body hyper-dex control |

Take-away: **RSS 2025 is where the "dex field matures into a stack"** — foundation controllers (DexterityGen), foundation datasets (Dex1B), open hardware (LEAP v2, RUKA), open teleop (DOGlove), and unified representations (Dexonomy, ViTaSCOPE) all land at the same venue.

---

## 4b. ICRA 2026 — the dexterous/tactile cluster

If RSS 2025 is where dex matured into a *stack*, ICRA 2026 (Vienna, June 2026) is where that stack hit the systems community at volume: **75 papers tagged Dexterous Manipulation, 92 tagged Force & Tactile, 50 Bimanual/Dual-Arm** — full coverage in [[ICRA Dexterous|ICRA-2026-Topic-Dexterous]] · [[ICRA Tactile-Force|ICRA-2026-Topic-Tactile-Force]] · [[ICRA Bimanual|ICRA-2026-Topic-Bimanual]]. The single most important confirmation: **dexterity still was *not* absorbed by the VLA wave.** RL-in-sim, sim-to-real transfer, contact mechanics, and bespoke hand hardware remain the load-bearing techniques — exactly the thesis of §2. The standouts map cleanly onto the families above:

- **Family A/E (RL + sim-to-real) stays the core.** The ICRA frontier is *learned corrections*, not more DR — vindicating §9. **DexCtrl** (2505.00991) reframes the gap as low-level *controller* mismatch and jointly learns actions + controller params with online gain adaptation (85% real, −40% task time); **Best of Sim and Real** (2509.25747) decouples sim-control from real-perception; **DexSinGrasp** (2504.04516) does RL singulation-then-grasp in clutter; **DextrAH-RGB** (already in §5/§9) appears at the venue as the end-to-end RGB distillation entry.
- **Family B (foundation grasp) is the one part genuinely converging on a foundation-model paradigm — but for *grasp synthesis*, not closed-loop policy.** The new axis is **cross-embodiment**: **CEDex** (2509.24661) aligns robot kinematics to human-like contact reps to build 500K objects / 4 grippers / 20M grasps (largest cross-embodiment set); **MachaGrasp** (2510.06068, morphology-conditioned eigengrasps), **T(R,O) Grasp** (2510.12724, graph diffusion over robot–object transforms, 94.8%), **UltraDexGrasp** (2603.05312, 20M-frame *bimanual* set, 81.2% real zero-shot), and **One-Policy-Fits-All** extend it. A new **functional/affordance** sub-thread (CoDex, "CorDex" 2601.05243, OmniDexGrasp 2510.23119, UniFucGrasp) pushes past stability toward tool-use grasps.
- **Family F (human-video data) becomes the dominant scaling route.** **Dexterity from Smart Lenses / AINA** (2511.16661) collects multi-fingered policy data from anyone via Aria Gen 2 glasses, lifting video to approximate 4D; **DemoBot** (2601.01651, single RGB-D human video → bimanual skills), **DemoDiffusion** (2506.20668), and **Deep Sensorimotor Control** (2508.18691) round it out — the smart-glasses/wearable pipeline is the cohort's signature.
- **Family C (bimanual) and the first native dex-VLAs.** 🆕 [[Dexora|ICRA-2026-Dexora]] is the reference open stack — fully open-source **36-DoF dual-arm/dual-hand** VLA (AIRBOT×2 + XHAND×2), hybrid exoskeleton+Vision-Pro teleop, discriminator-weighted diffusion, **66.7%** dexterous success vs GR00T N1's 51.7%. Consistent with §8, even it keeps privileged-state distillation as the internal engine. **Residual Off-Policy RL** (2509.19301) reports the first real-world RL on a dexterous humanoid (29-DoF bimanual). **DQ-RISE** (2509.17450) quantizes hand state so high-DoF fingers don't dominate the coupled arm–hand action space.
- **Family G (tactile) goes from cluster to the venue's signature modality.** Three shifts: VBTS hardware *splintered* into a design space (MoiréTac, TransTac/UVDtact UV-encoded elastomers, EIT/magnetic/acoustic transduction); optical-tactile sim-to-real went **differentiable + physically-calibrated** (**DOT-Sim** 2604.27367 MPM + residual rendering, ETac, TacFlex, ConTact); and tactile moved *inside* policies. **SaTA** (2510.14647) anchors tactile features to the hand frame for sub-mm USB-C mating (+30% over visuo-tactile baselines, the strongest tactile-dex result); **FBI** (2508.14441) links tactile to object motion in a one-step diffusion policy. The headline idea is **force-without-a-sensor**: 🆕 [[FD-VLA|ICRA-2026-FD-VLA]] (2602.02142) distills a force token from vision+state into the VLM, with the distilled token reportedly *beating* real sensor readings — reframing force sensing as a representation problem, not a hardware requirement. → full touch-centric treatment in the [[Tactile VLA cross-paper review|Review-Tactile-VLA]].
- **Family H (hardware) keeps ICRA's mechanical heritage.** Tendon-driven **DexHand 021**, underactuated **SoftHand Model-W**, the reconfigurable **Folding Hand**, and the conceptual standout **Suction Leap-Hand** (2509.20646) — suction cups on fingertips replace force-closure with single-point adhesion, *changing the learning problem* (one-handed paper cutting, in-hand writing).

**Net read:** ICRA 2026 corroborates every §17 trend on real hardware — DR-only dying, foundation *grasp* (not policy) consolidating, bimanual and tactile as first-class clusters, hardware democratizing — while adding two ICRA-specific signatures: **cross-embodiment grasp generation** and **smart-glasses human-video data pipelines**. The deployment lineage (CoRL→NeurIPS→ICLR→CVPR→ICRA) is detailed in the [[ICRA 2026 Survey|ICRA-2026-VLA-Manipulation-Survey]].

---

## 4c. ICML 2026 — the dexterous/tactile methods cluster

ICML 2026 (Seoul, July 2026) is the *methods* venue's turn. Of ~99 manipulation papers ([[ICML 2026 index|ICML-2026]]), a compact **dexterous · bimanual · tactile/force** cluster lands — and, true to ICML, it is **methodology-heavy** (retargeting algorithms, representation learning, information-theoretic theory, plug-in adapters) rather than hardware/systems. It reinforces §17's trends and adds an ML-flavored angle. Mapped onto the families:

- **Family C/F (bimanual + human-demo retargeting) — the headline.** 🆕 **[[DexMachina|ICML-2026-DexMachina]]** (Stanford + NVIDIA; Mandi, Song, Fox, Mandlekar; [2505.24853](https://arxiv.org/abs/2505.24853)) is the cluster's strongest dex paper — *functional retargeting* for **bimanual** dex via an auto-curriculum of **virtual object controllers whose gains exponentially decay** as the policy learns, transferring long-horizon human hand-object clips (e.g. multi-step "Waffleiron") to multiple robot hands, plus a sim benchmark. The ML-venue counterpart to ICRA's retargeting/human-video thread (ManipTrans, AINA) — RL-tracking-from-human-demos rather than teleop. *Classification note: the "controller" here is a virtual **object** controller used as a training scaffold; DexMachina is a **policy-learning/retargeting** method (Family C+F), not a steerable low-level hand controller like Family A's DexterityGen — see [[its page|ICML-2026-DexMachina]].*
- **Family C+G (bimanual + tactile) — decoupled multimodal policies.** 🆕 **[[DECO|ICML-2026-DECO]]** (BAAI + TU Munich; [2602.05513](https://arxiv.org/abs/2602.05513)) is a **decoupled** multimodal diffusion transformer that disentangles vision / proprioception / tactile through separate conditioning paths, with a **plug-in LoRA tactile adapter** (<10% params) on a frozen vision-action backbone; releases the **DECO-50** 50 h bimanual dex-tactile dataset; **72.25%** avg (+21% over baseline; tactile adapter alone +10.25%, +20% on contact-rich). Solves Family B's "vision drowns out touch" via architecture rather than routing.
- **Family G (tactile/force-language) — gentle, force-aware control.** 🆕 **[[Tabero|ICML-2026-Tabero]]** ([2605.27886](https://arxiv.org/abs/2605.27886)) pairs a vision-tactile-language benchmark (Isaac Lab tactile sim) with a VTLA model using a **decoupled force-position command interface**; it modulates grip force by linguistic adverb ("gently" → 3.7 N vs "firmly" → 32.4 N), **cutting average grip force >70%** under gentle instructions — the clearest "hold it gently / until you feel it" language↔force grounding yet, directly attacking the thin-language↔touch-grounding gap flagged in the [[Tactile VLA review|Review-Tactile-VLA]] (§5 #6). Without tactile, the hardest tasks score 0%.
- **Family G (cross-sensor tactile representation) — the ICML echo of FTP-1.** 🆕 **[[CTSRL|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]]** learns **sensor-agnostic visuo-tactile representations** (Cross-Sensor Modulator + synthetic-then-real SSL) that generalize to **unseen tactile sensors** — the representation-level sibling of the cross-sensor *policy* push ([[FTP-1|Review-FTP-1]], [[AnyTouch 2|ICLR-2026-AnyTouch-2]]); cross-sensor axis detailed in the [[Tactile VLA review|Review-Tactile-VLA]].
- **Family F (egocentric human-video) — pressure from video.** 🆕 **[[EgoTactile|ICML-2026-EgoTactile]]** estimates **full-hand grasp pressure for everyday objects from egocentric video** (EgoPressureDiff, video-diffusion backbone), including a bare-hand uninstrumented subset — pushing the human-video route from kinematics into *contact force*.
- **Dexterity theory — a genuinely ICML contribution.** 🆕 **[[Joint-Space Empowerment|ICML-2026-Joint-Space-Empowerment-as-a-Theory]]** (Heald, Caggiano, Kumar, Sahani — MyoSuite lineage) proposes an **information-theoretic principle** (control over one's own body) to discover low-dimensional high-empowerment action manifolds for **overactuated musculoskeletal** systems, improving dexterity and sample efficiency. The cluster's only first-principles theory paper.
- **Family D (contact-phase routing).** 🆕 **[[Move-Then-Operate|ICML-2026-Move-Then-Operate]]** splits manipulation into a coarse **"move"** phase and a contact-critical **"operate"** phase via a dual-expert policy with a learnable phase selector — **+24% over a π0 baseline** — the explicit-behavioral-phasing form of §8's "VLA for sequencing, specialist for contact."

**Net read:** ICML 2026 doesn't overturn the dex thesis — RL / retargeting / contact mechanics still dominate — but it contributes the *methods layer*: DexMachina's decaying-controller curriculum, DECO's decoupled tactile adapter, Tabero's language↔force grounding, CTSRL's cross-sensor representations, and Joint-Space Empowerment's theory. The ICLR companion on the human-video axis is **[[Being-H0|ICLR-2026-Human-Video-Pretraining]]** (part-level motion tokenization from human-hand video → dex, [2507.15597](https://arxiv.org/abs/2507.15597)). Full venue context: [[ICML 2026 index|ICML-2026]].

---

## 5. Family A — Foundation RL controllers (NEW in 2024+)

**Pattern:** train a controller over *low-level dex primitives* (in-hand rotation, translation, finger gaiting) with massive RL at scale, then expose it as a steerable API that higher-level policies or teleop can call.

| Paper | Year | Contribution |
|---|---|---|
| **DexterityGen / DexGen** | RSS 2025 | The canonical example. RL-pretrained over motion primitives; teleop commands steer the primitive selection. 10–100× stability gain on pen / syringe / screwdriver. A different abstraction from task-policies. |
| **DextrAH-G** | CoRL 2024, [2407.02274](https://arxiv.org/abs/2407.02274) | **RL teacher + student distillation** over *vectorized geometric fabrics* → depth-based pixels-to-action grasping anything; zero-shot sim-to-real on 23-DoF arm+hand |
| **DextrAH-RGB** | 2024, [2412.01791](https://arxiv.org/abs/2412.01791) | Same recipe but **RGB** student policy — removes depth-sensor dependency |
| **DexCtrl** | 2025, [2505.00991](https://arxiv.org/abs/2505.00991) | Adaptive controller learning for sim-to-real dex |

**Why this matters:** most prior dex RL solved *one task per policy*. Foundation controllers reshape the problem into "train once, compose many" — the dex equivalent of what Diffusion Policy + imitation did for tabletop.

---

## 6. Family B — Foundation grasp VLAs (2024+)

Dex-specific VLAs that treat *open-vocabulary grasping* as the foundation task.

| Paper | Year | Scale / angle |
|---|---|---|
| **GraspVLA** (Galbot) | 2025 | **SynGrasp-1B** — 1B-frame synthetic grasps |
| **DexGraspVLA** (Psi-Robot) | AAAI 2026 Oral, [2502.20900](https://arxiv.org/abs/2502.20900) | Dex grasp VLA framework; code released |
| **DexVLG** | ICCV 2025, [2507.02747](https://arxiv.org/abs/2507.02747) | Dex vision-language-grasp |
| **[[DexGrasp Anything\|CVPR-2025]]** (Highlight) | CVPR 2025, [2503.08257](https://arxiv.org/abs/2503.08257) | **Physics-aware universal dex grasp synthesis** via diffusion with surface-pull + penetration-repulsion guidance; 3.4M grasps / 15k objects |
| **[[FoundationGrasp\|IROS-2025]]** | IROS 2025 | Foundation-scale grasp model |
| **[[UniGraspTransformer\|CVPR-2025]]** | CVPR 2025 | Universal transformer over grasps |
| **Dexonomy** | RSS 2025, [2504.18829](https://arxiv.org/abs/2504.18829) | Full **31-grasp-type taxonomy** synthesis — distinct angle from object-generality-focused DexGrasp Anything |
| 🆕 **[[DemoGrasp\|ICLR-2026-DemoGrasp]]** | ICLR 2026, [OpenReview](https://openreview.net/forum?id=Bf4FeuW0Mr) | **Universal dexterous grasping from a *single* demonstration** — a demo-editor + RL-replay recipe on full arm+hand (not floating-wrist), no privileged contact; ~75% open-loop on training objects (PKU + BeingBeyond) |
| **DexGraspNet 2.0** | 2024, [2410.23004](https://arxiv.org/abs/2410.23004) | Generative grasping in cluttered scenes |
| **FunGrasp** | 2024, [2411.16755](https://arxiv.org/abs/2411.16755) | Functional grasping |

**Key finding:** foundation grasp has fragmented into *axes*:
- **Object generality** (DexGrasp Anything, DexGraspNet 2.0)
- **Grasp-type taxonomy** (Dexonomy — 31 grasp types)
- **Open-vocabulary language** (GraspVLA, DexGraspVLA, DexVLG)
- **Physics-informed synthesis** (DexGrasp Anything, Dexonomy)

No single paper wins all four axes.

---

## 7. Family C — Bimanual dex (biggest growth area 2024+)

Two-handed dex manipulation exploded as a distinct sub-field in 2024. Flagship papers:

| Paper | Year | Contribution |
|---|---|---|
| **Twisting Lids Off with Two Hands** | arXiv 2024, [2403.02338](https://arxiv.org/abs/2403.02338) | Early sim-to-real bimanual RL (Toru Lin et al.); anchor paper for 2024 bimanual |
| **HATO** | ICRA 2025, [2404.16823](https://arxiv.org/abs/2404.16823) | **Psyonic Ability bimanual visuotactile**; 30 min – 2 h of data → complex tasks. Canonical Psyonic-hand paper |
| **Bunny-VisionPro** | 2024, [2407.03162](https://arxiv.org/abs/2407.03162) | **Vision Pro bimanual teleop** with haptic feedback (UCSD) |
| **DexMimicGen** | ICRA 2025 (NVIDIA), [2410.24185](https://arxiv.org/abs/2410.24185) | **Auto-generates 20K+ bimanual demos from 60 human demos** across 9 tasks, 3 sims, real world. Bimanual analog of MimicGen |
| **BiDex (Bimanual Dexterity)** | 2024, [2411.13677](https://arxiv.org/abs/2411.13677) | <$30K total bimanual LEAP v2 + xArm teleop via Manus gloves. Beats SteamVR/Vision Pro for bimanual |
| **BiDexHD** (Learning Diverse Bimanual Dex from Humans) | 2024, [2410.02477](https://arxiv.org/abs/2410.02477) | Teacher-student over bimanual datasets, shared two-stage reward |
| 🆕 **[[DexMachina\|ICML-2026-DexMachina]]** | ICML 2026, [2505.24853](https://arxiv.org/abs/2505.24853) | **Functional retargeting** for bimanual dex; decaying virtual-object-controller curriculum transfers long-horizon human hand-object clips to multiple hands + sim benchmark (Stanford + NVIDIA) |
| 🆕 **[[DECO\|ICML-2026-DECO]]** | ICML 2026, [2602.05513](https://arxiv.org/abs/2602.05513) | **Decoupled** multimodal diffusion transformer (vision/proprio/tactile split) + plug-in LoRA tactile adapter; **DECO-50** 50 h dataset; **72.25%** avg, **+21%** over baseline |
| 🆕 **[[Dexora\|ICRA-2026-Dexora]]** | ICRA 2026, [2605.18722](https://arxiv.org/abs/2605.18722) | **Open-source 36-DoF dual-arm/dual-hand VLA** (AIRBOT ×2 + XHAND ×2); diffusion-transformer head + discriminator-guided PU training; **66.7%** dexterous success vs GR00T N1's 51.7% |
| 🆕 **[[FD-VLA\|ICRA-2026-FD-VLA]]** | ICRA 2026, [2602.02142](https://arxiv.org/abs/2602.02142) | **Force-distilled** VLA — predicts a force token from vision+state, giving contact-rich dexterity **without a force/torque sensor** (distilled token beats real sensor readings) |
| **AsymDex** | 2024, [2411.13020](https://arxiv.org/abs/2411.13020) | **Asymmetric bimanual RL** with relative coordinates; 7 bimanual tasks |
| **OKAMI** | CoRL 2024, [2410.11792](https://arxiv.org/abs/2410.11792) | **Single RGB-D video → bimanual humanoid dex** (Yuke Zhu / UT-Austin) |
| **DexMan** | 2025, [2510.08475](https://arxiv.org/abs/2510.08475) | Bimanual dex from RGB video (real + generated); **+19% on OakInk-v2** over prior |
| **[[VTAO-BiManip\|IROS-2025]]** | IROS 2025, [2501.03606](https://arxiv.org/abs/2501.03606) | Visuo-Tactile-Action pretraining for bimanual |
| **[[Fabrica\|CoRL-2025-Fabrica]]** | **CoRL 2025 Best Paper** | Dual-arm general multi-part assembly with integrated planning + learning |
| **[[Visual Imitation → Humanoid\|CoRL-2025-Visual-Imitation-Humanoid]]** | **CoRL 2025 Best Student Paper** | Internet video → sim humanoid → bimanual real humanoid |

**Key insight:** two-handed dex is inherently *different from two independent single-hand policies* — coordination primitives (hand-off, stabilize-with-one-manipulate-with-other, asymmetric tools) don't exist in single-hand data. That's why 2024 produced **dedicated bimanual benchmarks** (ARCTIC, OakInk2, GigaHands) and **bimanual-specific algorithms** (AsymDex, BiDexHD, DexMimicGen).

---

## 8. Family D — Generalist VLA with dex support (2024+)

Pre-2025 VLAs were gripper-only. The 2025–26 wave adds dex action heads — but **RL remains the internal mechanism**.

| Paper | Role of RL | Hand |
|---|---|---|
| **[[DexVLA\|CoRL-2025-DexVLA]]** | Plug-in ~1B diffusion expert; RL sometimes added for contact refinement | Allegro / LEAP |
| **[[π0.5\|CoRL-2025-pi05]]** | Flow-matching action expert extended to 5-finger; hierarchical subtask head; **long-horizon kitchen/bedroom cleanup in real homes** | Mixed incl. bimanual |
| **[[UniHM\|ICLR-2026-UniHM]]** | Universal humanoid manipulation (RL + imitation) | Humanoid hands |
| **[[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]]** | Full-body VLA including dex actuation | Humanoid |
| **[[RFS — Residual Flow Steering\|ICLR-2026-RFS]]** | **RL-trained residual** flow on top of a frozen flow-matching base | Shadow / Allegro |
| **[[π*0.6 + RECAP\|PI-RECAP]]** | **Outcome-conditioned RL** on π0.6 base; fold laundry in real homes, make espresso | Mixed |
| **Gemini Robotics** (DeepMind, 2025) | VLA adapted to bi-arm Franka + Apollo humanoid; 7 dex manip tasks (zipping lunchbox, origami, salad) | — |
| **Gemini Robotics On-Device** | Edge variant | — |
| **[[RoboDexVLM\|IROS-2025]]** | Dex manipulation task planning with VLM | — |
| **DexGraspVLA** (AAAI 2026 Oral) | Dex grasp VLA | — |

**Critical observation from the 2024–25 literature:** no generalist VLA has matched the dex performance of specialist RL stacks on **in-hand reorient**. RFS + PLD + RECAP all suggest the winning pattern is **VLA for high-level sequencing, RL for contact phase**.

---

## 9. Family E — Sim-to-real RL (still the dex core)

The 2024–26 RL wave moved *past* domain randomization toward **learned sim-to-real corrections**.

| Paper | Year | Key move |
|---|---|---|
| **DextrAH-G** | CoRL 2024, [2407.02274](https://arxiv.org/abs/2407.02274) | Teacher-student + geometric fabrics; zero-shot depth-to-action grasp anything |
| **DextrAH-RGB** | 2024, [2412.01791](https://arxiv.org/abs/2412.01791) | Same, but RGB student → no depth sensor |
| **DemoStart** (DeepMind) | 2024, [2409.06613](https://arxiv.org/abs/2409.06613) | **Auto-curriculum** from sparse reward + small demos; 100× fewer demos than BC; zero-shot sim-to-real from pixels |
| **AnyRotate** | CoRL 2024, [2405.07391](https://arxiv.org/abs/2405.07391) | **Gravity-invariant continuous rotation with tactile**; first in-hand rotation under *continuously rotating* hand gravity |
| **Lessons from Learning to Spin "Pens"** | CoRL 2024, [2407.18902](https://arxiv.org/abs/2407.18902) | RL oracle + high-fidelity trajectories + <50 real trajectories for fine-tune. Pen-spinning as a canonical hard contact problem |
| **Lin et al. Humanoid Sim-to-Real** | 2025, [2502.20396](https://arxiv.org/abs/2502.20396) | **Automated real-to-sim tuning** + contact/object-goal rewards + divide-and-conquer distillation; humanoid grasp-and-reach, box-lift, bimanual handover |
| **RobustDexGrasp** | CoRL 2025, [2504.05287](https://arxiv.org/abs/2504.05287) | **97% sim / 94.6% real** on zero-shot dex grasping; **recovers from 250g disturbances** |
| **[[ClutterDexGrasp\|CoRL-2025-ClutterDexGrasp]]** | CoRL 2025 Oral | First zero-shot sim-to-real **closed-loop** dex grasping in clutter |
| **[[DexNDM\|ICLR-2026-DexNDM]]** | ICLR 2026 | **Per-joint neural dynamics correction** from seconds of real data — replaces brute DR |
| 🆕 **[[D-REX\|ICLR-2026-D-REX]]** | ICLR 2026, [2603.01151](https://arxiv.org/abs/2603.01151) | **Differentiable real-to-sim-to-real** for dexterous grasping; HaMeR human-hand → dex-retargeting → Allegro, closes the gap with a differentiable sim loop (USC + Berkeley; Abbeel, Malik) |
| 🆕 **[[OmniReset\|ICLR-2026-Emergent-Dexterity]]** | ICLR 2026, [2603.15789](https://arxiv.org/abs/2603.15789) | **Emergent dexterity from diverse resets + large-scale RL**; distilled visuomotor policy transfers **zero-shot to real** with robust *retrying* behavior (UW WEIRD Lab; Gupta) |

**Trend: DR-only is dying.** The frontier is *learning the sim-to-real gap* (DexNDM per-joint correction, Lin et al. real-to-sim identification) rather than averaging across it.

---

## 10. Family F — Human-video / MoCap imitation (2024+)

Human hand data is orders of magnitude cheaper than robot teleop. Two sub-branches that matured in 2024.

### 10.1 MoCap retargeting
| Paper | Year | Contribution |
|---|---|---|
| **[[ManipTrans\|CVPR-2025]]** | CVPR 2025, [2503.21860](https://arxiv.org/abs/2503.21860) | Two-stage (generalist trajectory imitator + residual FT) transfer from human MoCap to dex robots; **releases DexManipNet** (3.3k episodes) |
| **[[VidBot\|CVPR-2025]]** | CVPR 2025, [2503.07135](https://arxiv.org/abs/2503.07135) | Monocular human video → depth foundation model + SfM → metric 3D hand trajectories → diffusion policy. **+20% over SOTA zero-shot across 13 tasks** |
| **DexMimicGen** | ICRA 2025, [2410.24185](https://arxiv.org/abs/2410.24185) | Scale bimanual demos 60 → 20K automatically |
| 🆕 **[[Being-H0\|ICLR-2026-Human-Video-Pretraining]]** | ICLR 2026, [2507.15597](https://arxiv.org/abs/2507.15597) | **Physical instruction tuning** — pretrains a VLA from large-scale human-hand video with **part-level motion tokenization** + perspective alignment; transfers to dexterous robots (PKU / RUC / BeingBeyond) |
| 🆕 **[[DexMachina\|ICML-2026-DexMachina]]** | ICML 2026, [2505.24853](https://arxiv.org/abs/2505.24853) | **Functional retargeting** from human hand-object clips via a decaying virtual-controller curriculum (also Family C) |

### 10.2 In-the-wild video + wearable interfaces
| Paper | Year | Contribution |
|---|---|---|
| **ViViDex** | 2024, [2404.15709](https://arxiv.org/abs/2404.15709) | Vision-based dex from in-the-wild videos |
| **[[DexUMI\|CoRL-2025-DexUMI]]** (Best Paper Finalist) | CoRL 2025 | **Wearable sensorized glove** makes human hand the universal manipulation interface; breaks dex-data bottleneck |
| **Open-TeleVision** | CoRL 2024, [2407.01512](https://arxiv.org/abs/2407.01512) | Immersive VR teleop for humanoid dex (open-source) |
| **ACE teleop** | 2024, [2408.11805](https://arxiv.org/abs/2408.11805) | Cross-platform visual-exoskeleton teleop |
| **HOMIE** | 2025, [2502.13013](https://arxiv.org/abs/2502.13013) | **Isomorphic exoskeleton cockpit** for humanoid loco-manipulation |
| **TeleOpBench** | 2025, [2505.12748](https://arxiv.org/abs/2505.12748) | Simulator-centric dual-arm dex teleop benchmark (H1-2, GR1-T2, G1) |
| **Open TeleDex** | 2025, [2510.14771](https://arxiv.org/abs/2510.14771) | Hardware-agnostic teleop IL system |
| **DOGlove** | RSS 2025, [2502.07730](https://arxiv.org/abs/2502.07730) | **$600 open-source haptic glove** |

---

## 11. Family G — Tactile-heavy dex (full cluster 2024+)

IROS 2025 named tactile a full research track. The 2024–26 tactile cluster:

| Paper | Year | Novelty |
|---|---|---|
| **[[DexSkin\|CoRL-2025]]** (Oral) | CoRL 2025 | Full-coverage conformable robotic skin; benchmarked across teleop / IL / RL |
| **AnyRotate** (above) | CoRL 2024 | Gravity-invariant tactile rotation |
| **Tactile-VLA** | 2025, [2507.09160](https://arxiv.org/abs/2507.09160) | Tactile + π0-style backbone + hybrid position-force |
| **VLA-Touch** | 2025, [2507.17294](https://arxiv.org/abs/2507.17294) | Pretrained tactile-language model + diffusion controller refining VLA actions |
| **TaF-VLA** | 2026, [2601.20321](https://arxiv.org/abs/2601.20321) | Tactile + 6-axis force/torque grounding; **10M-sample dataset** + automated data acquisition |
| **OmniVTLA** | 2025, [2508.08706](https://arxiv.org/abs/2508.08706) | Vision-Tactile-Language-Action with semantic-aligned tactile |
| 🆕 **[[OmniVTA\|Review-OmniVTA]]** | 2026, [2603.19201](https://arxiv.org/abs/2603.19201) | **Visuo-tactile world model** (predicts short-horizon contact) + **60 Hz reflexive controller** servoing predicted-vs-observed tactile; GelSight-Mini; OmniViTac dataset (21k+ traj / 86 tasks). The "servo on the sensor" counterpoint to FD-VLA's "remove the sensor." |
| **ViTaSCOPE** | RSS 2025, [2506.12239](https://arxiv.org/abs/2506.12239) | Visuo-tactile implicit SDF + shear neural fields |
| **[[VTAO-BiManip\|IROS-2025]]** | IROS 2025 | Visuo-Tactile-Action bimanual pretraining |
| **Tactile Beyond Pixels** (Meta FAIR + GT) | CoRL 2025 | Pretrains tactile reps from **~1M contact-rich interactions** across 4 tactile modalities |
| 🆕 **[[DECO\|ICML-2026-DECO]]** | ICML 2026, [2602.05513](https://arxiv.org/abs/2602.05513) | Decoupled diffusion transformer + **plug-in LoRA tactile adapter** (<10% params) on frozen backbone; tactile adapter alone **+10.25%** (+20% on contact-rich); DECO-50 dataset |
| 🆕 **[[Tabero\|ICML-2026-Tabero]]** | ICML 2026, [2605.27886](https://arxiv.org/abs/2605.27886) | Vision-tactile-language benchmark + VTLA; **decoupled force-position interface**; language-modulated grip force (**−70%** under "gently"); no-tactile baseline = 0% |
| 🆕 **[[CTSRL\|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]]** | ICML 2026 | **Sensor-agnostic** visuo-tactile representation (Cross-Sensor Modulator + synthetic→real SSL); generalizes to **unseen tactile sensors** |
| 🆕 **[[EgoTactile\|ICML-2026-EgoTactile]]** | ICML 2026 | Full-hand **grasp pressure from egocentric video** (EgoPressureDiff); bare-hand uninstrumented subset |
| 🆕 **[[DexMove\|ICLR-2026-DexMove]]** | ICLR 2026, [OpenReview](https://openreview.net/forum?id=dT3ZciXvNX) | **Tactile-guided *non-prehensile* dexterous manipulation** (push/slide/pivot) with Franka FR3 + Allegro + R-Tac fingertip markers (120 FPS); argues multi-finger distributed contacts beat a gripper for thin/round objects |

Before 2024, tactile was a niche with a few hero papers. In 2024–26 it became a **multi-paper cluster per major venue** — and by ICML 2026 the tactile thread split into *policy-integration* (DECO's adapter, Tabero's force-language), *cross-sensor representation* (CTSRL, AnyTouch 2), and *human-video pressure* (EgoTactile). The cross-sensor axis is now its own story — see the [[Tactile VLA review|Review-Tactile-VLA]] (FTP-1, the first cross-sensor tactile *foundation policy*).

---

## 12. Family H — Compliant / soft hands (new 2024+ cluster)

Cheap, 3D-printable, and under-actuated hardware catalyzes the "democratization" trend.

| Paper | Year | Hardware / cost |
|---|---|---|
| **LEAP Hand v2 / v2 Adv** | RSS 2025, [v2.leaphand.com](https://v2.leaphand.com/) | **$200, <2h assembly**, hybrid rigid-soft 8-DoF |
| **ORCA Hand** | 2025, [2504.04259](https://arxiv.org/abs/2504.04259) | ETH/Stocker. **<CHF 2K**, 17-DoF tendon-driven, integrated tactile; <8h assembly. Benchmarked on teleop/IL/sim-to-real RL |
| **RUKA** | RSS 2025, [2504.13165](https://arxiv.org/abs/2504.13165) | NYU/Pinto. Tendon-driven 15-DoF 3D-printed; learns joint-to-actuator from MANUS mocap |
| **[[KineSoft\|CoRL-2025]]** (Oral) | CoRL 2025 | Proprioception-only imitation on soft hands |
| 🆕 **[[House of Dextra\|ICLR-2026-House-Of-Dextra]]** | ICLR 2026, [2512.03743](https://arxiv.org/abs/2512.03743) | **Cross-embodied co-design of dexterous hands** — jointly optimizes hand *morphology* and *policy* across embodiments; the design-the-hand-with-the-policy angle (UCSD/UCSB; X. Wang, H. Su) |
| **ADAPT Hand** | 2024, [2404.05262](https://arxiv.org/abs/2404.05262) | Biomimetic distributed compliance |
| **Soft Robotic Dynamic In-Hand Pen Spinning** | 2024, [2411.12734](https://arxiv.org/abs/2411.12734) | Soft-robot variant of pen spinning |

---

## 13. Datasets (2024+)

> **For the *data-source* view** — web-video → egocentric → glove/exo → retargeting → sim → target-hand teleop, with per-type pros/cons and an approach×data matrix — see **[[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]]**.


| Dataset | Year | Size | Modality |
|---|---|---|---|
| **Dex1B** | RSS 2025, [2506.17198](https://arxiv.org/abs/2506.17198) | **1B** generated grasping + articulation demos | Synthetic, 3 hands |
| **SynGrasp-1B** (underlies GraspVLA) | 2025 | 1B frames | Synthetic |
| **OakInk2** | CVPR 2024, [GitHub](https://github.com/oakink/OakInk2) | **3K bimanual rearrangement sequences, 7.17M frames** | RGB + MoCap |
| **GigaHands** | CVPR 2025, [2412.04244](https://arxiv.org/abs/2412.04244) | Massive annotated bimanual hand activities | 5 hands, 103 objects |
| **ARCTIC** | CVPR 2023 (anchor for 2024 bimanual), [2204.13662](https://arxiv.org/abs/2204.13662) | **Bimanual articulated**; 2.1M frames | MoCap |
| **TACO** | CVPR 2024, [2401.08399](https://arxiv.org/abs/2401.08399) | 2.5K motion sequences | **Bimanual tool-action-object** ego + third-person |
| **[[EgoDex\|ICLR-2026-EgoDex]]** | ICLR 2026 | 829h | Egocentric Vision Pro dex |
| **DexGraspNet 2.0** | 2024, [2410.23004](https://arxiv.org/abs/2410.23004) | — | Generative grasping in cluttered scenes |
| **Dexonomy dataset** | RSS 2025 | 10.7K objects, 9.5M grasps, 31 grasp types | Taxonomy-conditional |
| **DexManipNet** (ManipTrans) | CVPR 2025 | 3.3k episodes | Human MoCap → dex |
| **Humanoid Everyday** | 2025, [2510.08807](https://arxiv.org/abs/2510.08807) | Open-world humanoid manip | Unitree G1 (Dex3-1) + H1 (Inspire) |
| **emg2tendon** | RSS 2025, [2508.08269](https://arxiv.org/abs/2508.08269) | **193 subjects, 370 h** | sEMG → tendon control |

**The 2024+ shift:** datasets now come in two flavors — **billion-scale synthetic** (Dex1B, SynGrasp-1B) for pretraining, and **real annotated bimanual** (OakInk2, GigaHands, ARCTIC, TACO) for evaluation. The single-demo-dataset era is over.

---

## 14. Real-world deployments & industry (2024+)

The deployment frontier moved in 2024–25 from "lab demo" to "long-horizon autonomous home/factory task."

| System | Year | Deployment |
|---|---|---|
| **Figure Helix / Helix-02** | 2025, [figure.ai](https://www.figure.ai) | **4-minute autonomous dishwasher loading on a humanoid** — longest-horizon real-world dex demo shipped in 2025 |
| **[[π0.5\|CoRL-2025-pi05]]** (PI) | CoRL 2025 | Cleans real kitchens and bedrooms in **entirely new homes** — first end-to-end learning system doing so |
| **[[π0.7\|PI-pi07]]** (PI) | Apr 2026 | Zero-shot UR5e laundry folding at expert-teleoperator quality |
| **[[π*0.6 + RECAP\|PI-RECAP]]** (PI) | Nov 2025 | RL-specialist-level on laundry / box assembly / espresso |
| **Gemini Robotics** (DeepMind) | 2025, [2503.20020](https://arxiv.org/abs/2503.20020) | VLA on bi-arm Franka + Apollo humanoid; 7 dex manip tasks (zipping lunchbox, origami, salad dressing) |
| **Gemini Robotics On-Device** | Jun 2025 | Edge variant |
| **1X NEO Gamma** | 2025 | Home humanoid launch |
| **Tesla Optimus Gen-3** | 2025 | 22 DoF per hand (marketing) |
| **Figure 02** | 2025 | 16 DoF per hand (marketing) |
| **PSYONIC × NVIDIA Isaac Lab** | 2025 | Real-to-real transfer announcement |
| **Dyson Robotics Lab** | 2025 | £2.75B robotics investment; 250+ engineer hiring (ICRA 2025). Industrial, few peer-reviewed papers |

---

## 15. In-hand reorient — the benchmark split

OpenAI-Dactyl-style **single-cube in-hand reorient** has been benchmark-saturated since 2022. The 2024+ frontier pushed two dimensions:

- **Arbitrary objects:** Visual Dexterity (2022), RobustDexGrasp (2025, 94.6% real, 250g disturbance recovery)
- **Continuous rotation + gravity invariance:** AnyRotate (2024)
- **Pen spinning (high-precision / high-skill):** Lessons from Learning to Spin Pens (CoRL 2024), DexterityGen (2025)
- **Foundation-level multi-primitive:** DexterityGen (RSS 2025) — rotation and translation as primitives

Arbitrary-object arbitrary-rotation under adversarial disturbance is **not solved** — that's the current open target.

---

## 16. Teleop frameworks (2024+ ecosystem)

| Tool | Year | Function |
|---|---|---|
| **DexMimicGen** | ICRA 2025 | Auto-generate 20K+ bimanual demos from 60 |
| **Open-TeleVision** | CoRL 2024 | VR humanoid dex teleop (open) |
| **ACE teleop** | 2024 | Cross-platform visual-exoskeleton |
| **Bunny-VisionPro** | 2024 | Vision Pro bimanual haptic |
| **HOMIE** | 2025 | Isomorphic exoskeleton cockpit |
| **HATO** | ICRA 2025 | Psyonic bimanual recipe |
| **Open TeleDex** | 2025 | Hardware-agnostic |
| **TeleOpBench** | 2025 | Sim benchmark (H1-2, GR1-T2, G1) |
| **DOGlove** | RSS 2025 | $600 haptic glove |
| **AMO** | RSS 2025 | Humanoid whole-body hyper-dex |

---

## 17. Trends specific to 2024+

1. **Scale consolidation.** The field moved from O(1k) demos (DexYCB) to O(1B) (Dex1B, SynGrasp-1B) in 18 months. Synthesis via DexMimicGen-style auto-generators is the new pattern.
2. **DR-only sim-to-real is dying.** DexNDM's per-joint neural correction, Lin et al.'s automated real-to-sim tuning, and RobustDexGrasp's disturbance-aware training all move past brute-force randomization.
3. **Foundation controllers emerge.** DexterityGen (RSS 2025) is the first to train a *primitive-level* RL foundation controller that can be teleop-steered. This is the "Segment Anything" moment for dex primitives.
4. **Bimanual dex becomes a first-class cluster.** HATO, DexMimicGen, OKAMI, DexMan, BiDex, BiDexHD, AsymDex, VTAO-BiManip, Fabrica (Best Paper), Visual-Imitation→Humanoid (Best Student Paper). Two-handed is no longer "single-hand ×2."
5. **Hardware democratization.** LEAP v2 ($200), ORCA ($2K), RUKA (3D-print), DOGlove ($600) — cost dropped 10× vs. Shadow Hand ($100K). Dex research decouples from Shadow-Hand lock-in.
6. **Tactile becomes a track, not a footnote.** IROS 2025 named it; Meta FAIR's Tactile Beyond Pixels (1M interactions); Tactile-VLA, VLA-Touch, TaF-VLA, OmniVTLA form a dedicated cluster.
7. **VLAs arrive — but RL stays the dex core.** Every dex-capable generalist VLA (DexVLA, UniHM, WholeBodyVLA, π0.5, RFS, π*0.6) uses RL internally. Tabletop got absorbed by BC/VLA; dex did not.
8. **Humanoid dex goes industrial.** Figure, 1X, Tesla, Apptronik, Unitree ship bimanual humanoid dex at OEM scale. Academic dex now targets "what runs on Optimus / NEO / Apollo?"

**ICRA 2026 additions (the three trends the venue made explicit):**

9. **Cross-embodiment grasp generation is the one genuinely-converging foundation-model axis** — ICRA 2026's CEDex, MachaGrasp, T(R,O)-Grasp and bimanual UltraDexGrasp align robot kinematics to human-like contact and synthesize at the 10–20M-grasp scale across multiple hands. Note the scope: this consolidates *grasp synthesis*, not closed-loop dexterous *policy*.
10. **Smart-glasses / wearable human-video is the dominant new dex-data route.** ICRA 2026's AINA (Aria Gen 2 "smart lenses"), DemoBot (single RGB-D human video → bimanual skills) and DemoDiffusion lift raw human video toward 4D, displacing teleop rigs as the multi-finger data engine — the venue's clearest scaling signature (extends Family F, §10).
11. **Force-without-a-sensor — tactile/force becomes a learned representation.** [[FD-VLA|ICRA-2026-FD-VLA]] distills a force token (reportedly beating real F/T readings) and **SaTA** anchors tactile features to the hand frame for sub-mm USB-C mating (+30% over visuo-tactile baselines), while optical-tactile sim-to-real turned differentiable + physically-calibrated (DOT-Sim). Tactile is no longer just a hardware add-on. (Full ICRA insight: §4b.)

**ICML 2026 additions (the methods-venue signature):**

12. **Touch becomes language-conditioned and force-aware.** [[Tabero|ICML-2026-Tabero]] modulates grip force by linguistic adverb (−70% under "gently"), attacking the long-open language↔touch grounding gap (see [[Review-Tactile-VLA]] §5 #6); [[DECO|ICML-2026-DECO]] keeps sparse touch from being drowned by vision via a *decoupled* tactile adapter rather than a router. (Full ICML insight: §4c.)
13. **Cross-sensor tactile generalization splits into representation vs. policy.** ICML's [[CTSRL|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]] (sensor-agnostic *representations*) and the arXiv frontier's [[FTP-1|Review-FTP-1]] (a cross-sensor *foundation policy*) are the two faces of the year's push past one-sensor-per-policy lock-in — see [[Review-Tactile-VLA]].
14. **Dexterity gets a first-principles theory.** [[Joint-Space Empowerment|ICML-2026-Joint-Space-Empowerment-as-a-Theory]] frames coordination of overactuated hands as an information-theoretic *empowerment* objective — the rare 2026 dex paper that explains rather than benchmarks.

**ICLR 2026 additions (genuinely-new angles surfaced by the completeness pass):**

15. **The dex problem keeps fragmenting into new sub-tasks.** Three ICLR 2026 papers open angles the families above didn't have: **[[DexMove|ICLR-2026-DexMove]]** — *non-prehensile* dexterity (pushing/sliding/pivoting with multi-finger hands, not enclosure grasps); **[[House of Dextra|ICLR-2026-House-Of-Dextra]]** — *morphology-policy co-design* (design the hand and the policy jointly); and **[[DemoGrasp|ICLR-2026-DemoGrasp]]** — *single-demonstration* universal grasping. Meanwhile **[[D-REX|ICLR-2026-D-REX]]** (differentiable real-to-sim-to-real) and **[[OmniReset|ICLR-2026-Emergent-Dexterity]]** (emergent dexterity from diverse resets + large-scale RL, zero-shot real transfer) reinforce trend #2 — the sim-to-real frontier is learned correction and scale, not DR.

---

## 18. Open questions (post-2025)

1. **Arbitrary-object in-hand reorient under arbitrary adversarial disturbance** — DexterityGen + AnyRotate + RobustDexGrasp are converging but no single system handles the full benchmark yet.
2. **Long-horizon tool use with 5-finger hands.** Hammering, screwdriving, writing, typing — not yet systematically evaluated at VLA scale. TACO + DexterityGen are the closest.
3. **Generalist VLA matching specialist RL on dex.** RFS + RECAP show the residual-RL pattern; nobody has shipped a single generalist that beats task-specific RL on in-hand reorient.
4. **Cross-hand transfer.** Dex1B targets 3 hands (Shadow/Inspire/Ability); Grasp2Grasp (Schrödinger Bridge) handles morphology transfer at the grasp level. Full-policy cross-hand transfer is open.
5. **Bimanual-long-horizon under OOD objects.** Fabrica (CoRL 2025 Best Paper) does multi-part assembly; extending to open-world objects is the next step.
6. **Soft-object manipulation (cloth, rope, food) at dex level.** π0.5's laundry is parallel-jaw; dex-hand cloth is still open.
7. **Sim-to-real for tactile.** Tactile sensors have notoriously large sim-to-real gaps; the 2024+ tactile cluster mostly demos real-only or short-horizon sim-to-real.
8. **Real-time autonomy at humanoid scale.** Figure Helix-02's 4-minute dishwasher is the ceiling; scaling to 30 min / 1 h autonomous dex on a humanoid is the next frontier.

---

## 19. Reading path — where to start in 2024+

```mermaid
flowchart LR
  A[New to dex?] --> A1[Read DAPG + OpenAI Dactyl for foundations §21]
  A1 --> A2[Then HORA 2022 + Isaac Gym 2021<br/>for RL mechanics §21]
  A2 --> A3[Then this review §3 onward]
  B[Want production VLA context?] --> B1[Review-pi06 + Review-pi07<br/>+ Review-Fast-in-Slow]
  B1 --> B2[Then DexVLA / UniHM / RFS]
  C[Want the 2024+ frontier?] --> C1[Dex1B · DexterityGen · RobustDexGrasp]
  C1 --> C2[Then DextrAH-G/RGB · AnyRotate · DexNDM]
  C2 --> C3[Then tactile: Tactile-VLA · TaF-VLA · ViTaSCOPE]
  D[Building cheap hardware?] --> D1[LEAP v2 · ORCA · RUKA · DOGlove]
```

---

## 20. Sources

**2024+ foundation & frontier papers:**
- Dex1B — https://arxiv.org/abs/2506.17198
- DexterityGen — https://arxiv.org/abs/2502.04307
- Dexonomy — https://arxiv.org/abs/2504.18829
- DOGlove — https://arxiv.org/abs/2502.07730
- CordViP — https://arxiv.org/abs/2502.08449
- RUKA — https://arxiv.org/abs/2504.13165
- LEAP Hand v2 — https://v2.leaphand.com/
- ViTaSCOPE — https://arxiv.org/abs/2506.12239
- emg2tendon — https://arxiv.org/abs/2508.08269
- DextrAH-G — https://arxiv.org/abs/2407.02274
- DextrAH-RGB — https://arxiv.org/abs/2412.01791
- DemoStart — https://arxiv.org/abs/2409.06613
- AnyRotate — https://arxiv.org/abs/2405.07391
- Lessons from Learning to Spin Pens — https://arxiv.org/abs/2407.18902
- Lin et al. Humanoid sim-to-real — https://arxiv.org/abs/2502.20396
- RobustDexGrasp — https://arxiv.org/abs/2504.05287

**Bimanual:**
- Twisting Lids Off — https://arxiv.org/abs/2403.02338
- HATO — https://arxiv.org/abs/2404.16823
- Bunny-VisionPro — https://arxiv.org/abs/2407.03162
- DexMimicGen — https://arxiv.org/abs/2410.24185
- BiDex — https://arxiv.org/abs/2411.13677
- BiDexHD — https://arxiv.org/abs/2410.02477
- AsymDex — https://arxiv.org/abs/2411.13020
- OKAMI — https://arxiv.org/abs/2410.11792
- DexMan — https://arxiv.org/abs/2510.08475

**Foundation grasp & VLAs:**
- GraspVLA — https://arxiv.org/abs/2505.03233
- DexGraspVLA — https://arxiv.org/abs/2502.20900
- DexVLG — https://arxiv.org/abs/2507.02747
- FunGrasp — https://arxiv.org/abs/2411.16755
- Gemini Robotics — https://arxiv.org/abs/2503.20020

**Datasets:**
- OakInk2 — https://github.com/oakink/OakInk2
- GigaHands — https://arxiv.org/abs/2412.04244
- DexGraspNet 2.0 — https://arxiv.org/abs/2410.23004
- TACO — https://arxiv.org/abs/2401.08399
- Humanoid Everyday — https://arxiv.org/abs/2510.08807

**Compliant / soft hands:**
- ORCA Hand — https://arxiv.org/abs/2504.04259
- ADAPT Hand — https://arxiv.org/abs/2404.05262
- Soft Pen Spinning — https://arxiv.org/abs/2411.12734

**Teleop frameworks:**
- Open-TeleVision — https://arxiv.org/abs/2407.01512
- ACE teleop — https://arxiv.org/abs/2408.11805
- HOMIE — https://arxiv.org/abs/2502.13013
- TeleOpBench — https://arxiv.org/abs/2505.12748
- Open TeleDex — https://arxiv.org/abs/2510.14771

**Industry deployments:**
- Figure Helix — https://www.figure.ai
- Gemini Robotics blog — https://deepmind.google
- Physical Intelligence π-series — https://pi.website

---

## 21. Pre-2024 background (compressed)

For completeness, the arc that everything above builds on:

- **DAPG** (Rajeswaran et al., RSS 2018, [1709.10087](https://arxiv.org/abs/1709.10087)) — demos-accelerate-RL; canonical 24-DoF ADROIT benchmark
- **OpenAI Dactyl** (2018, [1808.00177](https://arxiv.org/abs/1808.00177)) — first real-robot cube reorient via PPO + massive DR
- **OpenAI Rubik** (Akkaya et al. 2019, [1910.07113](https://arxiv.org/abs/1910.07113)) — Automatic Domain Randomization; solved a real Rubik's cube
- **ROBEL / D'Claw** (Ahn, Zhu, Gupta, Levine, Kumar 2019, [1909.11639](https://arxiv.org/abs/1909.11639)) — $3.5K hardware + on-robot RL baselines
- **Isaac Gym** (Makoviychuk et al. NeurIPS D&B 2021, [2108.10470](https://arxiv.org/abs/2108.10470)) — **GPU-parallel physics** enabling every modern dex RL paper
- **DexPoint** (Qin et al. CoRL 2022, [2211.09423](https://arxiv.org/abs/2211.09423)) — point-cloud-conditioned dex RL
- **HORA** (Qi et al. CoRL 2022, [2210.04887](https://arxiv.org/abs/2210.04887)) — **rapid motor adaptation** for in-hand rotation; natural finger gaits emerge
- **Visual Dexterity** (Chen, Tippur, Agrawal et al. 2022, [2211.11744](https://arxiv.org/abs/2211.11744)) — arbitrary-rotation reorient of novel objects
- **DexArt** (Bao et al. CVPR 2023, [2305.05706](https://arxiv.org/abs/2305.05706)) — articulated-object dex benchmark
- **Rotating Without Seeing** (Qi et al. 2023, [2303.10880](https://arxiv.org/abs/2303.10880)) — vision-free tactile rotation
- **Dexterous Functional Grasping** (Agarwal et al. CoRL 2023, [2312.02975](https://arxiv.org/abs/2312.02975)) — eigengrasps + real tools
- **RoboHive** (Kumar et al. NeurIPS D&B 2023, [2310.06828](https://arxiv.org/abs/2310.06828)) — unified framework

**The 6-paper arc to understand the pre-2024 RL backbone:** Dactyl 2018 → Rubik 2019 → Isaac Gym 2021 → HORA 2022 → DexPoint 2022 → Visual Dexterity 2022.

---

## 22. Related wiki pages

- **Dex papers with full summary:** [[DexNDM|ICLR-2026-DexNDM]] · [[UniHM|ICLR-2026-UniHM]] · [[RFS|ICLR-2026-RFS]] · [[DexUMI|CoRL-2025-DexUMI]] · [[ClutterDexGrasp|CoRL-2025-ClutterDexGrasp]] · [[DexVLA|CoRL-2025-DexVLA]]
- **ICLR 2026 dex (completeness pass):** [[DemoGrasp|ICLR-2026-DemoGrasp]] · [[DexMove|ICLR-2026-DexMove]] · [[D-REX|ICLR-2026-D-REX]] · [[OmniReset|ICLR-2026-Emergent-Dexterity]] · [[House of Dextra|ICLR-2026-House-Of-Dextra]]
- **ICML 2026 dex/tactile:** [[DexMachina|ICML-2026-DexMachina]] · [[DECO|ICML-2026-DECO]] · [[Tabero|ICML-2026-Tabero]] · [[CTSRL|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]] · [[EgoTactile|ICML-2026-EgoTactile]] · [[Joint-Space Empowerment|ICML-2026-Joint-Space-Empowerment-as-a-Theory]]
- **Per-paper in-depth reviews:** [[Review-pi06]] · [[Review-pi07]] · [[Review-Fast-in-Slow]] · [[Review-VLM4VLA]]
- **Methodology companions:** [[RL for VLA|RL]] · [[VLA Architectures|Review-VLA-Architecture]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[VLM↔Action Connection|Review-VLM-Action-Connection]]

---

## 🗓 State of the Field *(updated Aug 2026)*

> **Verdict:** RL still owns in-hand skills, but the IL side changed paradigm — contact moved from *observation* to *prediction*; cross-embodiment reached hands; precision insertion remains everyone's failure case.

### 📈 Trend

Three fronts at RSS 2026: (1) **sim-to-real RL cluster** — reactive catching, monocular in-hand reorientation via 3DGS (ViserDex), zero-shot tool use (SimToolReal), extrinsic dexterity in clutter; (2) **predictive-contact IL** — [[ViTacFormer|RSS-2026-ViTacFormer]] forecasts future tactile signals (+50%; 11-stage / 2.5-min record on an anthropomorphic hand), [[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]] predicts coupled state+tactile trajectories mapped to compliance targets — the policy commands *contacts*, not poses; (3) **cross-embodiment hands** — [[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]] (85% zero-shot unseen hands), [[One-Hand|RSS-2026-One-Hand]] (81.9%) — see [[Review-Cross-Embodiment]].

### ⚖️ Approaches & trade-offs

| Approach | Pros | Cons | 2026 exemplars |
|---|---|---|---|
| Sim-to-real RL | Reactive, superhuman-speed skills | Per-skill engineering; tactile sim gap (HydroShear patching shear) | Catching, ViserDex, SimToolReal |
| Visuo-tactile IL + predictive contact | Task breadth, long horizon | Teleop rig cost; hand fragility | ViTacFormer, CGP |
| Dexterous VLAs | Language-conditioned generality | Trails specialists on success | Dexora-class |
| Human-video-derived dexterity | Cheap data | Finger-level embodiment gap | DexImit, SoftAct, TactAlign; [[DexMachina\|ICML-2026-DexMachina]] (functional retargeting via decaying virtual-object controllers); [[EgoTactile\|ICML-2026-EgoTactile]] (grasp *pressure* from egocentric video) |
| Force-aware & sensor-agnostic tactile (ICML 2026) | Gentleness as a first-class objective; transfer across sensors | Young | [[Tabero\|ICML-2026-Tabero]] (decoupled force-position VTLA, **−70% grip force** under "gentle" instructions); [[DECO\|ICML-2026-DECO]] (+21%, plug-in tactile adapter + 50 h DECO-50 dataset); [[CTSRL\|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]] (unseen-sensor generalization) |

### ⚠️ Limitations & open problems

- **No dexterous foundation model exists** — everything is skill- or suite-scoped.
- Precision insertion is the shared failure case (Ψ₀ 2/10 disc; RSS ARX study 0/10 screws).
- Autonomy measured in minutes; hand hardware reliability, not learning, often binds.

← Back to [[Home]]
