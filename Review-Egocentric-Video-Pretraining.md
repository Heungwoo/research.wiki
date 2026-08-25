# In-Depth Survey — Egocentric Video for VLA Pre-Training

> **Question:** how do you turn **label-free, first-person human video** into a *pre-training* signal for robot / VLA policies? Egocentric video is abundant and rich in hand–object interaction, but it has **no action labels and no robot embodiment** — the whole game is extracting a learnable, transferable signal.
> **Companion reviews:** [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] (the *emergence/decoupling/synthesis* fork) · [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] (the L1/L2 data tiers) · [[World Models|Review-World-Models]] · [[Cross-Embodiment|Review-Cross-Embodiment]].

---

## 1. Why egocentric video — and the core obstacle

- **Motivation.** Robot/teleop data is scarce, expensive, and often unnatural; egocentric human video "already exists at effectively unbounded scale and carries exactly what a manipulation policy needs — how scenes evolve, how objects respond to contact, and how a hand interacts with them" ([[DYNA-2|Review-Dyna2]]).
- **The obstacle.** Human video has **no action labels** and a **human, not robot, embodiment**. Prior naive use "mostly yielded visual features rather than transferable, fine-grained manipulation behavior" ([[Being-H0|ICLR-2026-Human-Video-Pretraining]]). Every method below is a different answer to *"what supervised/self-supervised target do I extract from the pixels?"*

---

## 2. Taxonomy — how the video becomes a pre-training signal

### A. Pseudo-action extraction (derive action labels from the pixels)
Recover a proxy action per frame so the video can be treated like demonstration data.
- **Hand-pose → wrist + grasp.** [[DYNA-2|Review-Dyna2]] derives **wrist poses → end-effector trajectories** and a **thumb–index aperture → grasp** signal as pseudo-actions; [[EgoScale|CVPR-2026-EgoScale]] pretrains on **wrist motion + retargeted dexterous-hand actions**.
- **3D hand/finger keypoints.** [[EgoDex|ICLR-2026-EgoDex]] pairs video with **3D hand + finger** tracks; **Dexterous Point Policy** ([2606.10614](https://arxiv.org/abs/2606.10614)) extracts **3D keypoints** and trains an autoregressive transformer over them (no robot data).
- **Optical-flow "delta action".** [[Motus|Review-MOTUS]] turns **optical flow** into a **pixel-level delta action** for embodiment-agnostic action pretraining.
- **Part-level motion tokenization.** [[Being-H0|ICLR-2026-Human-Video-Pretraining]] pretrains via **physical instruction tuning** with **part-level motion tokens** + perspective alignment.

### B. Latent-action models (learn action codes from action-free video)
Instead of a hand-crafted proxy, *learn* a latent action space so future prediction is action-conditioned.
- [[DreamDojo|ICML-2026-DreamDojo]] learns a **continuous-latent-action world model** from **44,000 h** of human video, distilled to real-time (10.9 FPS) — "the core bottleneck is the scarcity of action labels in the abundant, diverse human video."
- [[Being-H0.7|Review-Being-H07]] inserts **latent queries** with a posterior/prior branch; [[UniVLA|ICLR-2026-UniVLA]] learns **task-centric latent action tokens**.

### C. World-model / video-prediction pre-training (predict the future as the objective)
Use next-frame (or next-latent) prediction as the pretraining loss, so the model absorbs dynamics.
- [[DYNA-2|Review-Dyna2]] — a **World-Action Model**: joint **next-frame + next-action** prediction on ~1M h human video; [[Motus|Review-MOTUS]] — a video-generation expert co-trained with action; [[DreamDojo|ICML-2026-DreamDojo]] — a robot world model *from* human video. Latent-space variants avoid pixels ([[ω-0|Review-Omega0]], V-JEPA-style).

### D. Reconstruct-then-retarget (4D geometry → robot hand)
Reconstruct the human hand-object interaction, then map it onto a robot hand.
- [[DO AS I DO|Review-DoAsIDo]] — reconstruct **4D hand-object dynamics** from monocular video → **dynamics-aware retargeting**; [[DexImit|RSS-2026-DexImit]] — monocular human video → bimanual dexterity.

### E. Auxiliary-modality recovery (extract extra signals from video)
Pull *non-action* supervision the robot also needs.
- [[EgoTactile|ICML-2026-EgoTactile]] — recover **full-hand grasp pressure from egocentric video** (EgoPressureDiff), addressing the force signal that RGB video normally lacks.

---

## 3. The datasets that feed it

| Dataset / corpus | Scale | Note |
|---|---|---|
| **[[EgoDex\|ICLR-2026-EgoDex]]** | **829 h**, 194 tasks | Vision Pro egocentric dex, paired 3D hand+finger |
| **[[EgoVerse\|RSS-2026-EgoVerse]]** | global "around-the-world" | tackles fragmentation + embodiment-gap/scaling questions |
| **[[EgoScale\|CVPR-2026-EgoScale]]** corpus | **20,854 h** action-labeled | the scaling-law substrate (22-DoF hand) |
| **[[Being-H0\|ICLR-2026-Human-Video-Pretraining]]** | large-scale human-hand video (Being-H0.7: **200k h** + 15k robot) | part-level motion tokens |
| **[[DYNA-2\|Review-Dyna2]]** (vendor) | **~1M h** human ego video | no robot data in pretraining |
| **[[DreamDojo\|ICML-2026-DreamDojo]]** | **44,000 h** | latent-action world model |
| **[[UniDex\|CVPR-2026-UniDex]]** | 10M frames from ego datasets | 8 dex hands, robot foundation suite |
| **[[EgoVLA\|CVPR-2026-EgoVLA]]** | egocentric human video | VLA learned from ego video |

*(External anchors: Ego4D, EPIC-Kitchens — the raw web-scale base under most of these.)*

---

## 4. Does it actually scale? (the evidence)

- **[[EgoScale|CVPR-2026-EgoScale]]** established the headline result: dexterous-manipulation error improves **log-linearly with human-video hours (R²=0.9983)**, and pretraining yields **+54%** over a no-pretraining baseline on a 22-DoF hand.
- **[[DYNA-2|Review-Dyna2]]** claims a **1k→1M h human→robot transfer law** (fits R²≈0.88–0.93) with **no plateau** — the strongest (vendor-reported) version of the thesis.
- Consistent message: **egocentric-video hours are a genuine scaling axis** for manipulation, at least into the thousands-to-million-hour range.

---

## 5. The transfer question — pretrain on human, deploy on robot

Extracting a signal is half the problem; **crossing the embodiment gap** is the other half. Three camps (full treatment: [[Human Video → Robot Transfer|Review-Human-Video-Transfer]]):
- **Emergence** — transfer *emerges* once robot pretraining is diverse enough ([[Human2Robot Emergence|RSS-2026-Human2Robot-Emergence]], PI: ~2× on human-only generalization).
- **Decoupling** — separate *video→representation* from *robot→control* ([[Ψ₀|Review-Psi0]]: 800 h human + 30 h robot beats 10× corpora).
- **Synthesis** — turn video into robot data via retargeting/reconstruction (§2-D).

**The dominant recipe is two-stage:** pretrain on egocentric video, then **fine-tune on a small robot teleop tip** — often < 1 hour to tens of hours (see the [[data-pyramid verdict|Review-Dexterous-Hand-Data-Pyramid]] §3b). Egocentric video is the *base*, not the whole stack.

---

## 6. Open challenges

1. **Retargeting fidelity** — human hand → robot hand is the load-bearing bridge; kinematic-only retargeting drops force ([[data pyramid|Review-Dexterous-Hand-Data-Pyramid]] §4).
2. **Missing force/tactile** — RGB video has none; only partial recovery so far ([[EgoTactile|ICML-2026-EgoTactile]]).
3. **Action-label ambiguity** — monocular depth/hand-object distance is ambiguous ([[DO AS I DO|Review-DoAsIDo]] limitations); pseudo-actions are noisy.
4. **Yield** — most raw clips don't survive faithful reconstruction (DO AS I DO: ~4% survival) — abundant ≠ usable.
5. **Morphology & viewpoint** — human 5-finger ≠ robot hand; egocentric viewpoint ≠ robot camera.
6. **Evaluation** — no shared benchmark isolates "how much did the video pretraining actually contribute."

---

## 7. Links

- **Scaling / pretraining papers:** [[EgoScale|CVPR-2026-EgoScale]] · [[Being-H0|ICLR-2026-Human-Video-Pretraining]] · [[Being-H0.7|Review-Being-H07]] · [[DYNA-2|Review-Dyna2]] · [[DreamDojo|ICML-2026-DreamDojo]] · [[UniDex|CVPR-2026-UniDex]] · [[EgoVLA|CVPR-2026-EgoVLA]] · [[Motus|Review-MOTUS]]
- **Datasets:** [[EgoDex|ICLR-2026-EgoDex]] · [[EgoVerse|RSS-2026-EgoVerse]] · [[EgoTactile|ICML-2026-EgoTactile]]
- **Retargeting / reconstruction:** [[DO AS I DO|Review-DoAsIDo]] · [[DexImit|RSS-2026-DexImit]] · Dexterous Point Policy ([2606.10614](https://arxiv.org/abs/2606.10614))
- **Companion reviews:** [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] · [[World Models|Review-World-Models]] · [[Humanoid VLA|Review-Humanoid-VLA]]

← Back to [[Reviews]] · [[Home]]
