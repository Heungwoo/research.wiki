# In-Depth Review — DYNA-2: A World-Action Model with a Human-to-Robot Scaling Law

> **Model:** *DYNA-2* — World-Action Model (WAM) · **Dyna Robotics**
> **Announced:** August 10, 2026 (company launch).
> **Primary source:** Dyna Robotics' own technical writeup — **[Dyna-2: A 1-Million-Hour Scaling Law for World-Action Models](https://www.dyna.co/dyna-2)** (architecture, power-law fits with R², ablations, per-task results). **Self-published; not peer-reviewed; no arXiv preprint or released weights/code.**
> **Founders:** Lindon Gao, York Yang (prev. Caper AI, $350M exit), Jason Ma (ex-DeepMind) · **Backers:** CRV, First Round Capital
> **Press coverage:** [PR Newswire](https://www.prnewswire.com/news-releases/dyna-robotics-unveils-dyna-2-world-action-model-demonstrating-first-true-scaling-law-in-robotics-powered-entirely-by-human-data-302847114.html) · [TechTimes](https://www.techtimes.com/articles/323842/20260810/dyna-unveils-robot-foundation-model-that-adapts-new-tasks-13-minutes.htm)
> **Status:** industry release — filed under [[Latest Papers|Latest-Papers]].

> ⚠️ **Sourcing caveat.** The numbers below come from Dyna Robotics' **own technical report** ([dyna.co/dyna-2](https://www.dyna.co/dyna-2)) — which, unlike a bare press release, *does* disclose the architecture, published power-law fits with R² values, ablations, and per-task results. But it is **self-published and not peer-reviewed**: there is no independent replication, no released weights/code, no shared benchmark, and **model size / training compute are not disclosed**. Treat the figures as credible-but-unverified vendor results — stronger than marketing claims, short of peer-reviewed evidence.

Companion reviews: [[World Models|Review-World-Models]] · [[DreamZero|Review-DreamZero]] · [[ω-0|Review-Omega0]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[EgoScale|CVPR-2026-EgoScale]] · [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]].

---

## 1. TL;DR

1. **A World-Action Model trained *entirely on human egocentric video* — no robot data in pre-training.** DYNA-2 is a **mixture-of-transformers**: each modality gets its own stack of DiT layers that cross-attend via attention. Video tokens are **causal-masked**, action tokens use **bidirectional self-attention**, proprioception feeds the action transformer directly, and text **cross-attends to video but not to actions**. Trained with **flow matching** to jointly predict the next video frame and next action ("thinks in video, then acts"). Pre-training: **>1,000,000 h of head-mounted egocentric human video** (cooking, tidying, folding, assembling), with hand-pose annotations as action supervision. **Model size is not disclosed.**
2. **The headline: a demonstrated *human-to-robot* scaling law with published fits.** Across four nested scales (**1k → 10k → 100k → 1M h**), the report gives power-law fits, not just a claim:
   - Held-out human video: **MSE = 0.0691·D⁻⁰·⁰¹⁸⁴ (R²=0.919)** → 0.062 → 0.053; motion-intent **acc@0.5 = 0.357·D⁺⁰·⁰²⁰³ (R²=0.865)** → 0.40 → 0.47.
   - **Zero-shot robot transfer (no robot data in pre-training): action MSE = 0.306·D⁻⁰·⁰⁷¹³ (R²=0.884)** → 0.195 → 0.117; zero-shot acc@0.5 → 0.067 → 0.159. This is the substantive claim — **robot performance improving with human video alone**. Scale is **~50× EgoScale's** 20,854 h.
3. **On-robot after fine-tuning (14 tasks): mean normalized 20% → 28% → 45% → 53%** across 1k → 1M h. Precision skills **emerge** with scale: lockbox key-turning **0% up to 100k h → 90% at 1M h**; bottle-cap untwisting 10% → 50%; targeted (language-conditioned) drink retrieval 58% → 83%. **13 minutes** of teleop data sufficed to fine-tune bottle-cap opening.
4. **Reported gains over DYNA-1 (its prior VLA).** Zero-shot at an unseen customer site **87% vs 46%**; **1.55× success rate**, **1.12× grade**; head-to-head **65% wins vs 29%** (6% tied). Video co-training lifts **language-following 35% (action-only) → 67% → 96% (full corpus)**. A one-step video-generation distillation runs inference **~90× faster (10,203 ms → 110 ms)** at FVD 121 vs the 100-step teacher's 80.

---

## 2. Why this matters

- **The most aggressive commercial bet yet on the WAM + human-video thesis — now with a published curve.** The 2026 debate (see [[Review-World-Models]]) had academic WAM datapoints — [[DreamZero|Review-DreamZero]] (14B pixel-video, real-robot, >2× VLAs), [[ω-0|Review-Omega0]] (humanoid latent-predictive), [[mimic-video|RSS-2026-mimic-video]], [[LDA-1B|RSS-2026-LDA-1B]] — plus the [[EgoScale|CVPR-2026-EgoScale]] scaling law on 20,854 h. DYNA-2 extends that scaling axis **~50×** on *pure human video with no robot data in pre-training*, and — unlike a press release — **publishes the power-law fits** (R² ≈ 0.88–0.93). It is the strongest form yet of the "abundant human video substitutes for scarce robot data" argument in the [[human-video fork|Review-Human-Video-Transfer]].
- **"Joint next-frame + next-action" is the DreamZero/ω-0 family.** Predicting future frames and actions from one representation so the policy "reasons about outcomes before acting" is the joint video-action WAM formulation DreamZero formalizes and ω-0 does in latent space. DYNA-2's differentiators are the **human-only pre-training**, the **explicit 4-orders-of-magnitude transfer law**, and the mixture-of-transformers layout (per-modality DiT with asymmetric masking + text→video-only cross-attention).
- **The scaling claim is the substantive contribution — and here it is at least *documented*.** A smooth, no-plateau curve from 1k→1M h with an actual exponent (zero-shot robot MSE ∝ D⁻⁰·⁰⁷¹³) is the "does human data keep paying off?" question EgoScale opened. The remaining gap is **peer review and independent replication**, not absence of evidence: EgoScale's comparable result (R²=0.9983 log-linear, +54%) is peer-reviewed; DYNA-2's fits are self-published.
- **Filed under Latest Papers as a self-published technical report, not settled science.** Consistent with the tracker's purpose: notable, detailed, unreplicated.

---

## 3. What is (and isn't) disclosed

| Aspect | Company statement | Disclosed? |
|---|---|---|
| Architecture | Mixture-of-transformers; per-modality DiT layers with cross-attention; flow matching; video causal-masked, action bidirectional, proprio→action, text→video cross-attn | ✅ design disclosed |
| Model size / compute | — | ❌ not disclosed |
| Pre-training data | **>1,000,000 h** egocentric human video; hand-pose action labels; **no robot data** in pre-training | ✅ |
| Scaling study | Nested **1k / 10k / 100k / 1M h**; power-law fits with R² for human MSE/acc and **zero-shot robot** MSE/acc | ✅ curves + fits published |
| Zero-shot human→robot transfer | action MSE 0.195 → 0.117 (**R²=0.884**); acc@0.5 0.067 → 0.159 | ✅ |
| On-robot (14 tasks, fine-tuned) | mean normalized **20% → 28% → 45% → 53%**; lockbox 0%→90%, bottle-cap 10%→50%, drink 58%→83% | ✅ |
| Adaptation | **13 min** teleop → bottle-cap opening; per-task fine-tuning | ✅ example |
| vs DYNA-1 | **87% vs 46%** (customer zero-shot); **1.55×** success, 1.12× grade; language 35%→67%→96% | ✅ reported |
| Video distillation | one-step student **~90×** faster (10,203→110 ms); FVD 121 vs 80 | ✅ |
| Peer review · independent replication · weights · code · shared benchmark | — | ❌ none |

---

## 4. Positioning vs the WAM landscape

| System | Backbone / target | Pre-training data | Scaling evidence | Openness |
|---|---|---|---|---|
| **DYNA-2** (this) | Mixture-of-transformers WAM, joint next-frame + next-action | **>1M h human video, no robot data** | **Self-published power-law fits, R² ≈ 0.88–0.93, 1k→1M h** (incl. zero-shot robot transfer); not peer-reviewed | Closed; detailed tech report, no weights |
| [[DreamZero\|Review-DreamZero]] | 14B pixel-video + action | ~500 h robot + video-only transfer | Backbone-size ablation (14B>5B); open weights | Open |
| [[ω-0\|Review-Omega0]] | Humanoid latent-predictive (reconstruction-free) | Public human motion (SONIC-replayed) + 40 h ω-HOME | Task-suite results, not a scaling curve | Preprint |
| [[EgoScale\|CVPR-2026-EgoScale]] | Ego-video dexterous pretraining | **20,854 h** action-labeled ego video | **Peer-reviewed log-linear law, R²=0.9983, +54%** | Paper |

The through-line: DYNA-2 takes the **EgoScale scaling-law thesis** and the **DreamZero/ω-0 joint video-action WAM formulation** and pushes both to commercial, human-only, ~50× scale — and, unlike most industry releases, backs it with a **self-published report containing the fits**. What separates it from EgoScale is not disclosure but **provenance**: peer review, released weights, and independent replication are still missing ([[Review-Human-Video-Transfer]]).

---

## 5. Open questions / limitations

1. **Self-published, not peer-reviewed, not replicated.** The report is detailed, but every number is from Dyna's own eval on Dyna's own suite; no third party has reproduced the 1M-hour transfer curve.
2. **Model size and compute are undisclosed.** Without params/FLOPs you can't tell whether the on-robot jumps are driven by *data* scale (the claim) or co-varying *model*/compute scale.
3. **No released weights, code, or shared benchmark.** Not reproducible; the 14-task suite is internal, so cross-model comparison (π, GR00T, DreamZero) isn't possible on common ground.
4. **Small scaling exponents, dramatic task jumps ride on emergence.** The fitted exponents are tiny (e.g. human MSE ∝ D⁻⁰·⁰¹⁸⁴); the headline skills appear as **threshold effects** (lockbox 0% up to 100k h → 90% at 1M h). Genuinely interesting, but sensitive to task selection and hard to extrapolate.
5. **"No robot data in pre-training" still needs robot data to *deploy*.** Fine-tuning ("hours", "13 minutes") is where action grounding enters; the purity claim is about the *prior*, not deployment.
6. **Video-model failure modes likely inherited.** As with all pixel-video WAMs (see [[DreamZero|Review-DreamZero]] §7), contact-rich physics and long-horizon coherence are the weak points; the one-step distillation trades fidelity (FVD 121 vs 80, 75% motion retention) for 90× speed — real-world robustness untested externally.

---

## 6. Links & related pages

- **Primary source (company tech report):** https://www.dyna.co/dyna-2
- **Press coverage:** [PR Newswire](https://www.prnewswire.com/news-releases/dyna-robotics-unveils-dyna-2-world-action-model-demonstrating-first-true-scaling-law-in-robotics-powered-entirely-by-human-data-302847114.html) · [TechTimes](https://www.techtimes.com/articles/323842/20260810/dyna-unveils-robot-foundation-model-that-adapts-new-tasks-13-minutes.htm)
- [[World Models|Review-World-Models]] — the WAM taxonomy DYNA-2 slots into (industrial, scale-first corner)
- [[DreamZero|Review-DreamZero]] · [[ω-0|Review-Omega0]] — the academic joint video-action WAMs it parallels
- [[EgoScale|CVPR-2026-EgoScale]] — the peer-reviewed human-video scaling law it claims to extend ~50×
- [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] — the fork DYNA-2 pushes to its human-only extreme
- [[Latest Papers|Latest-Papers]] — the tracker this is filed under

← Back to [[Latest Papers|Latest-Papers]] · [[Home]] · [[Reviews]]
