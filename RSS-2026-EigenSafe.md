# EigenSafe: A Spectral Framework for Learning-Based Probabilistic Safety Assessment

> **Venue:** RSS 2026 (Sydney, Jul 13–17) · **Session:** Imitation learning 2 · paper **#146**
> **Authors:** Inkyu Jang, Jonghae Park, Sihyun Cho, Chams Eddine Mballo, Claire Tomlin, H. Jin Kim
> **arXiv:** [2509.17750](https://arxiv.org/abs/2509.17750) · [program page](https://roboticsconference.org/program/papers/146/)

*Summary compiled from the arXiv paper (v2); all numbers quoted from the paper. Trend context: [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]].*

![Safety-filtered imitation learning on the UR3 pouring task (Figure 7 of arXiv 2509.17750, © the authors)](assets/rss26_p146.jpg)

*Figure 7 traces the learned eigenfunction ψπ during the almond-pouring task. Left: the naive behavior-cloned policy — ψπ drops sharply (A) before the actual spillage (B), showing the critic predicts failure ahead of time. Right: the safety-filtered policy (n=50 candidates, k=10) keeps ψπ high, achieving a stable grasp (D) and safe pouring (E, F).*

## Problem

Real robotic systems are stochastic (sensor noise, disturbances), so binary safe/unsafe classification is unrealistic; safety is better measured as the probability of avoiding failure over a horizon. HJ-reachability and CBF-based critics learn surrogates (value functions, barrier scores) that are not calibrated to the actual closed-loop safety probability, yielding inconsistent or overly conservative behavior.

## Method

**EigenSafe** (SNU / UC Berkeley) observes that the dynamic-programming recursion for the safety probability is a repeated application of a linear, positive, non-expansive operator (a Koopman-operator restriction). By Perron–Frobenius/Krein–Rutman theory its **dominant eigenpair** (γπ, ψπ) captures long-horizon safety: Z(t,x) ≈ c·φπ(x)·γπᵗ, so the eigenvalue γπ ∈ [0,1] is a global decay-rate metric for the closed-loop policy, and the eigenfunction ψπ(x,u) is a calibrated safety Q function over state-action pairs. The eigenpair is learned model-free from transition tuples with a power-iteration-inspired loss (eigen-equation residual plus a sup-norm normalization term), avoiding artificial discount factors. Two applications: (1) **safe RL** — SAC with the global constraint γπ ≥ γ0 converted to an equivalent local constraint E[ψπ(x′,u′)] ≥ γ0·ψπ(x,u) and enforced with state-action-dependent Lagrange multipliers; (2) **test-time safety filtering for imitation learning** — sample n candidate actions from a flow-matching BC policy and execute the one with the k-th largest ψπ (k≈n/5 avoids OOD actions).

## Results

In four Gym safe-RL environments (CheetahLow, HopperHigh, LunarLanderHard, AntBall), EigenSafe consistently sits in the upper-right of the reward-vs-time-to-failure plane compared to vanilla SAC, RESPO, and EFPPO. In the real-world food-preparation task (UR3 + Robotiq 2F-85, two RGB cameras with DINOv2 features forming a 776-d state, GELLO-teleoperated data: 150 successful + 203 failed demos), safety filtering with n=50, k=10 gives the best success/safety rates over 20 trials — exceeding both the naive BC policy and a BC policy trained only on successful demonstrations — and ψπ visibly drops before failures occur, demonstrating predictive capability.

## Significance

Replaces optimal-control surrogates with a spectrally grounded critic that is provably tied to the actual safety probability — a principled, calibrated alternative for both safe RL and post-hoc filtering of generative IL policies. The candidate-ranking filter is directly applicable to any stochastic policy (diffusion/flow VLAs included). Related wiki threads: [[Review-LBM-Cotraining]] · [[RL]].

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[RSS-2026-Papers]] · [[Home]]
