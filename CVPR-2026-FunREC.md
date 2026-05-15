# FunREC — Reconstructing Functional 3D Scenes from Egocentric Interaction Videos

> **Venue:** CVPR 2026
> **Category:** 3D Scene Reconstruction for Manipulation
> **Trend tag:** Trend 5
> **Affiliations:** ETH + MPI Informatics + Stanford + Microsoft + USI Lugano

## Approach diagram

```mermaid
flowchart LR
  EGO["egocentric RGB-D video"] --> SEG["object segmentation"]
  EGO --> KIN["kinematics<br/>extraction"]
  SEG --> ARTIC["articulated-part decomposition"]
  KIN --> ARTIC
  ARTIC --> TWIN["functional 3D digital twin<br/>simulation-ready"]
  TWIN --> POL["mobile-manipulator policy"]
```

## Problem

A digital twin for manipulation must include **articulation** (which parts move, how, with what kinematic constraints) — not just geometry. Building such twins by hand is expensive; learning them from video is hard because most video pipelines reconstruct only static geometry.

## Method

FunREC reconstructs **simulation-ready functional 3D scenes** with articulated parts and kinematics from egocentric RGB-D video. The system observes a human interacting with the scene, infers which parts move and how, and outputs a digital twin that can be directly imported into a simulator and trained against.

## Results

Demonstrates direct transfer of policies trained in the reconstructed digital twins to a real mobile manipulator. (Full table on project page.)

## Significance

FunREC is the cleanest "**digital twin from interaction**" pipeline for manipulation to date. Closes a long-standing loop: ego video → digital twin → simulator-trained policy → real robot. Closest predecessors: [[GenManip|CVPR-2025-VLA-Manipulation-Survey]] (LLM-driven scene graph sim) and [[RoboCasa365|ICLR-2026-RoboCasa365]] (procedural assets at scale); FunREC's distinguishing feature is **articulated-part inference from a single ego pass**.

## Links

- arXiv: [2604.05621](https://arxiv.org/abs/2604.05621)
- Project: `functionalscenes.github.io`

## Related pages

- [[GenManip|CVPR-2025-VLA-Manipulation-Survey]] · [[RoboCasa365|ICLR-2026-RoboCasa365]] · [[WorldGym|ICLR-2026-WorldGym]]
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
