# OAT — Ordered Action Tokenization

> **Venue:** RSS 2026 (Imitation Learning session) · **Authors:** Chaoqi Liu, Xiaoshen Han, Jiawei Gao, Yue Zhao, Haonan Chen, Yilun Du (UIUC / MIT lineage)
> **Category:** Action tokenization for autoregressive policies
> **Trend tag:** RSS 2026 thread 7 — action representation & inference mechanics

*Compiled from the verified RSS 2026 abstract.*

## Problem
Autoregressive policies need discrete action tokens, but current schemes fail one way or the other: analytical discretizers (à la FAST) produce prohibitively long sequences; learned latent tokenizers lack the structure next-token prediction wants.

## Method
Three stated desiderata — **high compression, total decodability, left-to-right causal order** — met by a learned tokenizer combining:
- **Transformer with registers** + **finite scalar quantization (FSQ)** over action chunks;
- **Ordering-inducing training mechanisms** that make the token sequence causally ordered — so earlier tokens carry coarse action content and later tokens refine it;
- **Prefix-based detokenization**: decode any prefix into a valid (coarser) action — an **anytime trade-off between inference cost and action fidelity**.

## Results (as reported)
- Across **20+ tasks over four simulation benchmarks and real-world settings**, AR policies with OAT consistently beat prior tokenization schemes **and diffusion-based baselines**, with greater inference-time flexibility.

## Significance
A pointed counter-timing: the same conference's [[LBM study|RSS-2026-LBM-Cotraining-Study]] reconfirms that discrete action tokens don't help *as a co-training signal* — while OAT argues they can win *as the primary action representation* if the token space is properly ordered. The anytime prefix-decoding property is genuinely new for action tokenizers (a compute-quality dial diffusion heads lack), and the ordered-FSQ recipe is a direct upgrade candidate for every Cat-A autoregressive VLA in [[Review-VLA-Architecture]]. Whether ordered tokens revive the AR-policy line against flow matching is now a live question.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
