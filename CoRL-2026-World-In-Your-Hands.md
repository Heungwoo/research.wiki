# CoRL 2026 — World In Your Hands: Open Ecosystem for Human-Centric Manipulation in the Wild

> **Venue:** CoRL 2026 (Austin, TX, Nov 9–12).
> **Paper:** [arXiv 2512.24310](https://arxiv.org/abs/2512.24310).
> **Representative of:** *scaling human manipulation data beyond teleoperation* — 1,000+ h in-the-wild human data + open capture hardware. Companions: [[Egocentric Video Pre-Training|Review-Egocentric-Video-Pretraining]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[CoRL 2026 survey|CoRL-2026-VLA-Manipulation-Survey]].

![WIYH ecosystem teaser: wearable Oracle Suite capture, in-the-wild human manipulation data, and downstream robot transfer (figure from the authors, arXiv 2512.24310, © the authors)](assets/corl_wiyh_fig1.png)

## 1. Problem
Robot manipulation data is bottlenecked by teleoperation: expensive, slow, and confined to lab setups. Human hands are the most abundant source of dexterous manipulation, but capturing it *in the wild* with the geometric precision robots need — and labeling it at scale — has been unsolved. WIYH targets this gap with an open, end-to-end ecosystem for collecting and learning from human-centric manipulation data.

## 2. Method
**World In Your Hands (WIYH)** has three parts:
- **Oracle Suite** — a wearable capture kit: an **H-FPVHive** chest module (two fisheye + two pinhole cameras, four infrared modules), **H-Gloves** (each: a Manus glove, six IMUs, an onboard MCU, three fisheye cameras), and an **H-Backpack** with an NVIDIA Orin for onboard compute, storage, and power. An **auto-labeling pipeline** fuses infrared, RGB, and IMU via online sync + offline motion reconstruction to recover 6D wrist-pose trajectories for both hands.
- **WIYH Dataset** — **1,045 hours** of in-the-wild egocentric manipulation, ~**100K** annotated atomic-action episodes across **100+ skills**, with millimeter-scale accuracy (mean positional error **< 5 mm**). Modalities: RGB, depth, masks, calibrated observations, 3D hand/wrist trajectories, hand skeletons, and language.
- **Annotations & benchmarks** — a multi-stage pipeline yielding atomic-action instructions, perception labels (masks, depth), and vision-language supervision (task / sub-task descriptions, reasoning annotations), supporting tasks from perception to action.

## 3. Results
Co-training robot policies with WIYH human-centric data lifts manipulation success in **cluttered scenes** from **8% → 60%** (500 robot clips, +52 pts); with only 200 robot clips, **0% → 32%**. Reported real-robot transfer improves success from **15% → 70%** with WIYH pre-training.

## 4. Why it matters
WIYH shows that in-the-wild human data — captured with a portable, open kit rather than robot teleop — can substantially close the clutter gap that stalls real-world policies, and it releases the *whole stack* (data, hardware designs, code) rather than just a model. That makes it a scaling recipe others can reproduce and extend.

**Limitations (reviewer):** human-hand data still faces an embodiment gap (morphology, dynamics) that co-training only partially bridges; headline gains are on a limited set of task-matched robot scenes; and mm-scale capture depends on the specialized multi-sensor suite, so quality away from that rig is unverified.

## 5. Links
- [arXiv 2512.24310](https://arxiv.org/abs/2512.24310)
- Survey: [[CoRL 2026|CoRL-2026-VLA-Manipulation-Survey]] · Related: [[Egocentric Video Pre-Training|Review-Egocentric-Video-Pretraining]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]]

← Back to [[CoRL 2026 survey|CoRL-2026-VLA-Manipulation-Survey]] · [[Home]]
