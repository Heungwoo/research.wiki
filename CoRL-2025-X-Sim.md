# X-Sim — Real-to-Sim-to-Real Cross-Embodiment via Object Motion

> **Venue:** CoRL 2025 *(Oral)* · **Authors:** Dan, Kedia et al. (Choudhury lab) — Cornell · **arXiv:** [2505.07096](https://arxiv.org/abs/2505.07096)
> **Category:** Cross-Embodiment
> **Trend tag:** Embodiment-agnostic supervision

## Approach diagram

```mermaid
flowchart LR
  HV[Human video of task] --> OM[Extract object motion<br/>(embodiment-agnostic)]
  OM --> SIM[Simulator<br/>reproduces object motion]
  SIM --> POL[Image-conditioned<br/>diffusion policy]
  POL --> REAL[Real robot<br/>with online domain adaptation]
```

## Problem
Cross-embodiment learning from human video usually tries to **retarget human motion to robot motion** — brittle, since arm kinematics and end-effectors differ. What's actually transferable across embodiments is what happens to the **objects**, not the limbs.

## Method
**X-Sim** uses **object motion** as the transferable signal: extract how objects move from a human video, reproduce the same object trajectories in simulation, and train an image-conditioned diffusion policy there. A lightweight online domain-adaptation step closes the sim-to-real gap.

## Results
CoRL 2025 Oral. Strong cross-embodiment transfer without any human-to-robot retargeting step.

## Significance
A clean, principled cross-embodiment recipe that sidesteps the retargeting trap. Threads into ICLR 2026's generalist multi-embodiment VLAs ([[X-VLA|ICLR-2026-X-VLA]], [[XR-1|ICLR-2026-XR-1]], [[UniVLA|ICLR-2026-UniVLA]]).

## Links
- arXiv: https://arxiv.org/abs/2505.07096

## 📖 In-depth cross-paper review
For a taxonomy of cross-embodiment approaches across ICLR 2026 + CoRL 2025 + π0.7: **[[Cross-Embodiment Training Review|Review-Cross-Embodiment]]**.

## Related pages
- [[DexUMI|CoRL-2025-DexUMI]] · [[Visual Imitation → Humanoid|CoRL-2025-Visual-Imitation-Humanoid]]
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
