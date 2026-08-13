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

**● = core data source · ○ = auxiliary / eval · blank = not used.**

| Approach (paper / company) | L1 web-video | L2 ego-dataset | L3 wearable | L4 retarget | L5 sim/synth | L6 target teleop | Tactile |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **[[EgoScale\|CVPR-2026-EgoScale]]** (NVIDIA, 20,854 h, scaling law) | ● | ● |  | ● |  | ○ |  |
| **[[DYNA-2\|Review-Dyna2]]** (Dyna, ~1M h, *vendor*) | ● |  |  | ● |  | ○ |  |
| **[[UniDex\|CVPR-2026-UniDex]]** (8 dex hands, 10M frames) | ● | ● |  | ● |  | ● |  |
| **[[Being-H0/H0.7\|Review-Being-H07]]** (200k h human + 15k robot) | ● |  |  | ● |  | ○ |  |
| **[[DO AS I DO\|Review-DoAsIDo]]** ([2606.19333](https://arxiv.org/abs/2606.19333), 4D retarget) | ● |  |  | ● | ○ | ○ |  |
| **VideoManip / RGB-video** ([2602.09013](https://arxiv.org/abs/2602.09013)) | ● |  |  | ● |  | ○ |  |
| **[[DexUMI\|CoRL-2025-DexUMI]]** (sensorized glove) |  |  | ● | ● |  |  | ○ |
| **[[YUBI\|Review-YUBI]]** ([2606.10244](https://arxiv.org/abs/2606.10244), 2-finger, no-retarget) |  |  | ● |  |  | ○ |  |
| **[[DexEXO\|Review-DexEXO]]** ([2603.17323](https://arxiv.org/abs/2603.17323), wearable exo) |  |  | ● | ○ |  |  |  |
| **[[AnyDexRT\|Review-AnyDexRT]]** ([2607.08341](https://arxiv.org/abs/2607.08341), calib-free) |  |  |  | ● |  |  |  |
| **Dex1B / SynGrasp-1B / GraspVLA** (billion synth) |  |  |  | ○ | ● |  |  |
| **[[DexGrasp-Zero\|RSS-2026-DexGrasp-Zero]]** (morphology-aligned) |  |  |  | ○ | ● |  |  |
| **[[DexNDM\|ICLR-2026-DexNDM]]** / RobustDexGrasp (sim2real RL) |  |  |  |  | ● | ● | ○ |
| **Shared-Autonomy VR+HandVLA** ([2511.00139](https://arxiv.org/abs/2511.00139)) |  |  | ● | ○ |  | ● |  |
| **MANUS / Open-TeleVision / ByteDexter** (teleop) |  |  | ● | ● |  | ● |  |
| **[[RLDX-1\|Review-RLDX-1]]** ([RLWRLD](https://www.rlwrld.ai/en/rldx-1), *industry*) | ○ |  | ● | ● | ● | ● | ○ |
| **[[π0.5\|CoRL-2025-pi05]] / [[π0.7\|PI-pi07]]** (generalist) | ○ |  |  |  |  | ● |  |
| **[[T-Rex\|Review-T-Rex]]** ([2606.17055](https://arxiv.org/abs/2606.17055), tactile-reactive) |  |  |  |  |  | ● | ● |
| **[[One-Hand\|RSS-2026-One-Hand]]** (cross-hand canonicalize) |  |  |  | ● | ○ |  |  |

*Reading the columns:* human-video (L1) and retargeting (L4) are the most-shared columns — the field's center of gravity — while target-hand teleop (L6) remains the near-universal *quality anchor*. Tactile is still sparse (only the tactile-first works fill it).

---

## 4. The two load-bearing bridges (why the base doesn't reach the hand for free)

- **L4 retargeting is the bottleneck.** The abundant L1–L3 data only pays off if human→robot-hand mapping is faithful. 2026's move is **dynamics/force-aware** and **calibration-free** retargeting: [[DexMachina\|ICML-2026-DexMachina]] (decaying virtual-controller curriculum), [[Functional Force-Aware Retargeting\|RSS-2026-Functional-Force-Aware-Retargeting-from-Virtual]], [[DO AS I DO|Review-DoAsIDo]] (4D hand-object dynamics, 25%→71–81%), [[AnyDexRT|Review-AnyDexRT]] (few-shot, calibration-free). Kinematic-only retargeting drops force and fails on contact-rich 5-finger tasks.
- **Tactile/force is lost going down.** L1–L2 have almost none, so contact-rich skills need force re-injected at L3 (glove contact), L5 (sim force), or L6 (real) — via [[DECO\|ICML-2026-DECO]] (plug-in tactile adapter), [[EgoTactile\|ICML-2026-EgoTactile]] (pressure from video), T-Rex (tactile-reactive), and cross-sensor [[CTSRL\|ICML-2026-Cross-Tactile-Sensor-Representation-Learning]].

---

## 5. Current most-common method (2026)

The **dominant production recipe** for a humanoid 5-finger hand today is:

> **Teleoperation (MANUS glove / VR / exoskeleton) → retargeting → on-hand demos (L3 + L4 + L6)**, pretrained/augmented with **simulation + synthetic grasps (L5)**.

- Most humanoid programs (Figure, Tesla Optimus, 1X, Unitree; and PI/GR00T-class generalists) lean **teleop + sim**; ICRA-2026 vendors (MANUS, TESOLLO, ByteDexter 20-DoF) center **glove-based dexterous teleop + software retargeting**.
- **Shared autonomy** is the emerging cost-cutter: a human drives the *arm* (macro) via VR while an autonomous hand-VLA handles *fine finger control* (micro) — [2511.00139](https://arxiv.org/abs/2511.00139) — reducing operator burden that pure teleop can't scale past.
- **Sim** remains the safe, force-labeled bulk (Dex1B, DexGrasp-Zero, sim-to-real RL like DexNDM/RobustDexGrasp).

In short: **teleop is still the quality anchor; sim is the safe bulk; human video is the new frontier base.**

---

## 6. Future directions (insight)

1. **The pyramid inverts — human-video scaling laws become the base.** [[EgoScale\|CVPR-2026-EgoScale]] shows dexterous performance scales **log-linearly (R²=0.9983)** with human-video hours; [[DYNA-2\|Review-Dyna2]] pushes to ~1M h; [[UniDex\|CVPR-2026-UniDex]] spans 8 hands. Teleop retreats to the scarce high-fidelity tip.
2. **Device-free RGB video** drops the glove: VideoManip / [[DO AS I DO|Review-DoAsIDo]] reconstruct 4D hand-object dynamics from ordinary video — the cheapest possible L1→L4 path.
3. **Calibration-free, operator-agnostic retargeting** makes L4 universal: [[AnyDexRT|Review-AnyDexRT]] (few-shot), [[DexEXO|Review-DexEXO]] / [[YUBI|Review-YUBI]] (wearability-first / no-retarget interfaces). If L4 becomes cheap and faithful, the whole base transfers.
4. **Tactile/force as a first-class tier**, plus **cross-sensor foundations** ([[T-Rex|Review-T-Rex]], CTSRL, EgoTactile pressure-from-video) — recovering the signal the human-video base can't carry.
5. **Cross-hand / morphology co-design** — one pyramid, many hands: [[House of Dextra\|ICLR-2026-House-Of-Dextra]] (co-optimize morphology + policy), [[One-Hand\|RSS-2026-One-Hand]] (canonical URDF), UniDex's 8-hand suite.
6. **Unified foundation that consumes every tier at once** — the WAM/MoT convergence ([[DYNA-2\|Review-Dyna2]], [[Motus\|Review-MOTUS]], Being-H0) trained across L1→L6 with a single checkpoint; see [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]].

**The through-line:** whoever makes **retargeting (L4)** faithful-and-cheap and **tactile (cross-cut)** scalable will convert the abundant human-video base into real 5-finger skill — those two bridges, not raw data volume, are the 2026–27 battleground.

---

## 7. Links

- **Companion reviews:** [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[Tactile VLA|Review-Tactile-VLA]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[Single-Checkpoint Multi-Robot|Review-Single-Checkpoint-Multi-Robot]]
- **Key data papers:** [[EgoScale|CVPR-2026-EgoScale]] · [[UniDex|CVPR-2026-UniDex]] · [[EgoDex|ICLR-2026-EgoDex]] · [[DexUMI|CoRL-2025-DexUMI]] · [[DexMachina|ICML-2026-DexMachina]] · [[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]] · [[DexNDM|ICLR-2026-DexNDM]] · [[Being-H0|ICLR-2026-Human-Video-Pretraining]]
- **Retargeting deep-dives:** [[DO AS I DO|Review-DoAsIDo]] ([2606.19333](https://arxiv.org/abs/2606.19333)) · [[AnyDexRT|Review-AnyDexRT]] ([2607.08341](https://arxiv.org/abs/2607.08341))
- **Capture-interface deep-dives:** [[YUBI|Review-YUBI]] ([2606.10244](https://arxiv.org/abs/2606.10244)) · [[DexEXO|Review-DexEXO]] ([2603.17323](https://arxiv.org/abs/2603.17323))
- **Tactile / industry deep-dives:** [[T-Rex|Review-T-Rex]] ([2606.17055](https://arxiv.org/abs/2606.17055)) · [[RLDX-1|Review-RLDX-1]] ([RLWRLD](https://www.rlwrld.ai/en/rldx-1))
- **New (no page yet):** Shared-Autonomy ([2511.00139](https://arxiv.org/abs/2511.00139))

← Back to [[Reviews]] · [[Home]]
