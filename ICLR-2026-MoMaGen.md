# MoMaGen — Constraint-Aware Demo Generation for Bimanual Mobile Manipulation

> **Venue:** ICLR 2026
> **Category:** Data Generation — Bimanual Mobile Manipulation
> **Trend tag:** Synthetic data / sim-to-real

## Approach diagram

```mermaid
flowchart LR
  Demo[Source human demos] --> Opt[Constrained optimization<br/>hard: reachability · soft: visibility]
  Opt --> Sim[Diverse synthetic scenes<br/>base + camera placements]
  Sim --> Train[Visuomotor policy training]
  Train --> RT[Real-robot fine-tune<br/>~40 demos]
```

## Problem
Bimanual mobile manipulation requires coordinating a mobile base, two arms, and head camera over multi-step tasks. Prior demo-augmentation methods ignore two critical visuomotor concerns: where the base must stand to be reachable, and where the camera must point to keep targets visible.

## Method
MoMaGen formulates demonstration generation as constrained optimization: hard constraints (reachability, kinematic feasibility) must hold; soft constraints (visibility) are balanced. Starting from a small set of source demonstrations, it synthesizes large-scale diverse trajectories in simulation across novel base placements and camera configurations, which are then used to train visuomotor policies that transfer to real robots after limited real-world fine-tuning.

## Results
Evaluated on four multi-step bimanual mobile manipulation tasks. Generates substantially more diverse datasets than prior methods, improving both simulation performance and real-world transfer; trains real-deployable policies from a single source demo plus ~40 real demos. (Specific success-rate numbers not stated in abstract.)

## Significance
Brings principled constraint-aware data synthesis to the under-served mobile-bimanual setting, where reachability and visibility are first-class concerns. Complements one-shot adaptation methods like [[VLBiMan|ICLR-2026-VLBiMan]] by tackling the data-scarcity problem from the opposite direction — automated diverse data instead of test-time grounding.

## Links
- OpenReview: https://openreview.net/forum?id=bGPDviEtZ1

## Related pages
- [[VLBiMan|ICLR-2026-VLBiMan]]
- [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]]

← Back to [[ICLR-2026]]
