# Real-Time Chunking (RTC) — Async Inpainting for Action-Chunk Flow Policies

> **Venue:** NeurIPS 2025 · **Authors:** Physical Intelligence + UC Berkeley · **arXiv:** [2506.07339](https://arxiv.org/abs/2506.07339)
> **Category:** Diffusion / Flow Efficiency

## Approach diagram

```mermaid
flowchart LR
  E1[Chunk 1 executing...] --> E2[Chunk 2 executing]
  C[Computing Chunk 2<br/>in parallel]
  C -- freeze committed actions --> IP[Inpaint remaining]
  IP -- hand off at boundary --> E2
  note[No pause at chunk boundaries —<br/>next chunk ready just-in-time]
```

## Problem
Flow-matching and diffusion VLAs emit **action chunks** (e.g., 50 steps at a time). At chunk boundaries, the robot has to **pause** while the next chunk is computed — or the chunk is computed during the previous one's execution, but committed actions from the previous chunk are visible mid-flight, causing jitter.

## Method
**Async inpainting during chunk execution:**
1. While chunk $k$ is executing (e.g., steps 0–15 of a 50-step chunk), start computing chunk $k+1$.
2. **Freeze** the actions that will still be executed from chunk $k$ when chunk $k+1$ starts (steps 15–50).
3. **Inpaint** the beginning of chunk $k+1$ to continue smoothly from the frozen tail — using the diffusion/flow model's denoising process conditioned on those frozen steps.
4. Hand off at the boundary — no pause, no discontinuity.

Works on **any diffusion or flow-matching VLA without retraining**.

## Results
- Smooth execution at chunk boundaries with no accuracy loss.
- Plug-and-play on π0, π0.5, and other flow-matching VLAs.
- Used in [[π0.7|ICLR-2026-pi07]]'s 240 ms inference-latency training.

## Significance
The training-time analog of this idea is the 240 ms delay simulation used in [[π0.7|ICLR-2026-pi07]]. RTC itself is inference-time and model-agnostic — a template for how ICLR 2026's diffusion VLAs ([[Unified Diffusion VLA|ICLR-2026-Unified-Diffusion-VLA]], [[DIVA & Fast-dVLA|ICLR-2026-DIVA-Fast-dVLA]]) handle real-time execution.

Extends the CoRL 2025 [[Streaming Flow Policy|CoRL-2025-Streaming-Flow-Policy]] thread — both papers tackle the chunk-boundary problem with different mechanisms.

## Links
- arXiv: https://arxiv.org/abs/2506.07339
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/117747

## Related pages
- [[Streaming Flow Policy|CoRL-2025-Streaming-Flow-Policy]] (CoRL 2025 ancestor)
- [[π0.7|ICLR-2026-pi07]] (uses RTC-style training)
- [[DIVA & Fast-dVLA|ICLR-2026-DIVA-Fast-dVLA]] (ICLR 2026 efficiency descendant)

← Back to [[NeurIPS-2025]]
