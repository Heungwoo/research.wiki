# In-Depth Review — DYNA-2: A World-Action Model with a Human-to-Robot Scaling Law

> **Model:** *DYNA-2* — World-Action Model (WAM) · **Dyna Robotics**
> **Announced:** August 10, 2026 (company launch — press release + demos; **no technical paper or arXiv preprint as of this review**)
> **Founders:** Lindon Gao, York Yang (prev. Caper AI, $350M exit), Jason Ma (ex-DeepMind) · **Backers:** CRV, First Round Capital
> **Primary source:** [PR Newswire announcement](https://www.prnewswire.com/news-releases/dyna-robotics-unveils-dyna-2-world-action-model-demonstrating-first-true-scaling-law-in-robotics-powered-entirely-by-human-data-302847114.html) · coverage: [TechTimes](https://www.techtimes.com/articles/323842/20260810/dyna-unveils-robot-foundation-model-that-adapts-new-tasks-13-minutes.htm)
> **Status:** industry announcement — filed under [[Latest Papers|Latest-Papers]].

> ⚠️ **Sourcing caveat.** All numbers below are **company-reported** from Dyna Robotics' launch materials, not from a peer-reviewed paper or a released technical report. There is no published architecture spec, no independent replication, and no shared benchmark. Treat every figure as a vendor claim pending a technical paper. This page is a *tracking* review of a notable release, not a verified analysis.

Companion reviews: [[World Models|Review-World-Models]] · [[DreamZero|Review-DreamZero]] · [[ω-0|Review-Omega0]] · [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] · [[EgoScale|CVPR-2026-EgoScale]] · [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]].

---

## 1. TL;DR

1. **A World-Action Model trained *entirely on human egocentric video* — zero robot data in pre-training.** DYNA-2 shifts from Dyna's own VLA (DYNA-1) to a native **WAM built on video generation**, using a **"dual next-frame and next-action" world-modeling architecture** that jointly predicts future video and future actions — reasoning about outcomes before acting. Company claim: physical intuition and spatial reasoning learned from human motion transfer to robot hardware "without seeing a single frame of robot data in pre-training."
2. **The headline: "the first human-to-robot scaling law" over ~1M hours.** Dyna reports **over 1,000,000 hours** of egocentric human video ("≈170 years of continuous waking experience") and a scaling curve that **improves smoothly across four orders of magnitude (1,000 → 1,000,000 hours) without plateauing** — positioned as **~50× the scale of NVIDIA's [[EgoScale|CVPR-2026-EgoScale]]** result (20,854 h), with a stated path toward 10M hours.
3. **Reported real-world gains over DYNA-1 (its VLA predecessor).** **1.55× more tasks completed** in real-robot head-to-head; at a customer deployment, **87% pass rate vs 46%** for DYNA-1 (zero-shot); **+133% instruction-following**; manufacturing task success **20% → 80–90%**.
4. **Fast local adaptation + cross-embodiment.** New tasks reportedly master with "hours of local fine-tuning," with one dexterous-hand example from **13 minutes of data**; claimed **cross-embodiment transfer** across stationary arms, humanoid prototypes, and 5-fingered dexterous hands with **zero-shot production-level** performance.

---

## 2. Why this matters (and why to be cautious)

- **It's the most aggressive commercial bet yet on the WAM + human-video thesis.** The 2026 debate (see [[Review-World-Models]]) had academic WAM datapoints — [[DreamZero|Review-DreamZero]] (14B pixel-video, real-robot, >2× VLAs), [[ω-0|Review-Omega0]] (humanoid latent-predictive), [[mimic-video|RSS-2026-mimic-video]], [[LDA-1B|RSS-2026-LDA-1B]] — plus the [[EgoScale|CVPR-2026-EgoScale]] scaling law on 20,854 h. DYNA-2 claims to extend that scaling axis by **~50×** on *pure human video with no robot data in pre-training* — the strongest form of the "abundant human video substitutes for scarce robot data" argument in the [[human-video fork|Review-Human-Video-Transfer]].
- **"Dual next-frame + next-action" is the DreamZero/ω-0 family.** Jointly predicting future frames and actions so the policy "reasons about outcomes before acting" is exactly the joint video-action WAM formulation DreamZero formalizes and ω-0 does in latent space. DYNA-2 is the industrial, scale-first instance — the interesting differentiator is the **human-only pre-training + explicit 4-orders-of-magnitude scaling curve**, not a new mechanism.
- **The scaling claim is the substantive contribution — and the least verifiable.** A smooth log-linear-style curve from 1k→1M hours *with no plateau* would be a genuinely important result (it's the "does human data keep paying off?" question EgoScale opened). But Dyna has published **no paper, no curve, no held-out protocol, no independent eval** — so this sits as a vendor claim. EgoScale's comparable result (R²=0.9983 log-linear, +54% over no-pretraining) *is* peer-reviewed; DYNA-2's is not.
- **Filed under Latest Papers with a warning, not treated as settled.** Consistent with the tracker's purpose: notable, fast-moving, unreplicated.

---

## 3. What is (and isn't) disclosed

| Aspect | Company statement | Disclosed? |
|---|---|---|
| Architecture | WAM on video generation; "dual next-frame and next-action world-modeling" (joint future video + action) | Concept only |
| Model size / params | — | ❌ not disclosed |
| Pre-training data | **>1,000,000 hours** egocentric human video; **no robot data** in pre-training | Scale only |
| Scaling range | Smooth improvement **1,000 → 1,000,000 h**, no plateau; ~50× EgoScale's 20,854 h | Claimed, no curve shown |
| Adaptation | "hours of local fine-tuning"; dexterous hand from **13 min** of data | Anecdotal |
| Cross-embodiment | stationary arms · humanoid prototypes · 5-finger dexterous hands; zero-shot production-level | Claimed |
| vs DYNA-1 | **1.55×** tasks completed; **87% vs 46%** customer pass rate; **+133%** instruction-following; **20% → 80–90%** manufacturing success | Reported numbers |
| Technical paper / benchmark / weights | — | ❌ none referenced |

---

## 4. Positioning vs the WAM landscape

| System | Backbone / target | Pre-training data | Scaling evidence | Openness |
|---|---|---|---|---|
| **DYNA-2** (this) | WAM, joint next-frame + next-action | **~1M h human video, no robot data** | Company-claimed 1k→1M h, no plateau (~50× EgoScale) | Closed; no paper |
| [[DreamZero\|Review-DreamZero]] | 14B pixel-video + action | ~500 h robot + video-only transfer | Backbone-size ablation (14B>5B); open weights | Open |
| [[ω-0\|Review-Omega0]] | Humanoid latent-predictive (reconstruction-free) | Public human motion (SONIC-replayed) + 40 h ω-HOME | Task-suite results, not a scaling curve | Preprint |
| [[EgoScale\|CVPR-2026-EgoScale]] | Ego-video dexterous pretraining | **20,854 h** action-labeled ego video | **Peer-reviewed log-linear law, R²=0.9983, +54%** | Paper |

The through-line: DYNA-2 takes the **EgoScale scaling-law thesis** and the **DreamZero/ω-0 joint video-action WAM formulation** and pushes both to commercial, human-only, ~50× scale. If a technical report substantiates the no-plateau 1M-hour curve, it would be a landmark for the "human data is the scaling substrate" camp ([[Review-Human-Video-Transfer]]); until then it's the boldest *claim*, not a verified result.

---

## 5. Open questions / limitations

1. **No technical report = unverifiable.** No architecture spec, model size, scaling plot, eval protocol, or held-out benchmark; "1.55×", "87% vs 46%", "13 minutes" are vendor figures without methodology.
2. **"No plateau to 1M hours" needs the curve.** This is the entire scientific claim; a single published log-log plot with axes and val metric would move it from marketing to evidence. EgoScale set the bar (R²=0.9983) that DYNA-2 is implicitly measured against.
3. **"No robot data in pre-training" still needs robot data to *deploy*.** Fine-tuning ("hours", "13 minutes") is where robot/action grounding enters; the pre-training-purity claim is about the *prior*, not deployment.
4. **Cross-embodiment breadth is asserted, not benchmarked.** No per-embodiment success tables, no comparison to open baselines (π, GR00T, DreamZero) on shared tasks.
5. **Video-model failure modes likely inherited.** As with all pixel-video WAMs (see [[DreamZero|Review-DreamZero]] §7), contact-rich physics and long-horizon coherence are where the backbone is weakest — untested here publicly.

---

## 6. Links & related pages

- **Announcement:** https://www.prnewswire.com/news-releases/dyna-robotics-unveils-dyna-2-world-action-model-demonstrating-first-true-scaling-law-in-robotics-powered-entirely-by-human-data-302847114.html
- [[World Models|Review-World-Models]] — the WAM taxonomy DYNA-2 slots into (industrial, scale-first corner)
- [[DreamZero|Review-DreamZero]] · [[ω-0|Review-Omega0]] — the academic joint video-action WAMs it parallels
- [[EgoScale|CVPR-2026-EgoScale]] — the peer-reviewed human-video scaling law it claims to extend ~50×
- [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] — the fork DYNA-2 pushes to its human-only extreme
- [[Latest Papers|Latest-Papers]] — the tracker this is filed under (with the same unverified-claim caveat)

← Back to [[Latest Papers|Latest-Papers]] · [[Home]] · [[Reviews]]
