# ViTacFormer — Cross-Modal Representation for Visuo-Tactile Dexterous Manipulation

> **Venue:** RSS 2026 (Manipulation session) · **Authors:** Liang Heng, Haoran Geng, Kaifeng Zhang, Pieter Abbeel, Jitendra Malik (Berkeley)
> **Category:** Visuo-tactile representation learning for dexterous hands
> **Trend tag:** RSS 2026 thread 4 — contact as representation

*Compiled from the verified RSS 2026 abstract.*

## Problem
Vision-based dexterous manipulation fails exactly where it matters — fine-grained control under occlusion and contact. Tactile signals are usually appended as extra observations rather than fused into a representation that *anticipates* contact.

## Method
- **Cross-attention encoder** fusing high-resolution vision and touch into a shared latent.
- **Autoregressive tactile-prediction head**: the representation is trained to *forecast future contact signals*, not just encode current ones — making anticipated contact part of the state.
- **Easy-to-challenging curriculum** progressively refines the visuo-tactile latent space.
- The learned representation drives imitation learning on multi-fingered anthropomorphic hands.

## Results (as reported)
- **≈50% higher success rates** than prior state-of-the-art across challenging real-world benchmarks.
- First system (per the authors) to autonomously complete **long-horizon dexterous tasks of up to 11 sequential stages**, sustaining **2.5 minutes of continuous operation** with an anthropomorphic hand.

## Significance
The flagship of RSS 2026's contact-as-representation thread: where [[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]] grounds contact through prediction-to-control mapping, ViTacFormer grounds it through *predictive representation* — the tactile analogue of world-model forecasting. The 11-stage/2.5-minute result sets the long-horizon bar for anthropomorphic-hand autonomy. Slots into [[Review-Tactile-VLA]]'s "predict-touch" family and [[Review-Dexterous-Manipulation]]'s IL branch; the Berkeley (Abbeel/Malik) lineage connects it to the broader hand-scaling agenda.

← [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
