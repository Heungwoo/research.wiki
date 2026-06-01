# Visual Imitation Enables Contextual Humanoid Control (VideoMimic)

> **Venue:** CoRL 2025 **(Best Student Paper)** · **Authors:** Allshire, Choi, Zhang, McAllister, A. Zhang, C. M. Kim, Darrell, Abbeel, Malik, Kanazawa — UC Berkeley (BAIR)
> **Project:** VideoMimic · arXiv 2505.03729 · https://www.videomimic.net
> **Category:** Humanoid / Whole-Body
> **Trend tag:** Human video → humanoid skills

## Approach diagram

```mermaid
flowchart LR
  V[Monocular RGB videos<br/>everyday human activities] --> R[4D reconstruction<br/>human SMPL + scene mesh<br/>joint metric-scale optim.]
  R --> RT[Retarget to Unitree G1]
  RT --> SIM[PPO tracking in sim<br/>MoCap pretrain → scene-conditioned]
  SIM --> DIST[DAgger distill →<br/>under-conditioned student<br/>heightmap + root commands]
  DIST --> REAL[Real Unitree G1<br/>Fast-LIO2 + terrain map]
```

## Problem
Humanoid control has been trained mostly on teleoperation or curated motion-capture. Internet-scale **everyday human video** is the obvious next data source, but retargeting to a humanoid and closing the sim-to-real gap at scale hadn't been shown convincingly.

## Method
Real-to-sim-to-real pipeline on the **Unitree G1** (23-DoF, deployed at 50 Hz with low joint gains, Kp≈75).

**Real-to-sim reconstruction (4D human + scene from monocular RGB):** Grounded-SAM2 (tracking) → VIMO (SMPL human mesh recovery) + ViTPose (2D keypoints) + BSTRO (foot contact); scene geometry via MegaSaM / MonST3R (depth + camera pose), GeoCalib (gravity alignment), and NKSR mesh generation. Human trajectory and scene scale are **jointly optimized** (Levenberg-Marquardt) to recover metric scale, then the SMPL motion is retargeted to the G1 (optional SMPL scale-adaptation to G1 proportions for climbing/dynamic skills).

**Sim training — 4 stages with PPO + DAgger distillation:**
1. **MoCap pre-training** — RL on clean motion-capture to establish robust motor priors.
2. **Scene-conditioned tracking** — inject a local heightmap and track video-reconstructed motions over terrain.
3. **Distillation (DAgger)** — distill the teacher into a student that drops target-joint-angle conditioning and instead follows only root commands.
4. **Under-conditioned RL fine-tuning** — final RL pass on the reduced-observation policy.

The deployed **student policy** observes only proprioception (5-frame history), a local 11×11 heightmap (0.1 m spacing around the torso), and root commands (desired x-y offset + yaw in the robot frame) — i.e. it is conditioned on the **environment**, not a target trajectory. Onboard perception uses Fast-LIO2 SLAM + probabilistic terrain mapping. Sim-to-real relies on relaxed termination tolerances and domain randomization (mass, friction, latency, sensor noise).

## Results
CoRL 2025 Best Student Paper. A **single** context-conditioned policy performs staircase ascent/descent, sitting/standing from chairs and benches, and terrain traversal — without task-specific reward engineering. **Key ablation:** removing the MoCap pre-training stage significantly degrades learning, since noisy video references and unstable initialization need a clean-motion foundation first. Authors release a dataset of 123 curated everyday-activity monocular videos.

## Significance
First credible demonstration at scale that **humanoid skills can be unlocked from everyday internet video**. Slots into the CoRL 2025 trend of human video as the default cross-embodiment data source ([[DexUMI|CoRL-2025-DexUMI]], UniSkill, ImMimic, [[X-Sim|CoRL-2025-X-Sim]]) and foreshadows ICLR 2026's [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]] and [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]].

## Links
- Paper (arXiv): https://arxiv.org/abs/2505.03729
- Project page: https://www.videomimic.net
- Code: https://github.com/hongsukchoi/VideoMimic
- CoRL 2025 awards: https://2025.corl.org/program/awards

## Related pages
- [[DexUMI|CoRL-2025-DexUMI]] · [[X-Sim|CoRL-2025-X-Sim]] · [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
