# ManipBench — VLM Benchmark for Low-Level Manipulation Reasoning

> **Venue:** CoRL 2025 · **Author:** USC + collaborators · **arXiv:** [2505.09698](https://arxiv.org/abs/2505.09698)
> **Category:** Data & Benchmarks
> **Trend tag:** VLM score ≠ manipulation skill

## Approach diagram

```mermaid
flowchart LR
  IMG[Manipulation scene image] --> Q[Multi-choice question<br/>object-object interaction /<br/>deformable behavior /<br/>tool use]
  Q --> VLMs[33 VLMs × 10 families]
  VLMs --> SCORES[Per-model accuracy]
  SCORES --> ANALYSIS[Where do VLMs fail?<br/>→ contact, deformables, stability]
```

## Problem
Previous VLM benchmarks (MMMU, MMBench, etc.) test *high-level* visual reasoning. They don't test the **low-level manipulation understanding** a VLA actually needs: contact outcomes, deformable behavior, object-object interaction, stability, tool affordances. As a result, a VLM that scores well on generic benchmarks isn't necessarily a good VLA backbone.

## Method
**ManipBench** is 12,617 multi-choice questions across 33 VLMs from 10 model families, built specifically around low-level manipulation scenarios.

## Results
Shows a significant gap between VLM benchmark scores and VLM performance on manipulation-specific questions — especially around contact and deformables.

## Significance
Foreshadows ICLR 2026's **[[VLM4VLA|ICLR-2026-VLM4VLA]]** analysis paper, which goes further and finds near-zero correlation between VLM benchmark scores and downstream manipulation success. ManipBench is the first concrete evidence that the VLM-selection heuristic ("use the best MMMU model") is broken for robotics.

## Links
- arXiv: https://arxiv.org/abs/2505.09698

## Related pages
- [[VLM4VLA|ICLR-2026-VLM4VLA]]
- [[Survey (CoRL 2025)|CoRL-2025-VLA-Manipulation-Survey]]

← Back to [[CoRL-2025]]
