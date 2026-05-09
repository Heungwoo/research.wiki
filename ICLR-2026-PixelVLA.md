# PixelVLA — Pixel-level Understanding + Multimodal Prompting

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Perception / prompting
> **Trend tag:** Pixel-level grounding · visual prompting

## Approach diagram

```mermaid
flowchart LR
  Img[Image] --> Enc[Multiscale pixel-aware encoder]
  VP[Visual prompts<br/>clicks, masks] --> VPE[Visual prompting encoder]
  T[Text prompt] --> LM[VLA backbone]
  Enc --> LM
  VPE --> LM
  LM --> A[Action]
```

*See Figure 1 of the original paper for the authors' own architecture diagram (link below).*

## Problem
Current VLAs (i) lack **pixel-level scene understanding** — they reason at coarse patch granularity and miss fine spatial detail — and (ii) depend almost entirely on **text prompts**, limiting flexibility when a user wants to specify "this object" by clicking or masking it. PixelVLA targets both.

## Method
A **visuomotor instruction-tuning framework** combining a **multiscale pixel-aware encoder** with a **visual prompting encoder**, so the model accepts text *and* visual cues (clicks, regions, masks). To train it, the authors built a **two-stage automated annotation pipeline** that adds pixel-level annotations to existing robot data, producing **Pixel-160K**.

## Results
Across three standard VLA benchmarks, manipulation success rate improves by **10.1%–28.7% over OpenVLA**, while requiring only **1.5% of OpenVLA's pretraining cost**. Specific per-benchmark splits are (not stated in abstract). Dataset and code planned for open release.

## Significance
Reframes "what a VLA sees" from patch tokens to **pixel-level structure** and "how a user instructs it" from text-only to **multimodal prompts**. Connects to the wider 2026 trend of grounding-aware VLAs ([[Embodied R1|ICLR-2026-Embodied-R1]], [[OmniSAT|ICLR-2026-OmniSAT]]) and is positioned as an *efficient* alternative — orders of magnitude less pretraining than OpenVLA-style scaling.

## Links
- OpenReview: https://openreview.net/forum?id=7M6ryCABIc

## Related pages
- [[Embodied R1|ICLR-2026-Embodied-R1]]
- [[OmniSAT|ICLR-2026-OmniSAT]]
- [[InstructVLA|ICLR-2026-InstructVLA]]

← Back to [[ICLR-2026]]
