# DreamDojo: A Real-Time Robot World Model from Large-Scale Human Videos — a foundation world model distilled to real-time

> **Venue:** ICML 2026 (Poster)
> **Category:** World Model
> **Affiliations:** NVIDIA; HKUST; UC Berkeley; UW; Stanford; KAIST
> **Traction (2026-06-09):** ★923 GitHub · 42 citations (arXiv preprint)

## Problem
Being able to simulate the outcomes of actions across varied environments would accelerate development of generalist agents at scale, but modeling these world dynamics — especially for dexterous robotic tasks — is hard because of limited data coverage and scarce action labels. Existing world models struggle to generalize to open-world, contact-rich interactions and rarely run fast enough for interactive use.

## Method
- Introduces **DreamDojo**, a foundation world model that learns diverse interactions and dexterous controls from **44k hours of egocentric human videos** — described as the largest video dataset to date for world model pretraining, spanning a wide range of daily scenarios with diverse objects and skills.
- To address the scarcity of action labels, it introduces **continuous latent actions** as unified proxy actions, enhancing interaction-knowledge transfer from unlabeled video.
- Post-trains on small-scale target robot data, after which the model shows strong physics understanding and precise action controllability.
- Devises a **distillation pipeline** that accelerates the model to real-time speed and improves consistency to the context.
- Enables downstream applications including live teleoperation, policy evaluation, and model-based planning.

## Results
The distillation pipeline accelerates DreamDojo to **real-time performance at 10.93 FPS**. Systematic evaluation on multiple challenging out-of-distribution (OOD) benchmarks verifies the method's significance for simulating open-world, contact-rich tasks. The abstract reports the FPS figure as its primary quantitative result and does not enumerate task-success numbers.

## Significance
DreamDojo pushes robot world models toward the scale and speed needed for practical use: pretraining on tens of thousands of hours of human video sidesteps the action-label bottleneck via latent proxy actions, and the distillation to ~11 FPS makes the model usable for interactive teleoperation and online planning rather than offline rollouts only. It exemplifies the 2026 trend of treating large-scale human video as the substrate for general-purpose, controllable robot simulators.

## Links
- arXiv: [2602.06949](https://arxiv.org/abs/2602.06949)
- ICML 2026: https://icml.cc/virtual/2026/poster/65193
- Code: [NVIDIA/DreamDojo](https://github.com/NVIDIA/DreamDojo)

← Back to [[ICML-2026]]
