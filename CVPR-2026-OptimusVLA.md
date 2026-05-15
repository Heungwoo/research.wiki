# OptimusVLA — Global Prior Meets Local Consistency: Dual-Memory Augmented VLA

> **Venue:** CVPR 2026
> **Category:** VLA Architecture
> **Trend tag:** Trend 1 (VLA is the modal CVPR 2026 manipulation contribution)

## Approach diagram

```mermaid
flowchart LR
  OBS["current obs"] --> VLM["VLM backbone"]
  TASK["task instruction"] --> VLM
  GM["Global memory<br/>task-level prior"] --> VLM
  VLM --> AH["flow-matching action head"]
  LM["Local memory<br/>recent action consistency"] --> AH
  AH --> ACT["action chunk"]
```

## Problem

A vanilla VLA has **no episodic memory of the current task** — every step is conditioned on the current observation plus instruction, with no explicit signal for *what high-level goal we are reaching for* (global prior) or *what we just did so the next action should be consistent with it* (local consistency). The result: drift on long-horizon tasks and oscillation on contact-rich subtasks.

## Method

Augment the VLA with **two complementary memory banks**:

- **Global memory** — a slow-updating task-level prior populated at task start (and updated at subtask boundaries) that captures *what we are trying to accomplish*. Surfaced to the VLM trunk via prompt tokens.
- **Local memory** — a fast-updating recent-action / recent-observation buffer that ensures the next action chunk is *consistent with* the immediately prior one. Surfaced to the flow-matching action head.

The two memories are explicitly orthogonal: global = identity-level, local = continuity-level. Trained end-to-end on Galaxea R1 Lite teleop data with a flow-matching loss.

## Results

Reports improvements on Galaxea R1 Lite manipulation tasks vs. flat-prompt baselines and over the underlying VLA without memory. (Full table on the project page.)

## Significance

The dual-memory pattern is a clean factorization of what [[MemoryVLA|ICLR-2026-MemoryVLA]] and [[HAMLET|ICLR-2026-HAMLET]] address with single-memory designs. By splitting the memory into a slow (global) and fast (local) bank, OptimusVLA can update each at its natural cadence without one corrupting the other. Likely to inform [[VLA Memory|Review-VLA-Memory]] taxonomies going forward.

## Links

- arXiv: [2602.20200](https://arxiv.org/abs/2602.20200)
- Code: `iLearn-Lab/CVPR26-OptimusVLA`

## Related pages

- [[VLA Memory|Review-VLA-Memory]] — where dual-memory designs sit in the broader taxonomy
- [[MemoryVLA|ICLR-2026-MemoryVLA]] · [[HAMLET|ICLR-2026-HAMLET]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
