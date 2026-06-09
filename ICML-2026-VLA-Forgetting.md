# Pretrained VLAs are Surprisingly Resistant to Forgetting — Continual learning in large VLAs

> **Venue:** ICML 2026 (Oral)
> **Category:** Analysis-Insight
> **Affiliations:** UT Austin; KAIST; Microsoft
> **Traction (2026-06-09):** 4 citations (arXiv preprint)

## Problem
Continual learning, acquiring new skills over time without catastrophically forgetting old ones, is a long-standing challenge in robot policy learning. Prior work studied it mostly on small behavior cloning (BC) policies trained from scratch. How modern large-scale pretrained Vision-Language-Action (VLA) models behave under continual learning remained underexplored.

## Method
- Empirical study comparing continual-learning dynamics of large pretrained VLAs against smaller BC policy models trained from scratch.
- Applies simple **Experience Replay (ER)** at varying replay-buffer sizes and measures forgetting and forward learning.
- Analyzes the role of pretraining in downstream continual-learning performance.
- Probes whether degraded skills are truly forgotten by testing recovery through finetuning.

## Results
Pretrained VLAs are remarkably resistant to forgetting compared with smaller policies trained from scratch. Simple Experience Replay works surprisingly well, **sometimes achieving zero forgetting even with a small replay data size**. Pretraining is critical: large pretrained models mitigate forgetting with small replay buffers while keeping strong forward-learning ability. Crucially, VLAs retain relevant prior-task knowledge despite performance dips during new-task learning, enabling rapid recovery of seemingly forgotten skills via finetuning. The abstract reports these as qualitative findings rather than a single benchmark number.

## Significance
This is an insight/analysis paper: its value is the evidence that large-scale pretraining fundamentally changes continual-learning dynamics for robot policies. It suggests that the elaborate anti-forgetting machinery developed for small from-scratch policies may be unnecessary for VLAs, where simple replay suffices. In the 2026 landscape, where VLAs are increasingly deployed as continually-updated generalist policies, this reframes continual learning as a far more tractable problem than the prior literature assumed.

## Links
- arXiv: [2603.03818](https://arxiv.org/abs/2603.03818)
- ICML 2026: https://icml.cc/virtual/2026/oral/71117

← Back to [[ICML-2026]]
