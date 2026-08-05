# Semantically Structured Mixture-of-Experts for Compositional Robotic Manipulation

> **Venue:** RSS 2026 (Sydney, Jul 13–17) · **Session:** Manipulation 2 · paper **#57**
> **Authors:** Chengyu Deng, Guanqi Chen, Chen Yizhou, Zejia Liu, Zhiwen Ruan, Guanhua Chen, Jia Pan
> **Program page:** <https://roboticsconference.org/program/papers/57/>

*Reference page generated from the official RSS 2026 program — the abstract below is **verbatim** from the program page (verified snapshot, Jul 2026). Trend placement and neighbors: [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]].*

## Abstract

Diffusion-based policies have established a new standard for precise robotic manipulation but face a critical scalability bottleneck: high-performance models are computationally expensive, while lightweight alternatives often fail to generalize across diverse multi-task environments. Mixture-of-Experts (MoE) architectures offer a promising path to efficiency by activating only a subset of parameters. However, existing MoE routing mechanisms typically rely on low-level noise or latent statistics, ignoring the compositional nature of manipulation tasks. This results in redundant experts that fail to capture reusable skills, limiting both interpretability and transfer. We introduce Semantically Structured Mixture-of-Experts Diffusion Policy for Compositional Robotic Manipulation (SMoDP), a framework that grounds expert specialization in semantic task structure. SMoDP leverages a lightweight, inference-time skill predictor—distilled from offline VLM annotations—to route action chunks to experts specialized for specific behavioral phases. To ensure robust assignment, we propose a dual contrastive alignment strategy that grounds multi-modal observations in language-defined skill semantics (Inter-modal) while enforcing routing consistency across visually distinct but functionally identical behaviors (Intra-modal). Our approach achieves state-of-the-art performance on multi-task benchmarks with significantly improved parameter efficiency and demonstrates effective compositional transfer to novel tasks through parameter-efficient fine-tuning.

## Wiki context

Related topic reviews: [[Review-Dexterous-Manipulation]] · [[Review-VLA-Evaluation]]

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
