# Cross-Paper Review — Human Video → Robot Skill Transfer

> **Topic survey** *(updated Aug 2026)* · created after RSS 2026 made this the field's sharpest open fork. Structure: 📈 trend · ⚖️ approaches · ⚠️ limitations · decision guide.
> Companion pages: [[H2R Emergence|RSS-2026-Human2Robot-Emergence]] · [[Ψ₀|Review-Psi0]] · [[HoMMI|RSS-2026-HoMMI]] · [[EgoDex|ICLR-2026-EgoDex]] · [[EgoScale|CVPR-2026-EgoScale]] · [[Qwen-RobotManip|Review-Qwen-RobotManip]] (H2R synthesis) · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[LBM co-training study|RSS-2026-LBM-Cotraining-Study]].

## 1. Why this became the central data question

Robot teleoperation costs dollars per trajectory and doesn't scale past fleets; egocentric human video captures diverse manipulation in the wild for ~free. By mid-2026 every major program uses human video *somewhere* — the question is no longer *whether* but *how*, and RSS 2026 split the field into three incompatible answers.

## 2. Trend arc

| Era | Recipe | Exemplars |
|---|---|---|
| 2024 | Manual retargeting pipelines; unified human-centric state-action spaces | EgoMimic, EgoVLA-class |
| 2025 | Curated egocentric corpora become pre-training staples (Vision-Pro tracked, MANO-annotated) | EgoDex (829 h), EgoVerse, VITRA-processed Ego4D/EPIC |
| H1 2026 | Human video is the default scaling substrate — and the *mechanism* forks three ways (below); scale race peaks at GR00T N1.7's ~20k h EgoScale vs Ψ₀'s deliberately small 800 h "right-data" counter-position | RSS 2026 |

## 3. The three camps (definitions, pros, cons)

### 3.1 Emergence via co-training — "mix it in and scale diversity"
**Definition:** train the VLA jointly on human video and robot data with *no* hand-crafted human↔robot mapping; rely on pre-training diversity to make the representations embodiment-agnostic.
**Evidence:** [[PI's H2R Emergence|RSS-2026-Human2Robot-Emergence]] — transfer *emerges* only above a diversity threshold (nothing at 0–25% diversity; ~2× gains on human-only-seen settings at 100%+cross-embodiment). The [[RSS LBM study|RSS-2026-LBM-Cotraining-Study]] independently confirms human video as a positive co-training modality.
**Pros:** no pipeline; scales with whatever video exists; one model.
**Cons:** the diversity threshold is expensive to reach (needs an already-diverse robot fleet); evidence is gripper-class only; sub-threshold it silently does nothing.

### 3.2 Decoupled staging — "video shapes the representation, robots shape control"
**Definition:** pre-train the VLM/backbone on human video (e.g., next-action prediction in a unified task space), then train the action expert on robot data *only*; never co-train the two action distributions.
**Evidence:** [[Ψ₀|Review-Psi0]] — 800 h EgoDex + 30 h humanoid data beats >10× co-trained corpora (incl. GR00T N1.6) by >40 pp on a Unitree G1; its ablation isolates human-video pre-training as worth +4/10 on its own. Philosophically aligned with [[VLM4VLA|Review-VLM4VLA]]'s representation-alignment finding.
**Pros:** data-efficient; avoids kinematic interference between incompatible action distributions; humanoid-proven.
**Cons:** two-stage complexity; the representation-only use forfeits any direct action supervision video could give; evidence is single-platform.

### 3.3 Synthesis — "turn video into robot data"
**Definition:** re-render human demonstrations as robot trajectories (retarget hands → grippers/arms, inpaint the human out, composite a rendered robot in), then train as if it were robot data.
**Evidence:** [[Qwen-RobotManip|Review-Qwen-RobotManip]]'s pipeline (1,933 h ego → **24,808 h** across 15 platforms; +4.0 pp OOD over robot-only at matched scale, largest gains on camera/viewpoint axes); [[Qwen-RobotWorld|Review-Qwen-RobotWorld]]'s Scene2Robot produces paired editing supervision the generative way; [[HoMMI|RSS-2026-HoMMI]] sidesteps rendering entirely with a robot-free *capture interface* (UMI + egocentric sensing) plus an embodiment-bridging policy design.
**Pros:** unlimited scale; output is directly consumable robot data; works for any downstream recipe.
**Cons:** retargeting + inpainting artifacts cap quality (RobotManip's own stated limitation); base-placement and calibration heuristics; per-platform rendering cost.

### 3.4 A fourth use emerges (ICML 2026) — video → world model
Beyond policy training, human video now builds *world models*: [[DreamDojo|ICML-2026-DreamDojo]] pretrains a robot world model on **44,000 h** of egocentric human video with continuous latent actions, distilled to real-time (10.9 FPS) after robot fine-tuning — human video as the dynamics prior rather than the behavior prior. Related: [[UniCoD|ICML-2026-UniCoD]] (1M+ internet manipulation videos → unified continuous/discrete representations, +9–12% OOD), [[EgoTactile|ICML-2026-EgoTactile]] (grasp-pressure labels mined from egocentric video — a modality teleop can't record), and Being-H0's physical instruction tuning (also at ICML).

## 4. Cross-cutting infrastructure

- **Datasets:** EgoDex (Vision Pro, 829 h, per-joint SE(3)) · EgoVerse (global, 1,965 tasks) · VITRA-processed Ego4D/EPIC · Humanoid Everyday (robot-side anchor). Annotation is converging on MANO parameters + fingertip keypoints.
- **Speed alignment matters:** human motion is 1.7–4× faster than teleop; RobotManip subsamples per-source to match (EgoDex→60%, VITRA→25%).
- **Tactile transfer is the frontier extension:** TactAlign (RSS #6) aligns glove tactile signals to robot sensing; SoftAct (RSS #202) retargets *forces*, not just kinematics.

## 5. ⚠️ Limitations & open questions

1. **The fork is unresolved by design of the evidence:** emergence is demonstrated on gripper fleets, decoupling on one 36-DoF humanoid — *no study runs both recipes on the same platform*. This is the single most valuable missing experiment.
2. Synthesis quality ceilings are acknowledged but unquantified — no study measures how artifact severity maps to policy performance.
3. Hand-level dexterity transfer (finger-gaited skills from video) remains beyond all three camps; DexImit-class monocular results are early.
4. Legal/licensing status of in-the-wild video corpora is untouched by the technical literature.

## 6. Practical decision guide (mid-2026)

- Gripper fleet with diverse robot data already? → **co-train** (camp 1); the threshold is likely met.
- Humanoid / high-DoF, small robot-data budget? → **decouple** (camp 2); it's the only hardware-proven recipe at that scale.
- Need maximal volume for a foundation run, tolerate artifacts? → **synthesize** (camp 3), and budget for curation.
- All camps agree on one thing: *quality-tracked egocentric video with hand-pose annotation* is the substrate — collect that regardless.

> **Industry watch (Aug 2026):** [[DYNA-2|Review-Dyna2]] pushes the synthesis-free *human-only pre-training* extreme — Dyna Robotics claims a WAM trained on ~1M h of human egocentric video with **no robot data in pre-training** and a smooth 1k→1M h scaling law. Company-reported, no technical paper; see the caveat on its page.

← Back to [[Home]] · [[Reviews]]
