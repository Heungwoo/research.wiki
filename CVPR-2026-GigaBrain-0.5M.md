# GigaBrain-0.5M — a VLA That Learns From World-Model-Based RL

> **Venue:** CVPR 2026
> **Category:** World-Model / RL-augmented VLA
> **Trend tag:** Trend 3

## Approach diagram

```mermaid
flowchart TB
  WM["learned world model"] --> ROLL["imagined rollouts"]
  ROLL --> VAL["value predictions<br/>future-state predictions"]
  VLA["VLA"] --> ACT_INIT["initial action"]
  VAL --> COND["condition VLA on<br/>value + future state"]
  COND --> VLA
  VLA --> ACT["RAMP-conditioned action"]
```

## Problem

RL-augmented VLAs ([[VLA-RFT|ICLR-2026-VLA-RFT]], [[RECAP|ICLR-2026-RECAP]]) treat reward as a scalar signal. But a learned world model contains far richer information: **value over future states, future-state predictions, dynamics consistency**. Standard RL pipelines do not exploit this.

## Method

**RAMP** (Reward-Augmented Model-based Pipeline) — instead of using the world model only for imagined rollouts (DreamGen-style training environment), use it to **condition the VLA at inference**: surface the world model's value predictions and short-horizon future-state predictions as additional context to the policy. The VLA learns to use these as a refinement signal during deployment.

## Results

**+~30 %** over RECAP-style targets on the GigaBrain manipulation suite. (Full table on project page.)

## Significance

GigaBrain-0.5M is one of the first VLAs that uses the world model **at inference time as a planner aid**, not only as a training-time imagination buffer. Sits adjacent to [[Ctrl-World|ICLR-2026-Ctrl-World]] (controllable world model as RL substrate) and [[DreamGen|CoRL-2025-DreamGen]] (world model as training environment). RAMP is the inference-time complement.

## Links

- arXiv: [2602.12099](https://arxiv.org/abs/2602.12099)

## Related pages

- [[RL for VLA|RL]] · [[Goal-Image Conditioning review|Review-Goal-Image-Conditioning]]
- [[VLA-RFT|ICLR-2026-VLA-RFT]] · [[RECAP|ICLR-2026-RECAP]] · [[DreamGen|CoRL-2025-DreamGen]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
