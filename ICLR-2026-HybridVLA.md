# HybridVLA — Collaborative Diffusion + Autoregression in One VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Hybrid action decoder
> **Trend tag:** AR ↔ diffusion fusion

## Approach diagram

```mermaid
flowchart LR
  V[Vision + language] --> LLM[Shared LLM backbone]
  LLM --> AR[AR head: discrete action bins]
  LLM --> Diff[Diffusion head: continuous actions]
  AR --> Ens[Collaborative ensemble<br/>adaptive fusion]
  Diff --> Ens
  Ens --> A[Action]
```

*See Figure 1 of the original paper for the authors' own architecture diagram (link below).*

## Problem
Autoregressive token VLAs and continuous-diffusion action experts each have known weaknesses — AR struggles with fine-grained continuous control; diffusion heads sit awkwardly outside the VLM and lose discrete-token strengths. Prior work treats these as alternatives. HybridVLA asks whether they can be **unified inside one backbone** without the two paradigms interfering.

## Method
A shared LLM backbone iteratively predicts actions through **two cooperating heads**: (1) an AR head that discretizes actions into bins, and (2) a diffusion head that denoises continuous actions for precise control. A **collaborative training recipe** folds diffusion denoising into next-token prediction while mitigating cross-paradigm interference. At inference, a **collaborative action ensemble** adaptively fuses the two predictions per scenario.

## Results
- **+17%** mean success rate over prior SOTA in simulation
- **+19%** mean success rate over prior SOTA in real-world tasks
- Generalizes to unseen configurations; ablations show the two paradigms reinforce each other with complementary strengths.

## Significance
A direct response to the "AR vs. diffusion" architectural debate framed by [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] and the π-family flow-matching designs ([[π0.6|ICLR-2026-pi06]]). Rather than pick a side, HybridVLA argues the heads are complementary and that adaptive ensemble is the right interface.

## Links
- OpenReview: https://openreview.net/forum?id=H1KDMNOKQn

## Related pages
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]
- [[π0.6|ICLR-2026-pi06]] (flow-matching baseline this paper contrasts with)
- [[dVLA|ICLR-2026-dVLA]]
- [[OneTwoVLA|ICLR-2026-OneTwoVLA]] (a different "unified" axis: reasoning vs. acting)

← Back to [[ICLR-2026]]
