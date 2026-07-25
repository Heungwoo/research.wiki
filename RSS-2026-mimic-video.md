# mimic-video — Video-Action Models for Generalizable Robot Control Beyond VLAs

> **Venue:** RSS 2026 (Imitation Learning session) · **Authors:** Jonas Pai, Liam Achenbach, Oliver Sanchez, Stefanos Charalambous, … Oier Mees, Elvis Nava (mimic robotics / ETH lineage)
> **Category:** Video-action model (VAM) — alternative backbone class to VLAs
> **Trend tag:** RSS 2026 thread 3 — video/world models vs the VLA backbone

*Compiled from the verified RSS 2026 abstract.*

## Problem
VLA backbones are pretrained on **static, disconnected web data** — semantically rich but "blind to physical causality." The policy must therefore infer dynamics and temporal dependencies entirely from robot trajectories, creating an unsustainable expert-data burden.

## Method
- **Video-Action Model (VAM):** pair a pretrained **Internet-scale video model** (which captures semantics *and* visual dynamics jointly) with a **flow-matching action decoder** conditioned on its latent representations.
- The decoder functions as an **inverse dynamics model (IDM)**: the video model produces latent video-space action plans; the IDM translates them into low-level robot actions.
- Division of labor: pre-training handles physics + semantics; robot data only has to teach low-level control.

## Results (as reported)
- State-of-the-art on simulated and real-world manipulation benchmarks.
- **10× sample efficiency** and **2× convergence speed** vs traditional VLA architectures.

## Significance
The cleanest statement of the **VAM thesis** at RSS 2026 — that the right pre-training substrate for control is video, not vision-language. It converges with [[LDA-1B|RSS-2026-LDA-1B]] (dynamics in latent space), [[Cosmos-Policy|ICLR-2026-Cosmos-Policy]] (fine-tune a video model into a policy), and the WAM line ([[Review-WAM-vs-VLA-Robustness]]), and pressures the [[VLM4VLA|Review-VLM4VLA]] question from the other side: if the vision encoder is the VLA bottleneck, a video-dynamics encoder may be the fix. The plan-in-video-latents + IDM decomposition is also the policy-side mirror of [[Qwen-RobotWorld|Review-Qwen-RobotWorld]]'s generation-side stack.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
