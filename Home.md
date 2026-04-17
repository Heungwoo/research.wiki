# VLA / Manipulation Research Wiki

A living survey of recent papers on **Vision-Language-Action (VLA) models** and **robot manipulation**, organized by venue and year.

## Two ways to browse

Every paper is reachable from **both axes** — by conference and by research topic. Pick whichever matches your question.

## 1. By conference

| Venue | Description | Status |
|---|---|---|
| [[ICLR]] | International Conference on Learning Representations | 2026 survey live |
| [[ICML]] | International Conference on Machine Learning | placeholder |
| [[CVPR]] | Computer Vision and Pattern Recognition | placeholder |
| [[CoRL]] | Conference on Robot Learning | placeholder |
| [[IROS]] | International Conference on Intelligent Robots and Systems | placeholder |

## 2. By research topic

| Topic | Description | Status |
|---|---|---|
| **[[RL for VLA\|RL]]** | Reinforcement learning methods for vision-language-action models (residual RL, world-model RFT, RL Tokens, SimpleVLA-RL, RECAP, stage-aware, VLM-as-reward, …) | **Active — 10+ papers** |
| *(Architecture)* | *Coming soon — will consolidate discrete-diffusion, tokenizers, memory, cross-embodiment* | planned |
| *(Data & Benchmarks)* | *Coming soon — EgoDex, RoboCasa365, RoboArena ∞, WorldGym, …* | planned |
| *(Dexterous Manipulation)* | *Coming soon — EgoDex, UniHM, DexNDM, RFS, …* | planned |

## Latest surveys

- **[[ICLR 2026 — VLA & Manipulation Survey|ICLR-2026-VLA-Manipulation-Survey]]** *(April 2026)*
  Five categories — VLA architecture, data, training approaches, dexterous manipulation, RL for VLA — plus 8 trend analyses and per-paper appendix entries (~37 papers).
- **[[CoRL 2025 — VLA & Manipulation Survey|CoRL-2025-VLA-Manipulation-Survey]]** *(compiled in retrospect)*
  Seven sections plus a CoRL 2025 → ICLR 2026 lineage map. Covers the π0.5 flagship + 14 standout papers (awards, DSRL, DreamGen, DexUMI, …).

## What's new

- 📖 **In-depth reviews** — long-form, numbers-heavy walkthroughs:
  - [[π0.7 (long-form review)|Review-pi07]] 🆕
  - [[VLM4VLA (long-form review)|Review-VLM4VLA]] 🆕
  - [[VLA Memory Architectures — cross-paper review|Review-VLA-Memory]] 🆕 *(MEM / MemoryVLA / HAMLET / MemER / SAM2Act+ / 13 others, categorized into 6 groups)*
  - [[Cross-Embodiment Training — cross-paper review|Review-Cross-Embodiment]] 🆕 *(X-VLA / XR-1 / UniVLA / X-Sim / DexUMI / Gemini Robotics 1.5 / GR00T / π0.7 / 15 others, 7 categories with AnyBody falsifier)*
- **[[π0.7|ICLR-2026-pi07]]** *(Apr 16, 2026)* — Physical Intelligence's new steerable generalist. Matches RL-specialist performance out-of-the-box and shows compositional generalization (e.g., operating a never-seen air fryer). See [[π series evolution|pi-series-evolution]] for a π0 → π0.7 side-by-side.

## How this wiki is organized

```
Home
├── Conferences (axis 1: by venue)
│   ├── ICLR
│   │   └── ICLR 2026
│   │       ├── VLA & Manipulation Survey  (overview, trends, reading list)
│   │       └── Per-paper pages           (one wiki page per paper)
│   └── ICML / CVPR / CoRL / IROS         (placeholders for future surveys)
│
└── Topics (axis 2: by research theme)
    └── RL                                 (cross-venue RL for VLA)
```

Papers are leaf nodes linked from both axes. A paper published at ICLR 2026 on RL will appear under `ICLR → ICLR 2026` **and** under `Topics → RL`, so you can find it from either direction.

Per-paper pages follow a fixed format:
- **Metadata** — venue, category, links to arXiv / OpenReview / project page
- **Approach diagram** — a mermaid flowchart describing the paper's pipeline (so you can grasp the method at a glance even without the original figures)
- **Problem → Method → Results → Significance** — same four-field structure as the survey appendix
- **Links** — pointer to the original paper, project page, and code where available

## Contributing

When adding a new paper page, follow the template at `_Paper-Template.md`. Each page should:
1. Live at the path `<Venue>-<Year>-<short-name>.md` (e.g., `ICLR-2026-PLD.md`).
2. Use a **mermaid diagram** rather than embedding figures from the original paper (copyright).
3. Link back to the year's survey page.

## Disclaimer

Summaries are compiled from public listings (conference websites, arXiv abstracts, OpenReview, author blogs, project pages) at the time the page was created. They are not substitutes for reading the original papers — verify numbers and technical details against the source before citing.
