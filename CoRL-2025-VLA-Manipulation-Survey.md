# CoRL 2025 — VLA & Manipulation Survey

> Compiled April 2026 (in retrospect). Focus: VLA architecture, training & inference recipes, dexterous / humanoid manipulation, cross-embodiment, diffusion & flow policies, world models, benchmarks.

## TL;DR

CoRL 2025 (Seoul, Sept 27–30) accepted 221 papers out of 263 submissions (84.03% acceptance), of which 42 were orals. From the VLA/manipulation perspective, six trends stand out:

1. **Hierarchical VLAs** beat monolithic ones for open-world generalization — exemplified by **π0.5** (CoRL 2025 Oral + Best Paper Award Finalist), which sets up the entire π series that the field now benchmarks against.
2. **Test-time scaling + trajectory streaming** — RoboMonkey (best-of-N with verifier), Streaming Flow Policy, DemoSpeedup, SAIL.
3. **Human video as the default cross-embodiment data source** — DexUMI, Visual Imitation → Humanoid, UniSkill, ImMimic, X-Sim.
4. **Diffusion / flow policies get RL-ified without log-probs** — DSRL (noise-latent RL), DiWA — the seed for ICLR 2026's explosion of RL-for-flow-matching.
5. **Contact / force becomes first-class** — TA-VLA (single torque token in decoder), DexSkin, Tactile Beyond Pixels, UniFP (Best Paper).
6. **World models move inside training** — DreamGen trains policies inside video-world-model rollouts; NVIDIA's GR00T N1.6 + Newton + Cosmos are the ecosystem analog.

## Flagship baseline: π0.5

```mermaid
flowchart LR
  V[Vision] --> B[VLM Backbone]
  L[Task instruction] --> B
  B --> H[High-Level<br/>Subtask Predictor]
  B --> AE[Flow-Matching<br/>Action Expert]
  H --> AE
  AE --> A[Continuous actions]
  WD[Web data<br/>+ detection<br/>+ subtask text] -. co-training .-> B
```

**[[π0.5|CoRL-2025-pi05]]** (Physical Intelligence, CoRL 2025 Oral + Best Paper Award Finalist) is *the* flagship CoRL 2025 paper for this wiki's purposes. It adds a **high-level subtask predictor** on top of π0's flow-matching action expert, **co-trains on heterogeneous data** (multi-robot teleop + web VQA + detection + subtask semantic prediction), and is the first VLA to demonstrate long-horizon manipulation (cleaning kitchens, bathrooms) in **entirely unseen homes**.

Every subsequent π release builds on π0.5: π0.6 (Nov 2025, Gemma3-4B + Knowledge Insulation), π*0.6 + RECAP (Nov 2025, RL-from-experience), π0.7 (Apr 2026, MEM history + subgoal-image world model + metadata prompting). See **[[π series evolution|pi-series-evolution]]**.

## Section index

1. [VLA Architecture](#1-vla-architecture)
2. [Training & Inference Recipes](#2-training--inference-recipes)
3. [Dexterous / Humanoid / Whole-Body Manipulation](#3-dexterous--humanoid--whole-body-manipulation)
4. [Cross-Embodiment from Human Video](#4-cross-embodiment-from-human-video)
5. [Diffusion / Flow Policies + RL](#5-diffusion--flow-policies--rl)
6. [World Models for Policy Learning](#6-world-models-for-policy-learning)
7. [Data & Benchmarks](#7-data--benchmarks)
8. [Trends & Key Findings](#8-trends--key-findings)
9. [CoRL 2025 → ICLR 2026 Lineage](#9-corl-2025--iclr-2026-lineage)
10. [Reading List](#10-reading-list)

---

## 1. VLA Architecture

| Paper | Novelty |
|---|---|
| **[[π0.5\|CoRL-2025-pi05]]** *(Oral + Best Paper Finalist)* | Hierarchical VLA = language subtask head + flow-matching action expert; co-training on heterogeneous sources unlocks open-world generalization |
| **[[DexVLA\|CoRL-2025-DexVLA]]** | ~1B-parameter *plug-in* diffusion action expert attached to a VLM backbone; cross-embodiment training across arms, dex hands, bimanual |
| **[[TA-VLA\|CoRL-2025-TA-VLA]]** | Single torque-history token injected in the decoder raises contact-rich success from ≤25% to 85–90% with no regression on non-contact tasks |
| **[[Streaming Flow Policy\|CoRL-2025-Streaming-Flow-Policy]]** *(Oral)* | Treats the action chunk as a single point on a *longer* flow trajectory — can be streamed and extended for low-latency rollout |

*Also worth knowing:* **FLOWER** (efficient VLA for consumer hardware), **3DS-VLA** (3D spatial features inside a VLA), **Long-VLA** (long-horizon planning tokens), **OneTwoVLA** (reasoning + acting dual mode).

---

## 2. Training & Inference Recipes

| Paper | Novelty |
|---|---|
| **[[ECoT-Lite\|CoRL-2025-ECoT-Lite]]** | Ablation-driven lightweight recipe for embodied chain-of-thought: isolates which sub-CoT steps (plan / subtask / gripper pose / bbox) actually drive downstream gains |
| **[[RoboMonkey\|CoRL-2025-RoboMonkey]]** | Test-time best-of-N: sample many VLA proposals, score with a learned verifier, execute the best — brings LLM-style inference-scaling to VLAs |
| **DemoSpeedup** (Tsinghua) | Entropy-guided demonstration re-timing: preserves low-entropy precise segments, accelerates high-entropy ones → 1.7–3× policy speed-up with no accuracy loss |
| **SAIL** | Streaming action inference — extends previous trajectory instead of regenerating, cutting latency and drift |
| **RICL** | First convincing rollout-based in-context learning for pretrained VLAs (no fine-tune) |
| **ControlVLA** | Few-shot object-centric adaptation via lightweight control adapters |

---

## 3. Dexterous / Humanoid / Whole-Body Manipulation

| Paper | Novelty |
|---|---|
| **[[DexUMI\|CoRL-2025-DexUMI]]** *(Finalist)* | Human hand as *universal manipulation interface* — wearable sensorized glove directly supervises robot hands |
| **[[ClutterDexGrasp\|CoRL-2025-ClutterDexGrasp]]** *(Oral)* | First zero-shot sim-to-real **closed-loop** target-oriented dexterous grasping in clutter |
| **[[Visual Imitation → Humanoid\|CoRL-2025-Visual-Imitation-Humanoid]]** *(Best Student Paper)* | Internet video → simulated humanoid → real humanoid; contextual whole-body policies distilled from everyday footage |
| **[[UniFP\|CoRL-2025-UniFP]]** *(Best Paper)* | Single policy outputting both position and force targets for legged loco-manipulation |
| **[[Fabrica\|CoRL-2025-Fabrica]]** *(Best Paper)* | Dual-arm assembly of *general* multi-part objects combining planning + learned manipulation |
| **DexSkin** *(Oral)* | Full-coverage conformable robotic skin + contact-rich dex LfD |
| **KineSoft** *(Oral)* | Proprioception-only imitation on soft hands |
| **BEHAVIOR Robot Suite** (Stanford) | Open-source whole-body bimanual mobile platform + household task benchmark |
| **Mobi-π** | Mobilizes fixed-base manipulation policies via a learned whole-body controller |
| **GraspVLA** (GalBot) | Grasping foundation model pretrained on billion-scale synthetic action data |

---

## 4. Cross-Embodiment from Human Video

Human video is the default data source at CoRL 2025 for scaling across embodiments:

- **[[X-Sim|CoRL-2025-X-Sim]]** *(Oral)* — real-to-sim-to-real via *object motion* as the embodiment-agnostic supervisory signal (Cornell).
- **UniSkill** — embodiment-invariant skill embedding learned from human video.
- **ImMimic** *(Oral)* — interpolation between human and robot spaces for cross-domain imitation.
- **DexUMI** — already listed; wearable human-hand interface is a human-video analog for dexterous data.

---

## 5. Diffusion / Flow Policies + RL

The 2025 insight: **diffusion policies have latent structure you can do RL on without ever computing action log-probs.**

```mermaid
flowchart LR
  N[Initial noise z0<br/>RL action space] --> D[Frozen diffusion policy]
  D --> A[Action chunk]
  A --> R[Real-world reward]
  R -- update z0 policy --> N
```

- **[[DSRL|CoRL-2025-DSRL]]** *(Oral, Finalist)* — the headline result: initial-noise latent encodes trajectory info; RL in that latent space steers a frozen diffusion policy cheaply and stably.
- **DiWA** — adapts a pretrained diffusion policy using rollouts in a learned world model.
- **Belief-Conditioned One-Step Diffusion** *(Oral)* — trades denoising steps for belief conditioning to hit real-time budgets.
- **LatentToM** *(Oral)* — decentralized diffusion policy architecture for cooperative multi-robot.
- **D-CODA** — diffusion-based data augmentation targeting bimanual coordination scarcity.

This whole direction is the seed of ICLR 2026's explosion of RL-for-flow-matching: [[RECAP|PI-RECAP]], [[RL Tokens|ICLR-2026-RL-Tokens]], [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]], [[VLA-RFT|ICLR-2026-VLA-RFT]], [[Stage-Aware RL|ICLR-2026-Stage-Aware-RL]].

---

## 6. World Models for Policy Learning

| Paper | Novelty |
|---|---|
| **[[DreamGen\|CoRL-2025-DreamGen]]** (NVIDIA) | Trains robot policies *inside* a video-world-model's rollouts at scale |
| **LaDi-WM** | Latent-diffusion world model tailored to manipulation prediction |
| **FLARE** | Implicit (non-reconstructive) world-model auxiliary objective |
| **ParticleFormer** (Stanford) | 3D particle-based dynamics handling cloth / granular / rigid |

Ecosystem signal: NVIDIA launched **Isaac GR00T N1.6** + **Newton** physics engine + **Cosmos** simulation/generation tools at CoRL 2025. These thread into ICLR 2026 via [[Ctrl-World|ICLR-2026-Ctrl-World]], [[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[WorldGym|ICLR-2026-WorldGym]].

---

## 7. Data & Benchmarks

- **[[ManipBench|CoRL-2025-ManipBench]]** — 12,617 MCQs across 33 VLMs / 10 families, first benchmark squarely on *low-level* manipulation reasoning (object–object interaction, deformables). Foreshadows ICLR 2026's [[VLM4VLA|ICLR-2026-VLM4VLA]] finding that VLM scores ≠ manipulation skill.
- **BEHAVIOR Robot Suite** — reference platform + benchmark for whole-body household tasks.
- **Tactile Beyond Pixels** (Meta FAIR + GT) — pretrains multimodal touch representations from ~1M contact-rich interactions across four tactile modalities.

---

## 8. Trends & Key Findings

1. **Hierarchy wins in the open world** — π0.5's subtask-head + action-expert split is the template every serious generalist VLA now follows.
2. **Test-time scaling arrives for VLAs** — RoboMonkey-style best-of-N is cheap and composable.
3. **Human video = cross-embodiment data** — wearable interfaces, retargeting, object-motion supervision all converge.
4. **RL for diffusion policies, sans log-probs** — DSRL is the seed idea; every ICLR 2026 RL-for-VLA paper can trace an ancestor here.
5. **Contact/force is now first-class** — single-token torque conditioning, full-hand tactile, unified force+position.
6. **World models inside training** — DreamGen and NVIDIA's stack are the production analog.

---

## 9. CoRL 2025 → ICLR 2026 Lineage

Direct descendant threads (links go to ICLR 2026 pages):

| CoRL 2025 seed | ICLR 2026 offspring |
|---|---|
| **[[π0.5\|CoRL-2025-pi05]]** (Oral) | [[π0.6\|PI-pi06]] → [[π*0.6 + RECAP\|PI-RECAP]] → [[π0.7\|PI-pi07]]. See [[π series evolution\|pi-series-evolution]]. |
| **[[DSRL\|CoRL-2025-DSRL]]** (noise-latent RL) | [[RECAP\|PI-RECAP]], [[RL Tokens\|ICLR-2026-RL-Tokens]], [[SimpleVLA-RL\|ICLR-2026-SimpleVLA-RL]], [[VLA-RFT\|ICLR-2026-VLA-RFT]], [[Stage-Aware RL\|ICLR-2026-Stage-Aware-RL]], [[VITA\|ICLR-2026-VITA]] |
| **[[DreamGen\|CoRL-2025-DreamGen]]** / LaDi-WM / FLARE | [[Ctrl-World\|ICLR-2026-Ctrl-World]], [[Cosmos Policy\|ICLR-2026-Cosmos-Policy]], [[WorldGym\|ICLR-2026-WorldGym]] |
| **[[ECoT-Lite\|CoRL-2025-ECoT-Lite]]** | [[Embodied-R1\|ICLR-2026-Embodied-R1]], [[Actions as Language\|ICLR-2026-Actions-as-Language]], [[InstructVLA\|ICLR-2026-InstructVLA]] |
| **[[DexVLA\|CoRL-2025-DexVLA]]** (plug-in diffusion expert) | Directly challenged by [[Discrete Diffusion VLA\|ICLR-2026-Discrete-Diffusion-VLA]], [[Unified Diffusion VLA\|ICLR-2026-Unified-Diffusion-VLA]], [[dVLA\|ICLR-2026-dVLA]] |
| UniSkill / X-Sim / ImMimic | [[X-VLA\|ICLR-2026-X-VLA]], [[XR-1\|ICLR-2026-XR-1]], [[UniVLA\|ICLR-2026-UniVLA]] |
| DexUMI / DexSkin / ClutterDexGrasp | [[DexNDM\|ICLR-2026-DexNDM]], [[UniHM\|ICLR-2026-UniHM]], [[RFS\|ICLR-2026-RFS]] |
| BEHAVIOR Robot Suite / Mobi-π | [[WholeBodyVLA\|ICLR-2026-WholeBodyVLA]], [[RoboCasa365\|ICLR-2026-RoboCasa365]], [[RoboArena\|ICLR-2026-RoboArena]] |
| **[[ManipBench\|CoRL-2025-ManipBench]]** | [[VLM4VLA\|ICLR-2026-VLM4VLA]] (the "VLM score ≠ manipulation skill" finding) |

Papers I could **not** confirm as CoRL 2025 (intentionally absent): Octo (ICRA 2024), OpenVLA (CoRL 2024), RDT-1B (ICLR 2025), HPT (NeurIPS 2024). Helix (Figure AI) and Gemini Robotics (DeepMind) were industry demos around the venue, not accepted CoRL 2025 papers.

---

## 10. Reading List

| Priority | Papers |
|---|---|
| **Must read** | [[π0.5\|CoRL-2025-pi05]], [[DSRL\|CoRL-2025-DSRL]], [[DreamGen\|CoRL-2025-DreamGen]], [[DexUMI\|CoRL-2025-DexUMI]] |
| Award winners | [[Fabrica\|CoRL-2025-Fabrica]], [[UniFP\|CoRL-2025-UniFP]], [[Visual Imitation → Humanoid\|CoRL-2025-Visual-Imitation-Humanoid]] |
| Architecture | [[DexVLA\|CoRL-2025-DexVLA]], [[Streaming Flow Policy\|CoRL-2025-Streaming-Flow-Policy]], [[TA-VLA\|CoRL-2025-TA-VLA]] |
| Training / inference | [[ECoT-Lite\|CoRL-2025-ECoT-Lite]], [[RoboMonkey\|CoRL-2025-RoboMonkey]] |
| Cross-embodiment | [[X-Sim\|CoRL-2025-X-Sim]] |
| Dexterous | [[ClutterDexGrasp\|CoRL-2025-ClutterDexGrasp]], [[DexUMI\|CoRL-2025-DexUMI]] |
| Benchmarks | [[ManipBench\|CoRL-2025-ManipBench]] |

---

## Sources

- [CoRL 2025 official site](https://2025.corl.org/)
- [CoRL 2025 awards](https://2025.corl.org/program/awards)
- [Stanford AI Lab CoRL 2025 summary](http://ai.stanford.edu/blog/corl-2025/)
- [Curated 221-paper aggregator](https://github.com/smallfryy/corl-2025-papers)
- [Paper Copilot — CoRL 2025 stats](https://papercopilot.com/statistics/corl-statistics/corl-2025-statistics/)
- [Paper Copilot — CoRL 2025 paper list](https://papercopilot.com/paper-list/corl-paper-list/corl-2025-paper-list/)
- [Lumeny attendee trends summary](https://www.lumeny.io/posts/CoRL2025-Summary)
- [NVIDIA at CoRL 2025 (GR00T N1.6 + Newton + Cosmos)](https://www.nvidia.com/en-us/events/corl/)
- [The Robot Report — Newton / GR00T N1.6 launch](https://www.therobotreport.com/nvidia-launches-newton-physics-engine-gr00t-ai-corl-2025/)

Per-paper links appear on each paper's page.

← Back to [[CoRL-2025]] · [[CoRL]] · [[Home]]
