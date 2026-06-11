# VLAW: Iterative Co-Improvement of VLA Policy and World Model — bootstrapping a real-world simulator from policy rollouts

> **Venue:** ICML 2026 (Poster)
> **Category:** World Model
> **Affiliations:** Yanjiang Guo, Tony Lee, Lucy Xiaoyang Shi, Jianyu Chen, Percy Liang, Chelsea Finn (Stanford / Tsinghua)
> **Traction (2026-06):** 18 citations (arXiv)

![Real-world VLA rollouts are slow and unscalable; VLAW learns an action-conditioned world model from limited rollouts that then generates large-scale synthetic data (Figure 1 from Guo et al., 2026)](assets/VLAW_fig1_overview.png)

## Problem
Improving VLA models via online interaction is bottlenecked by the cost of real-world policy rollouts. A natural fix is to use a learned simulator — an action-conditioned video generation model — to manufacture extra rollout data. But existing world models lack the physical fidelity needed for policy improvement: trained predominantly on demonstration datasets that under-cover diverse physical interactions (especially **failure cases**), they fail to model the small but critical contact dynamics of object manipulation.

## Method
VLAW is a simple **iterative co-improvement** loop between a VLA policy and an action-conditioned video world model. Real-world rollout data improves the world model's fidelity, and the improved world model then generates synthetic rollouts that improve the policy:

- **World Model Learning with Real Roll-outs:** the policy is rolled out `K` times in the real world to form a dataset `D_real`, with each trajectory assigned a sparse success/failure reward `r ∈ {0,1}` at robot reset. Because `D_real` contains *both* successes and failures, it counters two known pathologies — **over-optimism** (training data dominated by successful demos) and **limited physical fidelity** on contact-rich/deformable dynamics.
- **World model initialization:** VLAW starts from a pretrained **Ctrl-World** diffusion-based world model (trained on the full DROID dataset) and fine-tunes it on `D_real` with the standard diffusion denoising objective.
- **Iterative policy improvement:** the grounded world model generates large-scale synthetic rollouts used to improve the VLA policy; the paper relates this loop to regularized reinforcement learning (Appendix A).

![Detailed VLAW pipeline: collect online trajectories, fine-tune the world model, then generate synthetic data for the policy (Figure 3 from Guo et al., 2026)](assets/VLAW_fig2_pipeline.png)

## Results
"39.2% absolute success rate improvement over the base policy". On the **DROID platform** (Franka Panda + Robotiq gripper, two third-person + one wrist camera) across five contact-rich task categories (stacking, opening a book, and others), VLAW improves a state-of-the-art VLA model by **39.2% absolute success rate** over the base policy, with **11.6%** of that coming specifically from training on the world-model-generated synthetic rollouts. World-model quality metrics (PSNR/SSIM/LPIPS/FID/FVD plus an event confusion matrix) confirm that adding expert and online rollouts sharply improves fidelity over the pretrained Ctrl-World baseline (e.g., FVD dropping from 225.13 toward ~100 after expert-rollout fine-tuning).

## Significance
VLAW shows that a video world model can be turned into a useful, physically grounded data engine for VLA post-training using only a small amount of real interaction — and that *including failure rollouts* is key to fidelity. This offers a scalable, sample-efficient alternative to pure real-world RL for VLA improvement on contact-rich tasks.

## Links
- arXiv: [2602.12063](https://arxiv.org/abs/2602.12063)
- ICML 2026: https://icml.cc/virtual/2026/poster/66169

← Back to [[ICML-2026]]
