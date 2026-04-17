# What Can RL Bring to VLA Generalization? — An Empirical Study

> **Venue:** NeurIPS 2025 · **arXiv:** [2505.19789](https://arxiv.org/abs/2505.19789) · **Project:** https://rlvla.github.io/
> **Category:** RL for VLA

## Approach diagram

```mermaid
flowchart TB
  Base[Pretrained VLA: OpenVLA / π0 / etc.] --> Fork{RL algorithm}
  Fork -- PPO --> PPOres[✅ Best empirical result]
  Fork -- DPO --> DPOres[❌ Lags on execution-robustness]
  Fork -- GRPO --> GRPOres[❌ Lags on semantic generalization]
  PPOres --> Gen[Semantic + execution-<br/>robustness generalization]
```

## Problem
By NeurIPS 2025, the RL-for-VLA toolbox had exploded — DPO, GRPO, RECAP, residual-RL, R1-style — but nobody had run a **controlled head-to-head** asking: *if you just want your VLA to generalize better, which RL algorithm actually works?*

## Method
Fixed VLA backbones, fixed evaluation suites, swap the RL algorithm. Evaluates two generalization axes:
- **Semantic generalization** — novel instructions / object categories.
- **Execution robustness** — perturbed environments, new initial conditions.

Tested algorithms: PPO, DPO, GRPO (and variants), each with careful hyperparameter search.

## Results
- **PPO wins on both axes** — semantic and execution-robustness generalization.
- DPO and GRPO underperform PPO despite their popularity in LLM-RL.
- Provides a recipe for efficient PPO-VLA (rollout batching, advantage normalization, learning-rate schedules).

## Significance
The **first empirical answer to "what RL algorithm should I use for VLA?"** Published into a landscape where GRPO had been riding the R1-wave in LLMs but hadn't been systematically tested on VLA generalization.

Informs every ICLR 2026 RL-for-VLA paper:
- [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]] picks PPO (and extends the recipe).
- [[Embodied-R1|ICLR-2026-Embodied-R1]] uses GRPO-style for reasoning tokens specifically.
- [[VLA-RFT|ICLR-2026-VLA-RFT]] uses PPO in a world-model.
- [[RL Tokens|ICLR-2026-RL-Tokens]] uses PPO on a compact actor/critic.

## Links
- arXiv: https://arxiv.org/abs/2505.19789
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/115842
- Project page: https://rlvla.github.io/

## Related pages
- [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]] · [[RL Tokens|ICLR-2026-RL-Tokens]] · [[VLA-RFT|ICLR-2026-VLA-RFT]] (PPO descendants)
- [[Embodied-R1|ICLR-2026-Embodied-R1]] (GRPO-for-reasoning)
- [[RL for VLA|RL]]

← Back to [[NeurIPS-2025]]
