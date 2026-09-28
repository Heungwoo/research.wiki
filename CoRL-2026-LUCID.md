# CoRL 2026 — LUCID: Embodiment-Agnostic Intent Models from Human Videos

> **Venue:** CoRL 2026 (Austin, TX, Nov 9–12) · CMU LeCAR Lab.
> **Paper:** [arXiv 2606.11628](https://arxiv.org/abs/2606.11628).
> **Representative of:** *decoupled intent/execution from human video* — learn *what* should happen from internet video, let each embodiment learn *how*. Companions: [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[CoRL 2026 survey|CoRL-2026-VLA-Manipulation-Survey]].

![LUCID overview: an intent model predicts short-horizon object 3D flow and palm pose from human video, and an embodiment-specific sim policy converts intent into robot actions (figure from the authors, arXiv 2606.11628, © the authors)](assets/corl_lucid_fig1.png)

## 1. Problem
Robot-learning pipelines lean on costly robot demonstrations or structured human data that is tied to one embodiment. Unstructured internet human video is abundant but has no direct link to robot actions. LUCID (Harsh Gupta, Guanya Shi, Wenzhen Yuan) asks whether *what should happen next* — an embodiment-agnostic intent — can be learned from such video and then executed by any robot.

## 2. Method
Two stages, decoupled by an explicit intent interface:
- **Intent model (from human video).** Adapts CoTracker3 into a point-token transformer that predicts *forward* in time. It conditions on frozen DINOv3 patch tokens (with depth fused via a residual adapter) and predicts short-horizon object 3D-flow trajectories plus a single palm-pose token (position + rotation) over T future steps. Runs closed-loop: re-predicts intent from current observations each step.
- **Sensorimotor policy (per embodiment).** Goal-conditioned RL (PPO) in Isaac Lab with massively-parallel sim. A privileged teacher (πT) is trained with a curriculum (scalar ρ∈[0,1] tightening gravity, perturbations, success tolerances) and adaptive domain randomization following DextrAH-RGB; a student (πS) is distilled with a hybrid PPO + MSE objective. The same intent model drives both a LEAP dexterous hand and a parallel-jaw gripper.

## 3. Results
- **Closed-loop vs open-loop:** 73% average success (LUCID closed-loop) vs 28% for an open-loop video-prediction baseline (Veo 3.1).
- **Web-scraped tasks** (stirring, wiping, binning; 20k clips each) evaluated over 10 trials × 3 scenarios = 30 per task.
- **Self-collected tasks** (push-T, cable routing; ~1 hr smartphone video each): 19/30 each.
- **Cross-embodiment:** dexterous hand and parallel-jaw gripper reach the same aggregate success (19/30 each) on push-T and cable routing.
- **Data scaling (binning):** 1k clips poor → 5–10k localizes containers → 20k highest, steadily improving.

## 4. Why it matters
Separating intent (learned once, from free internet video) from execution (learned per robot in sim) sidesteps the embodiment-specific demo bottleneck and lets a single intent model port across hands and grippers. The explicit 3D-flow + palm-pose interface is what makes both the cross-embodiment transfer and the closed-loop re-planning tractable.

**Limitations (reviewer):** (1) *Pipeline brittleness* — many perception modules (SAM, DenseTrack3D, ViPE, WiLoR) stack failure points; end-to-end learning would help. (2) *Task-condition gap* — tasks without verifiable endpoints loop indefinitely and manual corpus filtering scales poorly. (3) *Lossy interface* — 3D-flow + palm-pose discards finger configuration and fine contact detail.

## 5. Links
- [arXiv 2606.11628](https://arxiv.org/abs/2606.11628)
- Survey: [[CoRL 2026|CoRL-2026-VLA-Manipulation-Survey]] · Related: [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[Dexterous Manipulation|Review-Dexterous-Manipulation]]

← Back to [[CoRL 2026 survey|CoRL-2026-VLA-Manipulation-Survey]] · [[Home]]
