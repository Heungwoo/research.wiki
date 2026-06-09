# Latent Reasoning VLA: Latent Thinking and Prediction for Vision-Language-Action Models — internalizing CoT into continuous latent space

> **Venue:** ICML 2026 (Poster)
> **Category:** Reasoning
> **Affiliations:** Tsinghua; PKU; USTC
> **Traction (2026-06-09):** ★67 GitHub · 7 citations (arXiv preprint)

## Problem
Vision-Language-Action (VLA) models benefit from Chain-of-Thought (CoT) reasoning, but existing approaches incur high inference overhead and rely on discrete reasoning representations that mismatch continuous perception and control. The cost of generating explicit reasoning text at inference makes CoT-based VLAs impractical for real-time robotic control.

## Method
- Presents **LaRA-VLA**, which performs reasoning and prediction within a **continuous latent space** rather than generating explicit reasoning text.
- Employs a **staged (curriculum) training strategy** that moves from explicit textual and visual reasoning supervision toward latent representations, then adapts these for action generation.
- Internalizes multi-modal CoT into latent reasoning so that explicit CoT generation is removed at inference time, preserving the gains of reasoning while cutting its cost.
- Introduces two new datasets: **LIBERO-LaRA** and **Bridge-LaRA**.

## Results
LaRA-VLA demonstrates superior performance compared to existing VLA methods while achieving **up to a 90% reduction in inference latency compared to explicit CoT-based VLA approaches**, making it suitable for real-time robotic control tasks.

## Significance
LaRA-VLA targets the central tension in reasoning-augmented VLAs: CoT improves decision quality but its token-by-token generation is too slow for control loops. By moving reasoning into continuous latent space and training a curriculum that distills explicit CoT into latent thinking, it keeps the reasoning benefit while slashing latency — a direct contribution to the 2026 effort to make reasoning VLAs deployable at real-time rates.

## Links
- arXiv: [2602.01166](https://arxiv.org/abs/2602.01166)
- ICML 2026: https://icml.cc/virtual/2026/poster/64290
- Code: [LoveJu1y/LaRA-VLA](https://github.com/LoveJu1y/LaRA-VLA)

← Back to [[ICML-2026]]
