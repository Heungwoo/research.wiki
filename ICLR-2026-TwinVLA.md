# TwinVLA — Bimanual Manipulation by Composing Two Single-Arm VLAs

> **Venue:** ICLR 2026
> **Authors:** Hokyun Im (Yonsei + Microsoft Research), Euijin Jeong (Yonsei), Andrey Kolobov (Microsoft Research), Jianlong Fu (Microsoft Research), Youngwoon Lee (Yonsei)
> **Project page:** https://jellyho.github.io/TwinVLA/
> **Category:** VLA Architecture — Bimanual / data efficiency
> **Trend tag:** Modular composition / data-scarce bimanual

## Approach diagram

```mermaid
flowchart LR
  OXE[OXE single-arm data ~800h] --> Pre[SingleVLA pretrain<br/>Eagle2-1B backbone, 0.8B params<br/>5x H100, 5 days, 120k steps]
  Pre --> Dup[Duplicate VLM only<br/>share vision encoder + DiT head<br/>arm-specific proprio encoders]
  Dup --> Join[Joint Attention across two VLMs<br/>+ causal cross-arm mask]
  Dup --> Moe[MoE over shared tokens<br/>l, I_ego routed: w_left * FFN_l + 1-w_left * FFN_r]
  Join --> Twin[TwinVLA 1.3B]
  Moe --> Twin
  Re[Attention re-weighting<br/>preserve pretrained modality importance] --> Twin
  Twin --> FT[Bimanual fine-tune<br/>1x L40S, 2 days, 100k steps<br/>~50 demos per task]
  FT --> Out[Bimanual action chunk<br/>A^R_t, A^L_t via flow matching]
```

## Problem
State-of-the-art bimanual VLAs (π0 with ~10,900 hours of proprietary bimanual data; RDT-1B with ~2,400 hours of mixed pretraining and ~1,440 H100-days of compute) are unreproducible for most labs. Existing monolithic cross-embodiment approaches (Octo, NVIDIA Gr00T) handle heterogeneity via embodiment-specific decoders or zero-padded action spaces but still need substantial bimanual data. Can a strong single-arm pretrained VLA be **composed** with a copy of itself to handle bimanual tasks, with bimanual data used only for target-task fine-tuning?

## Detailed Method

**SingleVLA backbone (Appendix A).** Eagle2-1B vision-language model, language head removed → 0.8B params. Pretrained on ~800h subset of OpenX-Embodiment (RT-1, BridgeV2, Kuka filtered, DROID, BC-Z filtered, Stanford Hydra, etc. — Table 2). All actions converted to **absolute end-effector pose** with **6D rotation** (Zhou et al. 2019) for embodiment-agnostic transfer; all datasets resampled to **20 Hz** via interpolation for frequency matching (inspired by π0-FAST's DCT). Action chunk size 20, sampling step 10. Action head is a DiT (Peebles & Xie 2023). Training objective is **conditional flow matching** (Eq. 1).

**Architecture (Sec. 4).**
1. *Selective duplication:* duplicate **only the VLM backbone**; share the vision encoder and DiT action head. Each arm has its own lightweight proprioception encoder. Final model is 1.3B (vs. RDT-1B 1.2B).
2. *Joint Attention (Sec. 4.2, Algorithm 2):* shared self-attention across both VLM backbones — concatenate Q, K, V from left + right + shared streams, attend, split back to streams. Other layers (FFN, projections) remain arm-specific. Unlike π0 (which links one VLM to an action head), TwinVLA links **two VLMs** directly.
3. *Causal joint attention mask (Fig. 3a):* lower-triangular within each arm's region; shared tokens fully accessible to both; each arm attends to half the other arm's tokens — symmetric cross-arm interaction without violating autoregressive constraints.
4. *MoE over shared inputs (Sec. 4.3, Eq. 3):* shared `(l, I_ego)_t` routed via `MoE(x) = w_left · FFN_left(x) + (1 − w_left) · FFN_right(x)` with `w_left` from a small softmax router. Other shared-token layers (Projection, LayerNorm) use output-averaging task-arithmetic. Reduces VRAM **21%**, enabling batch=8 on a single 40 GB GPU.
5. *Attention re-weighting (Sec. 4.3):* re-scales attention scores for the shared modality to preserve pretrained modality importance — reduces initial fine-tuning loss by 40%.

**Hyperparameters (Table 3).** SingleVLA: bs 256, lr 1e-4 cosine, AdamW, weight decay 1e-5, 120k steps. TwinVLA fine-tune: bs 8, same lr/optimizer, 100k steps, 5% warmup, vision backbone frozen, no image augmentation during fine-tune.

## Comprehensive Results

**Real-world (Anubis 6+6 DoF bimanual, 1 ego + 2 wrist cams; Fig. 5).** 5 tasks × 50 demos × 20 rollouts each:

| Task | DP (271M) | RDT-1B (1.2B) | **TwinVLA (1.3B)** | π0 (3.3B, SOTA ref.) |
|---|---|---|---|---|
| Fold towel | 0.0 | 30.0 | **45.0** | 90.0 |
| Extract hexkey | 0.0 | 15.0 | **35.0** | 90.0 |
| Carrot to bag | 45.0 | 35.0 | **80.0** | 80.0 |
| Brush to dustpan | 45.0 | 40.0 | **80.0** | 80.0 |
| Take towel off | 0.0 | 20.0 | **65.0** | 65.0 |
| **Average** | 18.0 | 28.0 | **61.0** | 81.0 |

TwinVLA matches or beats π0 on Carrot/Brush/Take towel off; matches at 80% on Brush; gap remains on the hardest precision tasks.

**Simulation — RoboTwin 2.0 (50 tasks) and Tabletop-Sim (5 tasks).** Per Fig. 6 averages:

| Suite | DP | RDT-1B | **TwinVLA** | π0 |
|---|---|---|---|---|
| RoboTwin Easy | 28.0 | 42.0 | **39.8** | 46.4 |
| RoboTwin Hard | 8.9 | **24.9** | 21.4 | 16.4 |
| Tabletop-Sim Easy | 0.6 | 13.7 | **75.8** | 72.5 |
| Tabletop-Sim Hard | 18.7 | 39.8 | **42.9** | 45.6 |
| **Overall avg** | 18.7 | 37.4 | **45.2** | 42.4 |

TwinVLA actually outperforms π0 on Tabletop-Sim Easy (the harder coordination benchmark) and on the overall average across all four splits. RoboTwin Hard is the only suite where RDT-1B keeps pace.

**Data efficiency (Fig. 7).** Tabletop-Sim Easy, varying demos per task: TwinVLA at 20 demos already approaches RDT-1B at 50 demos; at 50 demos, TwinVLA leads RDT-1B by a wide margin.

**Compute (Fig. 2).** Total: TwinVLA needs **~800h single-arm + ~50 episodes bimanual + 25 H100-days**. RDT-1B: ~2,400h + ~1,440 H100-days. π0: ~10,900h + >1,000 H100-days.

**Robustness (Table 1, Fold towel real-world):**

| Model | Low light | Distractors |
|---|---|---|
| RDT-1B | 15.0 | 15.0 |
| π0 | 40.0 | 60.0 |
| TwinVLA | **45.0** | 25.0 |

TwinVLA wins on illumination shift but underperforms π0 with distractors — likely a consequence of less diverse pretraining.

**Language following ("Put X into pot", Fig. 8a):** TwinVLA 80.6 (sim) / 79.2 (real) beats RDT-1B (55.5 / 33.3) and even π0 (62.9 in real). Authors credit careful fine-tuning that preserves SingleVLA pretrained knowledge.

## Ablation Studies

Sequential ablation (Fig. 8b) on real-world + Tabletop-Sim Easy, peeling components off the full TwinVLA:

| Variant | Sim ΔSR | Real ΔSR | Cumulative consequence |
|---|---|---|---|
| Full TwinVLA | — | — | 71.0 sim / 75.8 real (per Tabletop avg) |
| w/o Attention re-weighting | −1.1 | −4.0 | +40% initial loss; modality importance shifts |
| w/o MoE | additional −1.1 | additional −5.0 | +28% token length, +21% VRAM |
| w/o Joint attention | additional −4.0 | additional **−27.0** | Catastrophic on real bimanual coordination |
| Scratch (no OXE pretrain) | −4.6 vs. full | **−46.0** vs. full | Pretraining is the single biggest factor in real |

**Twin structure vs. monolithic.** TwinVLA beats RDT-1B (matched ~1.2-1.3B params) by 26.0% real, 5.0% sim, 21.8% language-following on average. The inductive bias of two-tower coordination outperforms monolithic learning at the same parameter budget.

## Limitations stated by authors
1. **Visual disparity between the two arms** differs from the single-arm pretraining distribution, limiting generalization. Future work: mechanisms that bridge this gap to allow integrating more diverse data and improve unseen-task generalization.
2. **Absolute EEF action space** was chosen for embodiment-agnostic transfer, but absolute control accumulates drift and limits some control regimes; relative or shared action representations (Chi et al. 2024b) are flagged as future work.

Additionally observed in experiments (not formally framed as limitations):
- TwinVLA underperforms π0 on the hardest real-world precision tasks (Fold towel, Extract hexkey: 45% / 35% vs. 90% / 90%).
- Less robust to distractor objects than π0 (25% vs. 60% on Fold towel).
- RoboTwin Hard is the only sim suite where TwinVLA loses to RDT-1B.

## Significance & Positioning
TwinVLA is the most concrete "compose, don't scale" answer to the bimanual data scarcity problem. The contributions are:
1. **Architectural inductive bias** (twin VLMs + joint attention + cross-arm mask) is empirically more important than scale for bimanual coordination at fixed param budget — RDT-1B is a controlled comparison at matched size.
2. **No bimanual pretraining required.** All bimanual learning happens in the target-task fine-tune, with 50 demos.
3. **Modular reuse of existing single-arm VLAs.** Authors note "existing pretrained models can also be used" for SingleVLA — the recipe generalizes if you have a 1B-class single-arm VLA at hand.
4. **Compute-efficient.** 25 H100-days vs. RDT-1B's 1,440 puts strong bimanual VLAs within reach of single-GPU groups.

Compared to:
- [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]] — also modular but at the policy-ensemble level; TwinVLA composes *inside* the backbone via joint attention.
- [[π0.6|ICLR-2026-pi06]] — the data-scale upper bound TwinVLA narrows the gap toward.
- [[X-VLA|ICLR-2026-X-VLA]] — cross-embodiment monolithic approach.
- [[VLBiMan|ICLR-2026-VLBiMan]] — also tackles bimanual data scarcity, but via one-shot demo + VLM grounding rather than two pretrained policies.

The neuroscience analogy (SMA + corpus callosum coordinating arm-specific motor circuits) is a useful framing rather than load-bearing argument, but the empirical result — that the inductive bias of two-tower coordination outperforms monolithic at matched scale and beats π0 on dexterous Tabletop-Sim — is hard to dismiss.

## Links
- OpenReview: https://openreview.net/forum?id=jG9W6nAwVz
- Project: https://jellyho.github.io/TwinVLA/

## Related pages
- [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]] — policy composition
- [[π0.6|ICLR-2026-pi06]]
- [[X-VLA|ICLR-2026-X-VLA]]
- [[VLBiMan|ICLR-2026-VLBiMan]] — sibling bimanual data-efficient approach
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
