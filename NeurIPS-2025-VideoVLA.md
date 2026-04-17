# VideoVLA — Video Generators Can Be Generalizable Robot Manipulators

> **Venue:** NeurIPS 2025 · **arXiv:** [2512.06963](https://arxiv.org/abs/2512.06963) · **Project:** https://videovla-nips2025.github.io/
> **Category:** World Models / VLA Architecture

## Approach diagram

```mermaid
flowchart LR
  Obs[Obs + language] --> DiT[Multimodal DiT]
  DiT --> Action[Action chunk]
  DiT --> Video[Future video]
  Action & Video --> Loss[Joint training:<br/>action + video prediction]
  Video -.correlation.-> Success[Imagined futures that<br/>resemble success → real success]
```

## Problem
A VLA that predicts *only* actions throws away a huge signal: **what the world should look like after successful execution**. Prior video-prediction + policy work (e.g., DreamGen) trains them separately or uses video as an auxiliary task. VideoVLA asks: **can we use a pretrained video generator directly as the VLA backbone?**

## Method
**Multimodal DiT** (Diffusion Transformer) that jointly predicts:
- **Action chunk** (tokenized continuous actions)
- **Future video** (frames conditioned on the chosen action)

Both are generated in the same diffusion process, conditioned on current observation + language. Crucially, the video backbone is **pretrained on web-scale video** before the action head is added — the claim is that video generation priors transfer to manipulation.

## Results
- **Generalizes to new embodiments and novel objects** beyond the training distribution.
- Imagined futures have strong correlation with task success — a free interpretability signal.
- Competitive with specialized VLAs on manipulation benchmarks despite no VLM in the pipeline.

## Significance
A **Video-Action Model (VAM)** — VideoVLA is the NeurIPS 2025 version of the *"video backbone replaces the VLM"* thesis that ICLR 2026's mimic-video and related work push further (see [[Review: VLA Architectures|Review-VLA-Architecture]] §5.E).

Together with **SAMPO** (scale-wise AR) and **OSVI-WM** (one-shot visual imitation via world model), VideoVLA defines the NeurIPS 2025 world-model-first design direction.

Lineage: [[DreamGen|CoRL-2025-DreamGen]] (CoRL 2025) → VideoVLA + [[DreamVLA|NeurIPS-2025-DreamVLA]] (NeurIPS 2025) → [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] / [[Ctrl-World|ICLR-2026-Ctrl-World]] (ICLR 2026).

## Links
- arXiv: https://arxiv.org/abs/2512.06963
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/117768
- Project: https://videovla-nips2025.github.io/

## Related pages
- [[DreamGen|CoRL-2025-DreamGen]] (CoRL 2025 ancestor)
- [[DreamVLA|NeurIPS-2025-DreamVLA]] (world-knowledge sibling)
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] · [[Ctrl-World|ICLR-2026-Ctrl-World]] (ICLR 2026 descendants)
- [[Review: VLA Architectures|Review-VLA-Architecture]] — §5.E

← Back to [[NeurIPS-2025]]
