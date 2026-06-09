# LangForce: Bayesian Decomposition of VLA Models via Latent Action Queries — closing the language-grounding gap

> **Venue:** ICML 2026 (Poster)
> **Category:** Analysis-Insight
> **Affiliations:** ZGC-EmbodyAI (Zhongguancun Academy)
> **Traction (2026-06-09):** ★65 GitHub · 10 citations (arXiv preprint)

## Problem
Vision-Language-Action (VLA) models often fail to generalize to new instructions or complex multi-task scenarios. LangForce identifies a concrete pathology in current training paradigms: goal-driven data collection creates a dataset bias in which language instructions are highly predictable from visual observations alone. This makes the conditional mutual information between instructions and actions vanish — a phenomenon the authors term **Information Collapse** — causing models to degenerate into vision-only policies that ignore the language constraint.

## Method
- Enforces instruction following via **Bayesian decomposition** of the policy.
- Introduces learnable **Latent Action Queries** to build a dual-branch architecture that estimates both a vision-only prior p(a|v) and a language-conditioned posterior π(a|v,ℓ).
- Optimizes the policy to **maximize the conditional Pointwise Mutual Information (PMI)** between actions and instructions.
- This objective penalizes the vision shortcut and rewards actions that explicitly explain the language command.

## Results
Extensive experiments across three benchmarks show substantial gains, including an **11.3% improvement on the OOD SimplerEnv benchmark**, validating LangForce's ability to robustly ground language in action.

## Significance
LangForce reframes a widely observed but under-diagnosed VLA failure — policies quietly ignoring language — as a measurable information-theoretic problem (Information Collapse) and supplies a principled training objective to fix it. As 2026 VLA work pushes toward broad instruction following and multi-task generalization, the PMI-maximizing dual-branch recipe offers a lightweight, architecture-agnostic lever for restoring genuine language conditioning rather than relying on visual shortcuts.

## Links
- arXiv: [2601.15197](https://arxiv.org/abs/2601.15197)
- ICML 2026: https://icml.cc/virtual/2026/poster/65457
- Code: [ZGC-EmbodyAI/LangForce](https://github.com/ZGC-EmbodyAI/LangForce)

← Back to [[ICML-2026]]
