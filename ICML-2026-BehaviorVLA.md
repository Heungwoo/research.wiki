# From Abstraction to Instantiation: Learning Behavioral Representation for VLA — causal Mamba behavior encoding

> **Venue:** ICML 2026 (Oral)
> **Category:** VLA Architecture
> **Affiliations:** HIT (Shenzhen); Sun Yat-sen University
> **Traction (2026-06-09):** preprint, no metrics yet

## Problem
VLA models often degrade under distribution shift because they fail to learn generalized behavior representations across varying environments. Prior approaches build behavior representations from action-centric latent variables but are limited by **short-horizon temporal fragmentation** and **static execution-alignment**, yielding inconsistent behaviors in complex scenarios.

## Method
- Proposes **BehaviorVLA**, a framework that enables robust manipulation by learning **temporally coherent behavioral representations**, with two symmetric components:
- **Visuomotor Behavior Encoder (VBE):** a **causal Mamba-based** architecture that aggregates long-horizon trajectory information into a unified behavior representation, addressing temporal fragmentation.
- **Phase-conditioned Behavior Decoder (PBD):** decodes the representation into precise actions by **dynamically aligning task-level priors with real-time execution progress**, replacing static execution-alignment.

## Results
On RoboTwin 2.0, LIBERO, and CALVIN, BehaviorVLA reports state-of-the-art success rates of **58%, 98%, and 4.36 (Avg. Len)** respectively. In real-world sim-to-real transfer it matches OpenVLA-OFT using only **50% of the demonstration data**, indicating superior data efficiency and generalization. (No single headline number was supplied.)

## Significance
BehaviorVLA argues that the right unit of representation for robust VLA is a temporally coherent "behavior" spanning a long horizon, not per-step action latents. Pairing a causal Mamba encoder (cheap long-horizon aggregation) with a phase-conditioned decoder targets the distribution-shift brittleness that limits current policies, and the 50%-data sim-to-real result speaks directly to the data-efficiency bottleneck in 2026 VLA deployment.

## Links
- arXiv: [2605.22671](https://arxiv.org/abs/2605.22671)
- ICML 2026: https://icml.cc/virtual/2026/poster/66596

← Back to [[ICML-2026]]
