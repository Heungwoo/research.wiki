# UniVLA / Unified VLA — Native Multimodal VLA at 8.5B Parameters

> **Venue:** ICLR 2026 · **OpenReview:** PklMD8PwUy
> **Category:** VLA Architecture
> **Trend tag:** Trend 4 (scale)

## Approach diagram

```mermaid
flowchart LR
  V[Vision tokens] --> S[Single interleaved token stream]
  L[Language tokens] --> S
  A[Action tokens] --> S
  S --> M[8.5B-param native multimodal model<br/>autoregressive over the stream]
  M --> Pred[Next token prediction<br/>could be vision/language/action]
  M --> WM[Post-training:<br/>world-model objective<br/>learn to predict future video]
```

## Problem
Most VLAs are built by **bolting** an action head onto a pretrained VLM and jointly fine-tuning. This "retrofit" approach treats action modeling as a second-class citizen — the action head's parameters are small relative to the backbone, and it is added late.

## Method
Native multimodal model trained from scratch (or aggressively continued from a VLM base). Vision, language, and action are autoregressively modeled as a **single interleaved token stream**. **8.5B parameters**, action treated as a first-class modality from pretraining onward. A **post-training world-model stage** — learning to predict future video — captures causal dynamics from video data.

## Results
Strong performance across manipulation benchmarks; capabilities improve cleanly with scale.

## Significance
The most committed "**action is a first-class modality**" architecture in 2026, and the clearest 8.5B-parameter VLA in the open literature. Native-multimodal philosophy contrasts directly with [[π0.6|ICLR-2026-pi06]]'s "VLM + separate flow-matching expert" design — sets up a **scale-vs-modularity** debate for 2026–2027.

## Links
- OpenReview: https://openreview.net/forum?id=PklMD8PwUy

## Related pages
- [[π0.6|ICLR-2026-pi06]] (modular contrast)
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] (different unification path)

← Back to [[ICLR-2026]]
