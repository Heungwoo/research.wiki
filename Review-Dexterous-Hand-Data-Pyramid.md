# In-Depth Review — The Data Pyramid for Humanoid 5-Finger Dexterous Hands

> **Goal:** classify the data-acquisition/generation methods 2024–2026 papers & companies propose for training policies on a **humanoid five-finger dexterous hand**, as a **data pyramid** (broad-abundant-far-from-hardware base → scarce-high-fidelity-on-hardware tip).
> **Two hand-specific axes cut across every tier:** the **retargeting gap** (human 5-finger → robot 5-finger) and **force/tactile** (the signal lost first as you descend). Companions: [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[Tactile VLA|Review-Tactile-VLA]] · [[Cross-Embodiment|Review-Cross-Embodiment]].

---

## 1. The pyramid

```mermaid
flowchart TB
  L6["L6 · Target-hand teleop / real demos<br/>scarce · gold-standard · on-hardware"]
  L5["L5 · Simulation / synthetic grasp<br/>billion-scale · physics-labeled (force in sim)"]
  L4["L4 · Retargeting (human → robot 5-finger)<br/>the load-bearing bridge"]
  L3["L3 · Wearable glove / exoskeleton<br/>action-aligned finger kinematics + contact"]
  L2["L2 · Egocentric instrumented dex datasets<br/>dense hand-pose (+ some pressure)"]
  L1["L1 · Web / internet human-hand video<br/>unbounded · no action/force labels"]
  L6 --- L5 --- L4 --- L3 --- L2 --- L1
  T["cross-cut · TACTILE / FORCE (inject at L3/L5/L6)"] -.-> L4
```

Quantity grows downward; fidelity to the actual 5-finger hardware grows upward. The 2026 shift (see §5) is that the pyramid is **inverting** — human video (base) is becoming the *primary* data, with teleop reserved for the scarce tip.

---

## 2. Data types — description, pros, cons

| Tier | What it is | Pros | Cons (hand-specific) |
|---|---|---|---|
| **L1 Web/internet human video** | uninstrumented RGB human hands (web, YouTube, ego) | unbounded scale; rich contact & object-interaction priors; ~free | **no action or force labels**; morphology & retargeting gap; viewpoint/occlusion noise |
| **L2 Egocentric instrumented dex** | Vision-Pro / MoCap hand-pose, sometimes pressure | dense, curated hand-pose labels; some tactile | capture cost; still a *human* hand; task coverage bounded |
| **L3 Wearable glove / exoskeleton** | sensorized glove/exo captures finger kinematics + contact | **action-aligned**; natural grip diversity; captures contact; no robot needed | glove→robot-hand retarget loss; some contact cues (palm/compliance) lost; device-dependent |
| **L4 Retargeting (bridge)** | map human hand → robot 5-finger DoF | turns *all* human data (L1–L3) into robot-hand data; force-aware variants preserve contact | **fidelity is the ceiling**; kinematic-only retargeting drops force; calibration burden |
| **L5 Simulation / synthetic grasp** | physics-generated grasps/trajectories at billion scale | unbounded; **physics-labeled (force available)**; safe; morphology-swappable | sim-to-real **contact/force gap**; grasp-centric (not full manipulation); asset/scene coverage |
| **L6 Target-hand teleop / real** | teleop or autonomous demos on the *actual* hand | exact embodiment; real dynamics & contact — **gold standard** | most expensive; lowest volume; operator burden |
| **cross-cut: Tactile / force** | fingertip/skin tactile + 6-axis F/T | the signal contact-rich dex actually needs; enables force control | sensor-specific; nearly absent in L1–L2; cross-sensor generalization gap |

---

## 3. ⭐ One-table summary — which data each approach uses

**Marks now reflect *training necessity*, with eval-only shown separately (per request):**
**●** required for training · **○** auxiliary (used in training, optional) · **△** *eval / deploy only — **not** training* · blank = not used.
The last column answers directly: **is target-hand teleop/robot data used for *fine-tuning* (training)?** — **Yes** (+ volume) · **eval-only** · **No** (trained without robot teleop).

| Approach (paper / company) | L1 web-vid | L2 ego | L3 wearable | L4 retarget | L5 sim | L6 target-hand | Tac | **Teleop → fine-tune?** |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|---|
| **[[EgoScale\|CVPR-2026-EgoScale]]** (NVIDIA/Berkeley/UMD, 20,854 h) | ● | ● |  | ● |  | ● |  | **Yes** — human-robot *play* mid-training |
| **[[DYNA-2\|Review-Dyna2]]** (Dyna, ~1M h, *vendor*) | ● |  |  | ● |  | ● |  | **Yes** — 13 min–hours |
| **[[UniDex\|CVPR-2026-UniDex]]** (8 dex hands, 10M frames) | ● | ● |  | ● |  | ● |  | **Yes** |
| **[[Being-H0/H0.7\|Review-Being-H07]]** (PKU, 200k h + 15k robot) | ● |  |  | ● |  | ● |  | **Yes** — 15k h robot |
| 🆕 **GR-Dexter** (ByteDance Seed, [2512.24210](https://arxiv.org/abs/2512.24210), Jan'26) | ● | ● |  |  |  | ● |  | **Yes** — ~20 h/task (trains VLM + action DiT) |
| 🆕 **[[Genesis GENE-26.5\|Review-Genesis-GENE]]** (Genesis AI, May'26, *vendor*) | ● |  | ● |  | ● | ● | ● | **Yes** — **< 1 h** robot fine-tune |
| **[[RLDX-1\|Review-RLDX-1]]** (RLWRLD, *vendor*) | ○ |  | ● | ● | ● | ● | ○ | **Yes** — small teleop set |
| **[[π0.5\|CoRL-2025-pi05]] / [[π0.7\|PI-pi07]]** (PI) | ○ |  |  |  |  | ● |  | **Yes** — multi-robot teleop |
| **[[T-Rex\|Review-T-Rex]]** ([2606.17055](https://arxiv.org/abs/2606.17055), tactile-reactive) |  |  |  |  |  | ● | ● | **Yes** — 100 h teleop |
| **MANUS / Open-TeleVision / ByteDexter** (teleop) |  |  | ● | ● |  | ● |  | **Yes** — teleop *is* the data |
| **Shared-Autonomy VR+HandVLA** ([2511.00139](https://arxiv.org/abs/2511.00139)) |  |  | ● | ○ |  | ● |  | **Yes** — teleop collects training data |
| 🆕 **Dexterous Point Policy** (KAIST, [2606.10614](https://arxiv.org/abs/2606.10614)) | ● |  |  | ○ |  | △ |  | **eval-only** — 75% vs VLA 1% |
| **[[DO AS I DO\|Review-DoAsIDo]]** (Berkeley/NYU, 4D retarget) | ● |  |  | ● | ○ | △ |  | **eval-only** |
| **VideoManip / RGB-video** ([2602.09013](https://arxiv.org/abs/2602.09013)) | ● |  |  | ● |  | △ |  | **eval-only** |
| **[[DexUMI\|CoRL-2025-DexUMI]]** (sensorized glove) |  |  | ● | ● |  | △ | ○ | **No** — glove-trained; robot = deploy |
| **[[YUBI\|Review-YUBI]]** (AIST, handheld, no-retarget) |  |  | ● |  |  | △ |  | **No** — handheld data = training |
| **[[DexEXO\|Review-DexEXO]]** (UCLA, wearable exo) |  |  | ● | ○ |  | △ |  | **No** — exo-trained; robot = deploy |
| **[[AnyDexRT\|Review-AnyDexRT]]** (SJTU, calib-free retarget) |  |  |  | ● |  | △ |  | **eval-only** — downstream training untested |
| **Dex1B / SynGrasp-1B / GraspVLA** (billion synth) |  |  |  | ○ | ● |  |  | **No** — sim-trained |
| **[[DexGrasp-Zero\|RSS-2026-DexGrasp-Zero]]** (morphology-aligned) |  |  |  | ○ | ● |  |  | **No** — sim-trained |
| **[[DexNDM\|ICLR-2026-DexNDM]]** / RobustDexGrasp (sim2real RL) |  |  |  |  | ● | △ | ○ | **No** — sim-trained; real = deploy |
| **[[One-Hand\|RSS-2026-One-Hand]]** (cross-hand canonicalize) |  |  |  | ● | ○ |  |  | **No** — retarget/sim; robot = eval |

*Reading it (training-centric):* the corrected column shows the real split — **foundation & production models still fine-tune on a small target-hand teleop tip** (● L6 + "Yes"), while **device-free-video and capture-interface methods use the robot only for eval/deploy** (△, "eval-only"/"No"). So the pyramid **shrinks the teleop tip toward ~1 hour — it does not remove it** from training in the SOTA stacks.

### 3b. Recent additions (last ~3 months) & the teleop-for-fine-tuning verdict

- 🆕 **[[Genesis AI — GENE-26.5|Review-Genesis-GENE]]** (May 2026, Paris + San Carlos; Zhou Xian; *vendor claims*). A glove-first **data engine**: a tactile-e-skin glove giving a **1:1:1 mapping glove ↔ human hand ↔ robot hand** (claimed **100× cheaper**, **5× more data-efficient** than teleop). Pretrained on **glove demos + egocentric + internet video + simulation**, then **most tasks need < 1 h of task-specific robot data for fine-tuning**. → teleop/robot data is a *fine-tuning* requirement, minimized to **< 1 h**.
- 🆕 **GR-Dexter** (ByteDance Seed, Jan 2026). Explicit three-source pyramid — web VL + cross-embodiment real-robot (Fourier ActionNet ~140 h, OpenLoong 100k+, RoboMIND 107k) + **800 h human trajectories**. **~20 h/task bimanual teleop** (Meta Quest + MANUS) is used to **train both the VLM backbone and the action DiT** (21-DoF ByteDexter V2). → teleop = **training**, not eval.
- **EgoScale** (NVIDIA/Berkeley/UMD). 20,854 h human-video pretrain + a **mid-training stage on aligned human-robot *play*** (robot data used for **training**; +54% over no-pretrain; 22-DoF hand).
- 🆕 **Dexterous Point Policy** (KAIST, Jun 2026). The counter-example: trains **only on human-video keypoints, no robot data**; the robot appears **only at eval** (**75% vs a VLA baseline's 1%**) — the "zero-teleop-training" frontier.

**Verdict on "is teleop used for fine-tuning?"** — **Yes, in every SOTA foundation stack**, but as a *small fine-tuning tip*: **Genesis < 1 h · DYNA-2 minutes–hours · GR-Dexter ~20 h/task · RLDX-1 small · EgoScale human-robot play · T-Rex 100 h**. Only **device-free-video** (Dexterous Point Policy, DO AS I DO) and **pure capture-interface** (DexUMI/YUBI/DexEXO) methods keep robot data **out of training** (eval/deploy only). The 2026 achievement is **collapsing the teleop fine-tuning tip toward ~1 hour**, not eliminating it.

### 3c. Industry data strategies — humanoid companies (2026)

Hardware-first humanoid makers are **teleop/fleet-first**: their data engine is *real-robot* demonstrations at scale — the near-inverse of the research pyramid's human-video base. (All figures are **vendor specs/claims**.)

| Company (dexterous hand) | Primary data engine | Main tiers | Teleop → fine-tune? | Tac |
|---|---|:--:|---|:--:|
| **Figure** (Figure 03 · Helix 02) | **Fleet + deployment data** — 10 Gbps mmWave offload → fleet-wide training; palm cams + **3 g-sensitive fingertip tactile** in-policy; BMW Spartanburg line | L6 (fleet) + sim | **Yes** — fleet data *is* the training set | ● |
| **Tesla** (Optimus Gen 3 · **22-DoF**, tendon, 25 actuators) | Teleop (data-collection center + mocap) + **factory real-world data** (Q2–Q3'26 deploy) + sim | L6 + L5 (+ first-person video) | **Yes** | (adding) |
| **AgiBot / Zhiyuan** (GO-1 · modular 6-DoF dex) | **AgiBot World**: **>1M free-form teleop trajectories**, 100 robots, 4,000 m² facility, 3,000+ objects; GO-1 latent-action ([2503.06669](https://arxiv.org/abs/2503.06669)) | L6 (massive teleop) | **Yes** | ○ (visuo-tactile optional) |
| **Unitree** (G1/H1 · Dex3-1 3-finger / Dex5) | Open teleop kits + open full-body dataset ([[Humanoid Everyday\|Review-Dexterous-Manipulation]] [2510.08807](https://arxiv.org/abs/2510.08807), G1 Dex3-1) | L6 | **Yes** | — |
| **Fourier** (GR-1 / GR-2) | **ActionNet** ~140 h teleop dataset (feeds GR-Dexter, §3b) | L6 | **Yes** | — |
| **Genesis AI** ([[GENE-26.5\|Review-Genesis-GENE]]) | Glove-first 1:1:1 + ego/internet video + sim | L3+L1+L5+L6 | **Yes — < 1 h** | ● |
| **Dyna** ([[DYNA-2\|Review-Dyna2]]) · **RLWRLD** ([[RLDX-1\|Review-RLDX-1]]) | Human-video WAM / bare-hand + retarget + synthetic | L1(+L3/L5)+L6 | **Yes — min–hrs / small** | ○ |

**The industry split.** **Incumbents (Figure, Tesla, AgiBot, Unitree, Fourier) are teleop/fleet-first** — they scale L6 by *industrializing collection* (Figure's fleet mmWave offload, AgiBot's 4,000 m² facility, Tesla's factory floor); **newcomers (Genesis, Dyna, RLWRLD) are video/glove-first** — they *shrink L6* to a sub-hour tip. Both converge on the same goal — **make on-hand data cheaper** — one by industrializing teleop, the other by replacing it with human video/glove. Note the geography: **Chinese makers dominate the *open* large-scale teleop datasets** (AgiBot World >1M, Unitree open full-body), while **US labs (Figure, Tesla) keep fleet data proprietary**.

---

## 4. The two load-bearing bridges (why the base doesn't reach the hand for free)

- **L4 retargeting is the bottleneck.** The abundant L1–L3 data only pays off if human→robot-hand mapping is faithful. 2026's move is **dynamics/force-aware** and **calibration-free** retargeting: [[DexMachina\|ICML-2026-DexMachina]] (decaying virtual-controller curriculum), [[Functional Force-Aware Retargeting\|RSS-2026-Functional-Force-Aware-Retargeting-from-Virtual]], [[DO AS I DO|Review-DoAsIDo]] (4D hand-object dynamics, 25%→71–81%), [[AnyDexRT|Review-AnyDexRT]] (few-shot, calibration-free). Kinematic-only retargeting drops force and fails on contact-rich 5-finger tasks.
- **Tactile/force is lost going down.** L1–L2 have almost none, so contact-rich skills need force re-injected at L3 (glove contact), L5 (sim force), or L6 (real) — via [[DECO\|ICML-2026-DECO]] (plug-in tactile adapter), [[EgoTactile\|ICML-2026-EgoTactile]] (pressure from video), T-Rex (tactile-reactive), and cross-sensor [[CTSRL\|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]].

---

## 5. Current most-common method (2026)

The **dominant production recipe** for a humanoid 5-finger hand today is:

> **Teleoperation (MANUS glove / VR / exoskeleton) → retargeting → on-hand demos (L3 + L4 + L6)**, pretrained/augmented with **simulation + synthetic grasps (L5)**.

- **The industry splits two ways (§3c):** hardware **incumbents** (Figure fleet-offload, Tesla factory data, AgiBot's 4,000 m² facility + >1M-trajectory AgiBot World, Unitree/Fourier open teleop datasets) are **teleop/fleet-first**; software **newcomers** (Genesis glove-1:1:1, Dyna/RLWRLD human-video) shrink L6 to a **sub-hour tip**. Chinese makers lead the *open* large-scale teleop datasets; US labs keep fleet data proprietary.
- ICRA-2026 vendors (MANUS, TESOLLO, ByteDexter 20-DoF) center **glove-based dexterous teleop + software retargeting**.
- **Shared autonomy** is the emerging cost-cutter: a human drives the *arm* (macro) via VR while an autonomous hand-VLA handles *fine finger control* (micro) — [2511.00139](https://arxiv.org/abs/2511.00139) — reducing operator burden that pure teleop can't scale past.
- **Sim** remains the safe, force-labeled bulk (Dex1B, DexGrasp-Zero, sim-to-real RL like DexNDM/RobustDexGrasp).
- **Teleop's role is now a *fine-tuning tip*, not the whole dataset (§3b).** The SOTA stacks pretrain on video/glove/sim, then fine-tune on a small on-hand teleop set — **Genesis GENE-26.5 < 1 h**, **GR-Dexter ~20 h/task**, DYNA-2 minutes–hours, T-Rex 100 h. Glove-first engines (Genesis's 1:1:1 tactile glove) push the "teleop replacement" further while still keeping a sub-hour fine-tune.

In short: **teleop is still the quality anchor — but shrunk to a ≤1-hour fine-tuning tip; sim is the safe bulk; human video / glove is the new frontier base.**

---

## 6. Future directions (insight)

1. **The pyramid inverts — human-video scaling laws become the base.** [[EgoScale\|CVPR-2026-EgoScale]] shows dexterous performance scales **log-linearly (R²=0.9983)** with human-video hours; [[DYNA-2\|Review-Dyna2]] pushes to ~1M h; [[UniDex\|CVPR-2026-UniDex]] spans 8 hands. Teleop retreats to the scarce high-fidelity tip.
2. **Device-free RGB video** drops the glove: VideoManip / [[DO AS I DO|Review-DoAsIDo]] reconstruct 4D hand-object dynamics from ordinary video — the cheapest possible L1→L4 path.
3. **Calibration-free, operator-agnostic retargeting** makes L4 universal: [[AnyDexRT|Review-AnyDexRT]] (few-shot), [[DexEXO|Review-DexEXO]] / [[YUBI|Review-YUBI]] (wearability-first / no-retarget interfaces). If L4 becomes cheap and faithful, the whole base transfers.
4. **Tactile/force as a first-class tier**, plus **cross-sensor foundations** ([[T-Rex|Review-T-Rex]], CTSRL, EgoTactile pressure-from-video) — recovering the signal the human-video base can't carry.
5. **Cross-hand / morphology co-design** — one pyramid, many hands: [[House of Dextra\|ICLR-2026-House-Of-Dextra]] (co-optimize morphology + policy), [[One-Hand\|RSS-2026-One-Hand]] (canonical URDF), UniDex's 8-hand suite.
6. **Unified foundation + a shrinking teleop tip** — full-stack engines consume every tier and drive the on-hand fine-tune toward ~1 hour: **Genesis GENE-26.5** (glove-first + < 1 h robot FT), **GR-Dexter** (three-source pyramid, ~20 h/task), **RLDX-1**, plus the WAM/MoT convergence ([[DYNA-2\|Review-Dyna2]], [[Motus\|Review-MOTUS]], Being-H0) trained across L1→L6 with one checkpoint; see [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]].
7. **The "zero-teleop-training" frontier** — device-free-video methods that keep robot data out of training entirely (Dexterous Point Policy [2606.10614](https://arxiv.org/abs/2606.10614)-style keypoints, [[DO AS I DO|Review-DoAsIDo]]) — robot used only for eval. Whether these can match the sub-hour-fine-tune stacks is the open contest.

**The through-line:** whoever makes **retargeting (L4)** faithful-and-cheap and **tactile (cross-cut)** scalable will convert the abundant human-video/glove base into real 5-finger skill with a **≤1-hour teleop tip** — those two bridges (plus the shrinking tip), not raw data volume, are the 2026–27 battleground.

---

## 7. Links

- **Companion reviews:** [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[Tactile VLA|Review-Tactile-VLA]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[Single-Checkpoint Multi-Robot|Review-Single-Checkpoint-Multi-Robot]]
- **Key data papers:** [[EgoScale|CVPR-2026-EgoScale]] · [[UniDex|CVPR-2026-UniDex]] · [[EgoDex|ICLR-2026-EgoDex]] · [[DexUMI|CoRL-2025-DexUMI]] · [[DexMachina|ICML-2026-DexMachina]] · [[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]] · [[DexNDM|ICLR-2026-DexNDM]] · [[Being-H0|ICLR-2026-Human-Video-Pretraining]]
- **Retargeting deep-dives:** [[DO AS I DO|Review-DoAsIDo]] ([2606.19333](https://arxiv.org/abs/2606.19333)) · [[AnyDexRT|Review-AnyDexRT]] ([2607.08341](https://arxiv.org/abs/2607.08341))
- **Capture-interface deep-dives:** [[YUBI|Review-YUBI]] ([2606.10244](https://arxiv.org/abs/2606.10244)) · [[DexEXO|Review-DexEXO]] ([2603.17323](https://arxiv.org/abs/2603.17323))
- **Tactile / industry deep-dives:** [[T-Rex|Review-T-Rex]] ([2606.17055](https://arxiv.org/abs/2606.17055)) · [[RLDX-1|Review-RLDX-1]] ([RLWRLD](https://www.rlwrld.ai/en/rldx-1))
- **Industry deep-dive:** [[Genesis GENE-26.5|Review-Genesis-GENE]] (Genesis AI, *vendor*)
- **Humanoid-company data engines (§3c):** [Figure 03](https://www.figure.ai/news/introducing-figure-03) · [Tesla Optimus Gen-3 hand](https://cybernews.com/entertainment/optimus-new-hand-upgrade/) · AgiBot World ([2503.06669](https://arxiv.org/abs/2503.06669)) · Unitree Humanoid Everyday ([2510.08807](https://arxiv.org/abs/2510.08807))
- **Recent additions (no page yet):** GR-Dexter (ByteDance, [2512.24210](https://arxiv.org/abs/2512.24210)) · Dexterous Point Policy (KAIST, [2606.10614](https://arxiv.org/abs/2606.10614)) · Shared-Autonomy ([2511.00139](https://arxiv.org/abs/2511.00139))

← Back to [[Reviews]] · [[Home]]
