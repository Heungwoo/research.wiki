# HALO: A Unified VLA Model for Embodied Multimodal Chain-of-Thought Reasoning — joint text, visual foresight, and action

> **Venue:** ICML 2026 (Poster)
> **Category:** Reasoning
> **Affiliations:** HKUST
> **Traction (2026-06-09):** 2 citations (arXiv preprint)

## Problem
VLA models perform well on robotic manipulation but struggle in long-horizon or out-of-distribution scenarios because they lack explicit mechanisms for multimodal reasoning and for anticipating how the world evolves under action. Recent works add textual chain-of-thought or visual subgoal prediction, but none offer a unified, human-like framework that jointly handles textual reasoning, visual foresight, and action prediction.

## Method
- Proposes **HALO**, a unified VLA model enabling **embodied multimodal chain-of-thought (EM-CoT)** reasoning.
- EM-CoT runs as a sequential process: textual task reasoning → visual subgoal prediction for fine-grained guidance → EM-CoT-augmented action prediction.
- Instantiated with a **Mixture-of-Transformers (MoT)** architecture that decouples semantic reasoning, visual foresight, and action prediction into specialized experts while allowing seamless cross-expert collaboration.
- Introduces an automated pipeline to synthesize EM-CoT training data, paired with a carefully crafted training recipe to enable learning at scale.

## Results
HALO achieves superior performance in both simulated and real-world environments, **surpassing baseline policy π₀ by 34.1% on RoboTwin benchmark**. All proposed training-recipe and EM-CoT design components improve task success rate, and HALO generalizes strongly under aggressive unseen environmental randomization.

## Significance
HALO unifies the three threads that 2026 VLA research has pursued separately — language CoT, visual subgoal prediction, and action generation — into a single MoT model with explicit expert specialization. Tying reasoning to visual foresight before acting is a promising path to robustness in long-horizon and OOD manipulation, where reactive policies typically degrade.

## Links
- arXiv: [2602.21157](https://arxiv.org/abs/2602.21157)
- ICML 2026: https://icml.cc/virtual/2026/poster/61922

← Back to [[ICML-2026]]
