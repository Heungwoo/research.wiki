# DataMIL — Datamodel-Based Data Selection for Imitation Learning

> **Venue:** ICLR 2026
> **Category:** Data · Imitation learning
> **Trend tag:** Policy-aware data curation
> **Affiliations:** UT Austin, MIT, Stanford, Amazon (Dass, Khaddaj, Engstrom, Madry, Ilyas, Martín-Martín)

## Approach diagram

```mermaid
flowchart LR
  Big[Prior dataset D<br/>e.g. OXE, LIBERO-90, MetaWorld replay] --> Cluster[Cluster into sub-trajectories<br/>length 15 / 30 / full traj.]
  Cluster --> DM{Datamodel estimator}
  DM -->|regression| Reg[Train m subset policies,<br/>regress proxy loss on subset masks]
  DM -->|metagradient| Meta[Differentiable through SGD<br/>Engstrom et al. 2025]
  Reg --> Tau[Per-cluster scores τzi]
  Meta --> Tau
  Spec[Target demos D_target<br/>≈ 5–50 per task] --> Proxy[Surrogate loss<br/>negative BC loss on held-out target]
  Proxy --> DM
  Tau --> Sel[Select top-x% positive-influence clusters → D_sel]
  Sel --> Co[Co-train policy:<br/>α from D_target, 1−α from D_sel]
  Co --> Pol[Octo / MLP policy]
```

## Problem
Pretraining on large robot datasets helps generalist policies but often **hurts** specialized-task performance when naively combined with task-specific data. Standard heuristics — semantic, visual, motion-flow, or state-action similarity filters — operate on human notions of quality and do not reliably identify which prior-data samples actually help the downstream policy. The paper formulates this as the optimization

```
arg max_{D' ⊂ D}  M(A(D'))
```

where `A` is a fixed imitation-learning algorithm and `M` is a target metric (typically rollout success rate). Exhaustive search is infeasible — every evaluation requires a full training run plus real-world rollouts.

## Detailed Method

### 1. Datamodels framework
DataMIL adapts the **datamodels paradigm** (Ilyas et al., 2022; Park et al., 2023) to robotics. A datamodel is a function `f̂: 2^D → R` that predicts model performance given a training subset, without actually running training. The paper considers **linear datamodels**

```
f̂(D') = Σ_{zi ∈ D'} τ(zi)
```

so each training example gets a scalar attribution `τ(zi)`. Two estimators are explored:

- **Regression estimator** (Eq. 3 in paper): sample `m` random subsets `Dj ⊂ D`, train a policy on each, evaluate the metric to obtain `Mj`, then solve a linear least-squares regression of `Mj` on subset-membership masks.
- **Metagradient estimator** (Engstrom et al., 2025): parameterize the dataset by a continuous weight vector `w ∈ [0,1]^n`, Taylor-expand `M(A(w)) ≈ M(A(w0)) + ∇w M(A(w0))^T (w − w0)`, and compute the influence `I = ∇w M(A(w0))` exactly by differentiating through SGD using step-wise auto-differentiation. Each `Ii` becomes a coefficient.

### 2. The surrogate (proxy) metric
The true target `M` is success rate via rollouts — non-differentiable and expensive. DataMIL replaces it with a differentiable **proxy** computed entirely on a held-out target set `D_target`:

```
M̂(π, D_target) = (1/|D_target|) Σ_{(s,a) ∈ D_target} −L_BC(π(s), a)
```

For Gaussian MLP policies (MetaWorld) `L_BC` is NLL or L1 loss; for Octo's diffusion head (LIBERO, OXE) it is the standard denoising score-matching loss. Empirically L1 works best with the regression estimator and NLL with the metagradient estimator.

A **state-weighted variant** doubles the loss weight `w(s,a) = 2` for "pre-grasp" states in LIBERO; default is `w=1`.

### 3. Robotics-specific adaptations
- **Clustering.** Per-sample influences are noisy (each example seen few times during training). DataMIL groups examples into temporal clusters — sub-trajectories of length 15 by default for LIBERO; full trajectories for OXE; horizon `H = 50` windows for MetaWorld baselines. Optimal granularity scales inversely with dataset size.
- **Distribution shift.** Datamodels trained purely on prior data degrade when the target domain differs in lighting, camera, or embodiment. For OXE (real world) DataMIL splits `D_target` in half — one half mixed into the datamodel-estimation training set, the other half reserved for the proxy. Skipped in MetaWorld and LIBERO since prior and target distributions match.

### 4. Selection and co-training
Top-`x%` of clusters by attribution form `D_sel`. The downstream policy is co-trained: each minibatch draws from `D_target` with probability `α` and from `D_sel` with `1−α`. Authors use `α = 0.5`, `x = 10%` as defaults.

## Comprehensive Results

### MetaWorld (50 tasks, MLP policy)
Prior dataset = 4,000 scripted-expert episodes (350K env steps) + multi-task SAC replay (suboptimal trajectories at ~21% expert success). Each task uses 5 expert demos as `D_target` and selects 10% of the prior data with the regression estimator.

| Method | Avg success over 50 tasks |
|--------|---------------------------|
| Target-Only | low (near zero) |
| All-Data | ~baseline |
| State Retrieval (SR) | weak |
| Action Retrieval (AR) | weak |
| Behavior Retrieval (BR) | moderate |
| **DataMIL** | **+10% over best baseline** |

In the proxy validation experiment on `pick-place-wall`, DataMIL with proxy metric achieves **~7× higher success than All-Data** while Target-Only fails almost entirely. Without goal-conditioning, DataMIL still beats the best baseline by 10% but absolute scores drop across all methods.

### LIBERO-10 (Octo diffusion policy)
Prior = LIBERO-90 (4,500 human teleop demos, 50 per task). Target = 10 LIBERO-10 long-horizon tasks. Sub-trajectory clustering (length 15), metagradient estimator, top-10% selection.

| Task | Target-Only | All-Data | AR | BR | Flow | STRAP | DataMIL |
|------|-------------|----------|----|----|------|-------|---------|
| Soup-Sauce | 13.2 | 20.0 | 32.8 | 38.0 | 50.0 | 33.2 | **39.2** |
| Cream-Butter | 27.6 | 35.2 | 39.6 | 41.2 | 47.2 | 20.0 | 50.4 |
| Stove-Moka | 27.4 | 24.0 | 31.2 | 30.4 | 33.2 | 43.6 | 40.4 |
| Bowl-Cabinet | 48.8 | 65.6 | 62.8 | 73.6 | 69.2 | 77.2 | 72.4 |
| Mug-Mug | 0.4 | 2.0 | 4.8 | 2.0 | 6.4 | 5.2 | 0.8 |
| Book-Caddy | 51.2 | 58.4 | 65.2 | 76.8 | 69.2 | 83.2 | 82.4 |
| Mug-Pudding | 2.0 | 2.4 | 5.6 | 8.4 | 5.8 | 10.8 | 4.8 |
| Soup-Cheese | 11.2 | 22.0 | 29.3 | 35.2 | 26.8 | 35.2 | 36.0 |
| Moka-Moka | 5.6 | 12.0 | 4.8 | 15.2 | 7.6 | 6.8 | 12.0 |
| Mug-Microwave | 27.6 | 35.6 | 29.2 | 43.2 | 38.8 | 34.4 | 39.2 |
| **LIBERO Avg** | 21.5 | 27.72 | 30.52 | 36.4 | 35.42 | 34.96 | **37.76** |

(All numbers are mean ± std over 5 seeds in the paper; see Table 1 of the paper.) Note that on LIBERO's clean single-view structure, similarity baselines are competitive — STRAP with the authors' relaxed retrieval (top sub-trajectories until 10% of prior data, vs. STRAP's original 100 segments) jumps from 24.72% to 34.96%. DataMIL still wins on average.

### OXE (real robot, Octo)
4 tasks across 2 embodiments: `Franka-Ball`, `Franka-Pouch`, `Tiago-Sink`, `Droid-Multitask` (3 sub-tasks: bread-in-bowl, napkin-in-drawer, open-drawer). Subsets OXE-13 / OXE-23 / OXE-24 from Octo's training collections. Tiago is **never seen in prior data**.

| Task | Target-Only | Random | AR | BR | Flow | STRAP | DataMIL |
|------|-------------|--------|----|----|------|-------|---------|
| Franka-Ball | 21.4 | 35.7 | 50.0 | 28.6 | 57.1 | 50.0 | 70.0 |
| Franka-Pouch | 17.6 | 39.4 | 41.2 | 35.3 | 29.4 | 70.6 | 41.7 |
| Tiago-Sink | 33.3 | 40.0 | 46.2 | 46.2 | 38.5 | 64.1 | 40.0 |
| Droid-Drawer | 0.0 | 0.0 | 0.0 | 20.0 | 70.0 | 55.0 | 75.0 |
| Droid-Bread | 4.2 | 33.3 | 20.8 | 0.0 | 41.7 | 16.7 | 41.7 |
| Droid-Napkin | 25.0 | 45.0 | 40.0 | 45.0 | 40.0 | 35.0 | 65.0 |
| Droid-Multitask avg | 9.4 | 26.6 | 20.3 | 20.3 | 50.0 | 34.4 | 59.4 |
| **Real Avg** | 20.4 | 30.9 | 28.6 | 11.8 | 35.9 | 17.6 | 43.6 |

DataMIL is best on average and dominates on the harder cross-embodiment / multi-task settings. On Franka-Pouch, STRAP's visual similarity wins because the target distribution is closer to a single OXE source.

### Qualitative findings
- For Tiago-Sink (unseen embodiment), DataMIL's most-selected datasets are RT-1, BC-Z, and Bridge — visually different but sharing **table-top ego-perspective** semantics.
- DataMIL spreads selection across many source datasets; AR / Flow / BR concentrate on a single source (e.g., AR pulls 80%+ from RT-1 on Tiago-Sink).
- High- and low-ranked samples often *look* similar — supporting the data-attribution intuition that harmful samples differ from helpful ones in subtle action/label structure rather than appearance.

## Ablation Studies

LIBERO-5 ablation suite (5 seeds):

- **Selection percentage (Fig. 13a).** At 5% and 10% selection budgets DataMIL substantially beats BR and Flow; at ≥20% the gap narrows because all methods include most useful data eventually.
- **Cluster size (Fig. 13b).** Length-15 sub-trajectories beat length-30 and full-trajectory clustering on LIBERO (more precise selection).
- **Co-training ratio α (Fig. 13c).** α = 0.5 is optimal; lower α underweights target, higher α throws away the curated prior.
- **All-Data with longer training.** 1×, 2×, 4× steps yield 43.36 / 44.13 / 38.40 — no consistent benefit, and excess training overfits.
- **Datamodel estimator quality (Fig. 2 on `pick-place-wall`).** DM-rollouts (true success target) ≈ DataMIL-rg (proxy + regression) > DataMIL-meta (proxy + metagradient). The proxy incurs only marginal drop versus rollouts; metagradient incurs further small drop but is far cheaper.

## Limitations (as stated by authors)
1. **Compute cost.** Even with metagradient estimation, datamodel training costs several times more than training the policy on all data (App. G); proxy models (Khaddaj et al., 2025) are listed as the path forward.
2. **Hyperparameter intuition.** Target-set size, cluster granularity, and selection percentage lack principled selection rules; the paper's choices are empirical.
3. **Single-task focus.** Most experiments target single tasks; Droid-Multitask is the only multi-task evaluation. Truly large-scale multi-task selection is open.

## Significance & Positioning

Data selection becomes **policy-aware** rather than feature-aware — the policy itself defines which samples are useful. This is a different axis from:

- [[LBM Co-training Study (TRI)|ICLR-2026-LBM-Cotraining]] (asks **how much** prior data to mix, not **which** subset).
- Visual / motion / state-action similarity baselines like **STRAP**, **FlowRetrieval**, **BehaviorRetrieval** which all encode hand-crafted notions of relevance.
- Concurrent **CUPID** (Agia et al., 2025) which uses a policy-gradient influence measure but requires online rollouts; DataMIL is fully offline.

DataMIL's main provenance is the datamodels line (Ilyas et al., 2022; Park et al., 2023; Engstrom et al., 2025) — this is the first paper to bring exact metagradient datamodel estimation to imitation learning. It's a practical recipe for the increasingly common workflow of fine-tuning a generalist policy (Octo, π0, OpenVLA) on a narrow target task using a giant heterogeneous prior dataset (OXE-scale): instead of "use all of OXE" or "use a similarity-filtered slice," score each cluster by its differentiable contribution to your held-out target loss.

## Links
- OpenReview: <https://openreview.net/forum?id=AcTsKglDdh>
- PDF: <https://openreview.net/pdf?id=AcTsKglDdh>

## Related pages
- [[LBM Co-training Study (TRI)|ICLR-2026-LBM-Cotraining]]
- [[Hybrid Training|ICLR-2026-Hybrid-Training]]

← Back to [[ICLR-2026]]
