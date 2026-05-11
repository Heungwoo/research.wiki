# HybridVLA — Collaborative Diffusion + Autoregression in One VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Hybrid action decoder
> **Trend tag:** AR ↔ diffusion fusion
> **Affiliations:** Peking University, CUHK, BAAI, Fudan University

## Approach diagram

```mermaid
flowchart LR
  V[Multi-view images + language] --> Enc[DINOv2 + SigLIP<br/>or CLIP for 2.7B]
  State[Robot state] --> MLP1[Learnable MLP]
  Enc --> Tok[Token sequence]
  MLP1 --> Tok
  Tok --> LLM[Shared LLM backbone<br/>LLaMA-2 7B / Phi-2 2.7B]
  LLM --> BOD[BOD marker]
  BOD --> Diff[Diffusion tokens<br/>DDIM denoising in LLM]
  Diff --> EOD[EOD marker]
  EOD --> AR[Autoregressive<br/>discrete action tokens]
  Diff --> dAct[Diffusion action a^d]
  AR --> arAct[AR action a^ar + confidence c^ar]
  dAct --> Ens["Collaborative Action Ensemble<br/>if c^ar &gt; 0.96 → average, else diffusion only"]
  arAct --> Ens
  Ens --> A[Action]
```

## Problem
Autoregressive VLAs ([[OpenVLA|ICLR-2026-OpenVLA]], RT-2, ManipLLM) discretize 7-DoF actions into bins to inherit the LLM's pretrained next-token-prediction paradigm — efficient and scalable, but quantization disrupts the continuity of SE(3) poses and degrades fine-grained control. Diffusion-head VLAs (π0, CogACT, RDT-1B, DiVLA) attach a separate denoising head after the VLM and predict continuous actions — precise, but the head sits *outside* the LLM, treating the VLM as a frozen feature extractor and forfeiting the pretrained iterative-generation mechanism. HybridVLA asks whether both paradigms can run **inside one shared LLM backbone** without mutual interference, and whether their predictions reinforce rather than redundantly cover each other.

## Detailed Method

### Architecture
- **Two model sizes:** HybridVLA-7B uses LLaMA-2 7B as the LLM with combined DINOv2 (B×Nv×1024) + SigLIP (B×Nv×1152) vision encoders concatenated channel-wise to give B×Nv×2176 vision tokens. HybridVLA-2.7B uses Phi-2 with CLIP only.
- **Initialization:** Both inherit Prismatic VLM pretrained parameters (Karamcheti et al., 2024).
- **Robot state injection:** instead of discretizing state into the language prompt (Type 1 ablation, weaker), a learnable MLP maps the robot state directly into the LLM embedding space at fr ∈ R^{B×1×4096}.
- **Action representation:** end-effector pose, 7-DoF for single-arm (Δx, Δy, Δz, roll, pitch, yaw, gripper ∈ {0,1}); 14-DoF for dual-arm.

### Token sequence formulation
The paper compares four orderings (Table 1 of paper). The chosen Type 4 places **diffusion tokens before autoregressive tokens**, bracketed by special `<BOD>` (begin-of-diffusion) and `<EOD>` (end-of-diffusion) markers. Three justifications:
1. Putting AR tokens first risks GT leakage during training because diffusion modeling conditions on all preceding tokens — and AR tokens contain the discrete action GT.
2. Diffusion tokens leak no information because they operate on noise.
3. Diffusion-token features serve as continuous latent conditions for the subsequent AR prediction, improving AR quality vs. standalone autoregression (this is the source of the "+8% AR with hybrid loss" in the ablation).

Type 4 outperforms Types 1/2/3 on both the diffusion-only metric (0.72 vs 0.65–0.67) and the AR-only metric (0.65 vs 0.54–0.60).

### Hybrid training objective
Joint loss `L_hybrid = L_dif + L_ar` where
- `L_dif = E ||ε − ε_π(a^i_t, i, c)||^2` — standard diffusion-policy MSE between sampled Gaussian noise and predicted noise.
- `L_ar = cross-entropy` over discrete action tokens (vocabulary partially overwritten with action bins per OpenVLA).

The two heads target the same normalized action distribution (range [−1, 1]); the discrete bins are simply a quantized representation of that distribution. The ablation on loss ratio shows performance is stable at ratios slightly above 1:1 (10:1 → 0.79, 5:1 → 0.80, 1:1 → 0.78, 1:10 → 0.75), with marginally faster convergence at AR:Dif ≈ 5:1.

### Two-stage training
1. **Pretraining:** 10 epochs across **35 datasets**, **760K trajectories, 33M frames** (OXE, DROID, ROBOMIND etc.), using only single 2D observations. Reportedly **>10K A800 GPU-hours**.
2. **Fine-tuning:** on self-collected simulation/real data, single- or multi-view depending on task. RGB resized to 224×224. 300 epochs on downstream tasks, mixed precision.

### Inference: Collaborative Action Ensemble
- **Diffusion path:** DDIM with **n=4 steps** (chosen as the speed/accuracy sweet spot — paper shows accuracy is roughly flat between 2 and 20 steps). A novel **diffusion KV cache** caches keys/values across denoising steps; only the updated timestep+noisy-action tokens are forwarded each step. Removing the cache drops 9.4 Hz → 5.0 Hz at the same accuracy.
- **AR path:** runs after `<EOD>`, conditioned on the just-generated diffusion tokens (this is what makes HybridVLA-ar stronger than vanilla OpenVLA-style AR).
- **Ensemble rule:** let `c^ar_{t+1}` = mean confidence of the AR action tokens. If `c^ar > θ` (threshold θ=0.96), output `(a^d + a^ar) / 2`; otherwise fall back to `a^d` alone. Empirical observation: in >80% of successful trials, `c^ar > 0.96`. Ablation on θ ∈ {0.90, 0.92, 0.94, 0.96, 0.98} confirms 0.96 is optimal for both 7B and 2.7B (success drops to 0.74 at θ=0.98 because too few AR votes pass the gate).
- **Temperature sensitivity:** identity at T ≤ 1.0 (0.78), drops sharply above (T=2.0 → 0.64). The paper recommends OpenVLA-style argmax decoding.

## Comprehensive Results

### RLBench (10-task multi-task, single front-view, Franka, 100 trajectories per task, 20 rollouts × 3 seeds)
| Model | Mean S.R. | Var. | Speed |
|---|---|---|---|
| ManipLLM (7B) | 0.38 | ±0.05 | 2.2 Hz |
| OpenVLA (7B) | 0.41 | ±0.02 | 6.3 Hz |
| OpenVLA-OFT (7B) | 0.45 | ±0.03 | 13.4 Hz |
| ARP (1 view) | 0.47 | ±0.03 | – |
| π0 (2.6B) | 0.61 | ±0.03 | 13.8 Hz |
| CogACT (7B) | 0.60 | ±0.04 | 9.8 Hz |
| ARP (4 views) | 0.68 | ±0.02 | – |
| **HybridVLA-ar (7B)** | 0.65 | ±0.04 | 6.3 Hz |
| **HybridVLA-dif (7B)** | 0.72 | ±0.03 | 9.4 Hz |
| **HybridVLA (7B)** | **0.78** | ±0.04 | 6.1 Hz |
| **HybridVLA (2.7B)** | 0.67 | ±0.03 | 12.3 Hz |

Per-task highlights for HybridVLA-7B: Close box 0.95 / Close laptop lid 0.95 / Toilet seat down 1.00 / Sweep to dustpan 0.90 / Close fridge 1.00. Hardest tasks: Phone on base 0.55, Umbrella out 0.60.

### SimplerEnv (Google Robot, variant aggregation, fine-tuned on Fractal)
| Model | Pick Coke Can | Move Near | Open/Close Drawer | Open Top Drawer + Place | Mean |
|---|---|---|---|---|---|
| π0 (2.6B) | 0.72 | 0.50 | 0.34 | 0.38 | 0.49 |
| HybridVLA (7B) | 0.84 | 0.64 | 0.40 | 0.48 | 0.59 |

Both models initialized from their official checkpoints and finetuned 5 epochs on Fractal for fairness.

### Real-world (Franka single-arm, 5 tasks; AgileX dual-arm, 5 tasks; 100 demos per task)
| Model | Single-arm mean | Dual-arm mean |
|---|---|---|
| π0 (2.6B) | 0.45 | 0.55 |
| CogACT (7B) | 0.61 | – (no multi-view) |
| **HybridVLA (7B)** | **0.83** | **0.71** |

Standout single-arm wins: Pour water 0.80 vs π0 0.45; Wipe blackboard 0.85 vs CogACT 0.65; Unplug charger 0.95 vs CogACT 0.70.

### Generalization (vs. CogACT for single-arm pick-and-place; vs. π0 for dual-arm)
Average accuracy drop across {unseen objects, backgrounds, heights, lighting}:
- HybridVLA (single-arm pick-and-place): −21% (CogACT: −36%)
- HybridVLA (dual-arm Lift ball): −15% (π0: −20%)
- HybridVLA (dual-arm Pick-and-place): −11% (π0: −27%)
- HybridVLA (dual-arm Place bottles): −15% (π0: −25%)

The biggest single drop occurs under "Unseen height" — HybridVLA −17% to −25%, baselines −31% to −37%.

## Ablation Studies

### Component contribution (RLBench mean, 10 tasks)
| Cfg | AR | Dif | CAE | L_ar only | L_dif only | L_hybrid | LSP | Mean |
|---|---|---|---|---|---|---|---|---|
| Ex1 | ✓ | – | – | ✓ | – | – | ✓ | 0.57 |
| Ex2 (HybridVLA-ar) | ✓ | – | – | – | – | ✓ | ✓ | **0.65** |
| Ex3 | – | ✓ | – | – | ✓ | – | ✓ | 0.65 |
| Ex4 (HybridVLA-dif) | – | ✓ | – | – | – | ✓ | ✓ | **0.72** |
| Ex5 (full HybridVLA) | ✓ | ✓ | ✓ | – | – | ✓ | ✓ | **0.78** |
| Ex6 (no LSP) | ✓ | ✓ | ✓ | – | – | ✓ | – | 0.22 |

LSP = large-scale pretraining on 760K robotic trajectories. Ex5 vs Ex6 shows pretraining gives **+0.56** absolute success rate — the largest single contribution. Ex2 vs Ex1 shows hybrid loss gives AR a +0.08 boost over standalone AR training. Ex5 vs Ex4 shows the AR vote in the ensemble adds +0.06 over diffusion alone.

### Other ablations
- **DDIM steps:** 2 to 20 nearly flat; 4 chosen.
- **KV-cache for diffusion:** **9.4 Hz → 5.0 Hz** without it, no accuracy change.
- **Confidence threshold (Table 4 of paper):** 0.90→0.68, 0.94→0.75, **0.96→0.78**, 0.98→0.74.
- **Loss weight ratio (AR:Dif):** 10:1→0.79, 5:1→**0.80**, 2:1→0.78, 1:1→0.78, 1:10→0.75.
- **Replacing AR action tokens with language sub-task plans:** still 0.74 mean (vs. 0.78 with action AR), validating that the AR branch can carry symbolic plans without destabilizing diffusion.

## Limitations (as stated by authors)
The conclusion explicitly acknowledges only one limitation: **inference speed is bottlenecked by autoregressive generation**, similar to all AR-based VLAs (OpenVLA, RT-2, ManipLLM). The mitigation is that diffusion-only mode (HybridVLA-dif at 9.4 Hz) is competitive with full ensemble at 6.1 Hz, so for latency-critical deployment the AR vote can be dropped. Beyond that the paper does not enumerate failure modes; Appendix E reportedly contains qualitative failure cases.

## Significance & Positioning

HybridVLA stakes out a position in the **AR vs. diffusion architectural debate** that has shaped most of ICLR 2026's VLA submissions:
- Against pure-AR + parallel decoding ([[OpenVLA-OFT|ICLR-2026-FASTER]], [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]): HybridVLA agrees that AR alone hurts continuity but recovers it by running diffusion *inside* the same LLM rather than abandoning AR.
- Against flow/diffusion + frozen VLM ([[π0.6|ICLR-2026-pi06]], CogACT, RDT-1B, [[GR00T N1.5|ICLR-2026-AsyncVLA]]): the paper argues these waste the LLM's pretrained iterative-generation knowledge by relegating the VLM to a feature extractor. HybridVLA-dif's +12 over CogACT and +11 over π0 on RLBench (without the AR vote) is the empirical evidence for this claim — same diffusion target, but with the LLM as the denoiser.
- Versus [[OneTwoVLA|ICLR-2026-OneTwoVLA]] (which unifies thinking and acting as alternating modes) HybridVLA pursues a different unification axis: not reasoning vs. acting but **two action-decoding paradigms in the same forward pass**.

The collaborative ensemble's confidence-gated rule is also a soft form of *self-verification*: the AR branch's token confidence acts as a learned veto on diffusion's continuous output, shipping a kind of policy-uncertainty signal almost for free. This is reminiscent of [[Action-Aware Pruning|ICLR-2026-Action-Aware-Pruning]] but on the head side rather than the encoder.

## Links
- OpenReview: https://openreview.net/forum?id=H1KDMNOKQn
- PDF: https://openreview.net/pdf?id=H1KDMNOKQn

## Related pages
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] — discrete-token denoising as a different unification
- [[π0.6|ICLR-2026-pi06]] — flow-matching baseline this paper contrasts with
- [[dVLA|ICLR-2026-dVLA]]
- [[OneTwoVLA|ICLR-2026-OneTwoVLA]] — a different "unified" axis: reasoning vs. acting
- [[FASTER|ICLR-2026-FASTER]] — parallel decoding for AR VLAs

← Back to [[ICLR-2026]]
