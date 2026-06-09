# A Generalist Pair-wise Progress Critic Model for Vision-Language-Action Robots — VLAC, a unified action-critic for real-world RL

> **Venue:** ICML 2026 (Poster)
> **Category:** RL for VLA
> **Affiliations:** Shanghai AI Laboratory (InternRobotics)
> **Traction (2026-06-09):** ★306 GitHub

## Problem
Recent Vision-Language-Action (VLA) models have significantly improved robotic perception and manipulation, but they still struggle to adapt in dynamic, open-ended real-world environments due to a lack of reliable task-progress feedback and improvement mechanisms. Without a dependable progress signal, real-world reinforcement learning lacks a dense, trustworthy reward.

## Method
- Proposes **VLAC**, a generalist Vision-Language Action-Critic model that integrates both human and robot data and unifies action policy and task-progress critic within a **single autoregressive architecture**.
- Introduces a scalable, generalizable **pair-wise progress understanding** approach that predicts the *delta* of task progress between two steps in a trajectory and generates correct actions to complete the task.
- Trains on large-scale, multi-source human, robot, and general vision-language data to build a generalist.
- Deploys **reinforcement learning** where VLAC autonomously evaluates task progress to provide **intrinsic rewards**.

## Results
The abstract reports that VLAC generalizes effectively across diverse tasks and environments, leveraging its pair-wise progress understanding to provide reliable dense rewards, robust action generation, and significant improvements in real-world reinforcement learning. No single headline metric is given in the abstract.

## Significance
VLAC addresses one of the hardest practical problems in deploying VLAs: getting a dense, reliable reward for online learning in the real world. By folding the progress critic into the same autoregressive backbone as the action policy and learning progress as a pair-wise delta, it offers a self-contained way to bootstrap real-world RL without external reward engineering — a notable step in the 2026 push toward VLAs that improve autonomously after deployment.

## Links
- ICML 2026: https://icml.cc/virtual/2026/poster/62270
- Code: [InternRobotics/VLAC](https://github.com/InternRobotics/VLAC)

← Back to [[ICML-2026]]
