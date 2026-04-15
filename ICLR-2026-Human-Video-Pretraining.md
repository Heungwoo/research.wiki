# Vision-Language-Action Pretraining from Large-Scale Human Videos

> **Venue:** ICLR 2026 · **OpenReview:** nmW77spR1I
> **Category:** Data / Training
> **Trend tag:** Trend 5

## Approach diagram

```mermaid
flowchart LR
  IW[In-the-wild human videos<br/>NO action labels] --> ID[Inverse-dynamics-style<br/>pretraining objective]
  L[Language captions] --> ID
  ID --> VLA[Pretrained VLA<br/>has learned action-prediction<br/>without explicit action labels]
  VLA --> Small[Small downstream<br/>action-grounding stage]
  Small --> Robot[Real-robot deployment]
```

## Problem
Even [[EgoDex|ICLR-2026-EgoDex]] requires specialized hardware and participant cooperation. Existing in-the-wild human video is vastly more abundant but lacks paired action labels. Previous attempts to pretrain VLAs on unlabeled human video gave only visual features, not action-prediction capability.

## Method
A pretraining objective that **does not require action labels**: an **inverse-dynamics-style loss** where the model learns to predict motion from visual change, combined with language conditioning. After large-scale pretraining on raw human video, a small downstream action-grounding stage adapts the model to emit real robot actions.

## Results
Strong downstream manipulation performance after **minimal** action-supervised fine-tuning, matching or exceeding baselines that used substantially more teleop data during pretraining.

## Significance
Validates "**pretrain from raw human video**" as a credible foundation-policy pipeline. Combined with [[EgoDex|ICLR-2026-EgoDex]] and [[RoboCasa365|ICLR-2026-RoboCasa365]], completes a three-way shift in where pretraining data comes from: **expensive teleop → egocentric + synthetic + in-the-wild human video**.

## Links
- OpenReview: https://openreview.net/forum?id=nmW77spR1I

## Related pages
- [[EgoDex|ICLR-2026-EgoDex]]
- [[RoboCasa365|ICLR-2026-RoboCasa365]]

← Back to [[ICLR-2026]]
