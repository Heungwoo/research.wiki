# EgoVLA — Learning VLA Models from Egocentric Human Videos

> **Venue:** CVPR 2026
> **Category:** Egocentric VLA pretraining
> **Trend tag:** Trend 5
> **Affiliations:** UCSD + UIUC + MIT + NVIDIA

## Approach diagram

```mermaid
flowchart LR
  EGO["egocentric human video"] --> POSE["wrist + hand pose<br/>extraction"]
  POSE --> ACT_SPACE["unified action space<br/>human ∪ robot"]
  ACT_SPACE --> PRE["pretrain VLA"]
  PRE --> FT["robot fine-tune"]
  FT --> POL["deployable VLA"]
```

## Problem

Human ego video is abundant; robot teleop is not. But the gap between "what a human's wrist did" and "what the robot's end-effector should do" is non-trivial: different kinematics, different gripper.

## Method

- Extract **wrist + hand pose** from egocentric human video using a pose estimator.
- Define a **unified action space** in which human wrist+hand poses and robot end-effector trajectories live together.
- **Pretrain** a VLA on human ego data in this unified action space.
- **Fine-tune** on robot demonstrations.

## Results

Improvements over from-scratch VLA training, especially in **low-robot-data regimes**. (Full numbers on the project page.)

## Significance

EgoVLA is the cleanest demonstration that **pretraining on ego video transfers to robot action prediction** — provided the action spaces are made compatible. Sister paper to [[EgoScale|CVPR-2026-EgoScale]] (which scales the data) and [[UniDex|CVPR-2026-UniDex]] (which scales across hands). Combined, the three define the 2026 ego-video manipulation-pretraining recipe.

## Links

- arXiv: [2507.12440](https://arxiv.org/abs/2507.12440)
- Project: `rchalyang.github.io/EgoVLA`

## Related pages

- [[EgoScale|CVPR-2026-EgoScale]] · [[UniDex|CVPR-2026-UniDex]]
- [[EgoDex|ICLR-2026-EgoDex]] · [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]] · [[Cross-Embodiment review|Review-Cross-Embodiment]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
