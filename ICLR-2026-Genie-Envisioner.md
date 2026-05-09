# Genie Envisioner — Unified World Foundation Platform for Manipulation

> **Venue:** ICLR 2026
> **Category:** World Model / VLA Foundation
> **Trend tag:** Trend 8 (world models) + Trend 1 (foundation-scale data)

## Approach diagram

```mermaid
flowchart LR
  Inst[Instruction + image] --> GEB[GE-Base<br/>instruction-conditioned<br/>video diffusion]
  GEB --> Lat[Structured latent<br/>spatial / temporal / semantic]
  Lat --> GEA[GE-Act<br/>flow-matching decoder]
  GEA --> Act[Action trajectory]
```

## Problem
Visual prediction (video diffusion) and action policy learning are usually trained as separate stacks for robotic manipulation. This forces awkward interfaces and limits cross-embodiment transfer. Genie Envisioner argues for a **single foundation** that does both.

## Method
Two coupled components in one platform:
- **GE-Base** — a large instruction-conditioned video diffusion model that captures spatial, temporal, and semantic dynamics of robot interactions in a structured latent space.
- **GE-Act** — a lightweight **flow-matching decoder** that maps GE-Base's latents to executable action trajectories.

Trained on **>1M manipulation episodes**, supporting short- and long-horizon tasks across multiple embodiments.

## Results
Cross-embodiment generalization with minimal supervision; supports both short- and long-horizon manipulation. (Specific quantitative numbers not stated in abstract.) Code, models, and benchmarks announced for public release.

## Significance
Among the strongest "video-generative model **is** the policy backbone" bets in 2026. Where [[Cosmos Policy|ICLR-2026-Cosmos-Policy]] and [[Ctrl-World|ICLR-2026-Ctrl-World]] keep the world model as a substrate, Genie Envisioner unifies world-model and policy in one stack — making the platform directly usable as both an imagination engine and an actor.

## Links
- OpenReview: https://openreview.net/forum?id=fHLtSxDFKC

## Related pages
- [[Ctrl-World|ICLR-2026-Ctrl-World]]
- [[Cosmos Policy|ICLR-2026-Cosmos-Policy]]
- [[Vid2World|ICLR-2026-Vid2World]]
- [[WMPO|ICLR-2026-WMPO]]

← Back to [[ICLR-2026]]
