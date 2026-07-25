# LDA-1B — Scaling Latent Dynamics Action Model via Universal Embodied Data Ingestion

> **Venue:** RSS 2026 (Imitation Learning session) · **Authors:** Jiangran Lyu, Kai Liu, Xuheng Zhang, Haoran Liao, … Ming-Yu Liu, Zhizheng Zhang, et al. (PKU / Galbot / NVIDIA lineage) · **arXiv:** [2602.12215](https://arxiv.org/abs/2602.12215)
> **Category:** World-model-based robot foundation model
> **Trend tag:** RSS 2026 thread 3 — video/world models vs the VLA backbone

*Compiled from the verified RSS 2026 abstract; arXiv ID cross-confirmed via [[Qwen-RobotManip|Review-Qwen-RobotManip]]'s reference list.*

## Problem
Behavior-cloning robot foundation models imitate expert actions but **discard the transferable dynamics knowledge** embedded in heterogeneous embodied data — failures, suboptimal rollouts, action-free video. The Unified World Model (UWM) formulation could exploit all of it, but prior instantiations don't scale to foundation level: coarse data usage, fragmented datasets, pixel-space redundancy.

## Method
- **Joint objectives:** dynamics learning + policy learning + visual forecasting in one model, with **distinct roles assigned to data of different quality tiers** (expert data supervises the policy; low-quality data still teaches dynamics).
- **EI-30k:** a standardized embodied-interaction corpus of **>30,000 hours** of human and robot trajectories in a unified format.
- **Structured DINO latent space** for dynamics — avoids modeling pixel-level appearance, which is what previously blocked scaling.
- **Mixed-frequency multi-modal diffusion transformer** handling asynchronous vision and action streams; stable at **1B parameters**.

## Results (as reported)
- Outperforms prior methods (incl. **π0.5**) by up to **+21% (contact-rich), +48% (dexterous), +23% (long-horizon)** in simulation and real world.
- **Data-efficient fine-tuning:** +10% by ingesting the 30% of low-quality trajectories that BC pipelines normally discard as harmful.
- Code and data release stated.

## Significance
The strongest scaling result yet for the "learn dynamics, not just actions" camp ([[Review-World-Models]]) — and the direct empirical counter to pure behavior cloning at foundation scale. The low-quality-data result operationalizes what LBM-style curation studies only hint at: bad trajectories are *dynamics* data. Cited as a representation-alignment reference by [[Qwen-RobotManip|Review-Qwen-RobotManip]] ("LDA-1B... universal embodied data ingestion"); sits alongside [[mimic-video|RSS-2026-mimic-video]] as RSS 2026's two-pronged challenge to the VLM-backbone monopoly.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
