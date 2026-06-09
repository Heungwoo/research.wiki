# VLA / Manipulation Research Wiki

A living survey of recent **Vision-Language-Action (VLA)** and **robot-manipulation** papers — browsable by **conference** or by **in-depth cross-paper review**. Full navigation is in the sidebar; this page is a lean index.

> **Start here:** [[VLA Architectures review|Review-VLA-Architecture]] ("which architecture?") · latest [[ICRA 2026 survey|ICRA-2026-VLA-Manipulation-Survey]] · [[π series evolution|pi-series-evolution]] (the 2026 production baseline).
>
> 🕸️ **[[View as knowledge graph|Knowledge-Graph]]** — a visual, clickable map of how the pages connect.

## Conferences

| Venue | Status |
|---|---|
| [[ICLR]] | 2026 survey |
| [[NeurIPS]] | 2025 survey |
| [[CVPR]] | 2026 + 2025 surveys |
| [[CoRL]] | 2025 survey |
| [[IROS]] | 2025 survey |
| [[ICRA]] | 2026 survey |
| [[ICML]] | [[2026 index|ICML-2026]] 🆕 — 99 manipulation papers |

## Cross-paper reviews (topic landings)

- [[VLA Architectures|Review-VLA-Architecture]] — 13 action-decoder categories; the canonical "what architecture?" review
- [[World Models|Review-World-Models]] 🆕 — what a world model predicts × how robotics uses it; pros/cons per family
- [[VLM↔Action Connection|Review-VLM-Action-Connection]] — 7 ways the VLM conditions the action expert
- [[VLA Attention|Review-VLA-Attention]] — per-family attention masks (π · GR00T · StarVLA · Qwen-VL)
- [[System 0 / 1 / 2|Review-System-0-1-2]] — the cognitive-tier framing for humanoid stacks
- [[RL for VLA|RL]] — residual · RL-token · outcome-conditioned · world-model RFT (+ ICRA 2026)
- [[VLA Memory|Review-VLA-Memory]] — 6 memory architectures + decision guide
- [[Cross-Embodiment|Review-Cross-Embodiment]] — one policy, many bodies (AnyBody falsifier)
- [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]] — goal/subgoal-image VLAs vs π0.7
- [[Dexterous Manipulation|Review-Dexterous-Manipulation]] — 70+ papers; "RL is still the dex core"
- [[Tactile VLA|Review-Tactile-VLA]] 🆕 — how touch enters the policy × sensor hardware × ICRA/ICLR/CVPR 2026 trends
- [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] — controlled world-model-vs-VLA benchmark

**ML foundations:** [[ML hub|ML]] · [[Attention Variants|ML-Attention]] · [[Normalization Variants|ML-Normalization]]

## Per-paper / per-series deep-dives

[[π0.7|Review-pi07]] · [[π0.6|Review-pi06]] · [[π series evolution|pi-series-evolution]] · [[Qwen-VLA|Review-Qwen-VLA]] · [[GR00T N1→N1.7|Review-GR00T-Series]] · [[Discrete Diffusion VLA|Review-Discrete-Diffusion-VLA]] · [[Fast-in-Slow|Review-Fast-in-Slow]] · [[Steerable Policies|Review-Steerable-Policies]] · [[LBM Co-training (TRI)|Review-LBM-Cotraining]] · [[AsyncVLA|Review-AsyncVLA]] · [[DuoCore-FS|Review-DuoCore-FS]] · [[Genesis GENE-26.5|Review-Genesis-GENE]] · [[OmniVTA (visuo-tactile WM)|Review-OmniVTA]] · [[VLM4VLA|Review-VLM4VLA]]

## Surveys

- 🆕 [[ICRA 2026|ICRA-2026-VLA-Manipulation-Survey]] — Vienna; 5,088 submissions (record); 728 manip/VLA papers; deployment/sensor-centric
- 🆕 [[CVPR 2026|CVPR-2026-VLA-Manipulation-Survey]] — Denver; VLA is now the modal manipulation contribution
- [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] — ~211 papers, 8 sections, 11 trend findings
- [[NeurIPS 2025|NeurIPS-2025-VLA-Manipulation-Survey]] — 33 papers; flagship Knowledge Insulation
- [[IROS 2025|IROS-2025-VLA-Manipulation-Survey]] — hardware/deployment lens; AgiBot World flagship
- [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]] — π0.5 flagship + 14 standouts
- [[CVPR 2025|CVPR-2025-VLA-Manipulation-Survey]] — perception-first; CoT-VLA → [[dVLA|ICLR-2026-dVLA]] bridge

## Foundational references

[[OpenVLA|CoRL-2024-OpenVLA]] (open 7B AR baseline) · [[ReKep|CoRL-2024-ReKep]] (training-free keypoint constraints) · [[AgiBot World Colosseo|IROS-2025-AgiBot-World]] (1M+ trajectories) · [[RoboBrain 2.0|RoboBrain-2]] (embodied-reasoning VLM)

## What's new

*Newest first — full detail on each linked page.*

- [[Qwen-VLA|Review-Qwen-VLA]] — the Qwen team's first dedicated VLA (May 2026)
- [[DuoCore-FS|Review-DuoCore-FS]] — Astribot's parallel fast-slow whole-body stack
- [[Tactile VLA|Review-Tactile-VLA]] — touch/force-grounded VLAs: architecture × sensor HW × 2026 trends
- [[World Models|Review-World-Models]] — model-centric world-model review (incl. WM + inverse-dynamics)
- [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] — first controlled WAM-vs-VLA benchmark
- [[ICRA 2026 survey|ICRA-2026-VLA-Manipulation-Survey]] — + 12 topic analyses + the full 728-paper list
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]] — + 29 per-paper pages
- [[Genesis GENE-26.5|Review-Genesis-GENE]] · [[AsyncVLA|Review-AsyncVLA]] · [[LBM Co-training|Review-LBM-Cotraining]] · [[Steerable Policies|Review-Steerable-Policies]] · [[GR00T series|Review-GR00T-Series]]
- [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]] · [[System 0/1/2|Review-System-0-1-2]] · [[VLA Attention|Review-VLA-Attention]] · [[ML foundations|ML]]

## About

Per-paper pages follow a fixed format — metadata · mermaid diagram · Problem → Method → Results → Significance · links — and link back to their venue survey. Cross-paper reviews add a taxonomy, full tables, and a decision guide. To add a page, follow `_Paper-Template.md` (path `<Venue>-<Year>-<short-name>.md`).

**Disclaimer.** Summaries are compiled from public listings (conference sites, arXiv, OpenReview, blogs) and are *not* substitutes for the original papers — verify numbers against the source before citing.
