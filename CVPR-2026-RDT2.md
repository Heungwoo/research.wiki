# RDT2 — Exploring the Scaling Limit of UMI Data Toward Zero-Shot Cross-Embodiment Generalization

> **Venue:** CVPR 2026
> **Category:** VLA Architecture (Continuous Diffusion / scaling)
> **Trend tag:** Trend 1
> **Affiliations:** Tsinghua THU-ML

## Approach diagram

```mermaid
flowchart LR
  UMI["UMI demos<br/>10k+ hours, hand-held gripper"] --> RDT2["RDT2 — 7B VLM"]
  RDT2 --> RVQ["RVQ-tokenized action head"]
  RVQ --> ACT["action chunk"]
  ROBOT_NEW["unseen robot at deploy"] --> RDT2
```

## Problem

[[RDT-1B|Review-VLA-Architecture]] (1.2 B) showed continuous diffusion VLAs can scale across embodiments via a unified action space. The question RDT2 attacks: **how far does this scale, and what is the data ceiling?** Real-robot teleop data is bottlenecked at hundreds of hours; UMI (universal manipulation interface, hand-held gripper) data scales to 10 000+ hours.

## Method

- Scale the RDT backbone to **7 B parameters**.
- Replace the continuous-diffusion action head with an **RVQ (Residual Vector Quantization) tokenized action head** — discrete codes per action axis, trained with cross-entropy on the codebook.
- Train on **10 000+ hours of UMI demonstrations**.
- Evaluate zero-shot transfer to robots not seen in training.

## Results

Achieves strong zero-shot transfer to **unseen robots** (UMI demonstrations are robot-agnostic in their hand-held form). Demonstrates the empirical scaling curve from RDT-1B → RDT2 across embodiments. (Full table on project page.)

## Significance

This is the cleanest scaling-law evidence for the **UMI-data → general policy** pathway. UMI's bet is that hand-held demonstrations are an underutilized data source 10–100× larger than teleop; RDT2 validates that this is enough to learn a generalist policy with zero-shot transfer. Most relevant predecessors: [[DexUMI|CoRL-2025-DexUMI]] (UMI for dexterous hands), [[X-VLA|ICLR-2026-X-VLA]] (soft-prompt cross-embodiment).

## Links

- arXiv: [2602.03310](https://arxiv.org/abs/2602.03310)

## Related pages

- [[VLA Architecture review|Review-VLA-Architecture]] §C (continuous diffusion)
- [[Cross-Embodiment review|Review-Cross-Embodiment]]
- [[DexUMI|CoRL-2025-DexUMI]] · [[X-VLA|ICLR-2026-X-VLA]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
