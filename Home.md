# VLA / Manipulation Research Wiki

A living survey of recent papers on **Vision-Language-Action (VLA) models** and **robot manipulation**, organized by venue, research topic, and in-depth reviews.

## Three ways to browse

Every paper is reachable from **three axes** — by conference, by research topic, or via an in-depth cross-paper review. Pick whichever matches your question.

## 1. By conference

| Venue | Description | Status |
|---|---|---|
| [[ICLR]] | International Conference on Learning Representations | 2026 survey live |
| [[ICML]] | International Conference on Machine Learning | placeholder |
| [[CVPR]] | Computer Vision and Pattern Recognition | placeholder |
| [[CoRL]] | Conference on Robot Learning | 2025 survey live |
| [[IROS]] | International Conference on Intelligent Robots and Systems | placeholder |

## 2. By research topic

| Topic | Description | Status |
|---|---|---|
| **[[RL for VLA\|RL]]** | Reinforcement learning methods for vision-language-action models (residual RL, world-model RFT, RL Tokens, SimpleVLA-RL, RECAP, stage-aware, VLM-as-reward, …) | **Active — 10+ papers** |
| *(Architecture)* | *Coming soon — will consolidate discrete-diffusion, tokenizers, memory, cross-embodiment* | planned |
| *(Data & Benchmarks)* | *Coming soon — EgoDex, RoboCasa365, RoboArena ∞, WorldGym, …* | planned |
| *(Dexterous Manipulation)* | *Coming soon — EgoDex, UniHM, DexNDM, RFS, …* | planned |

## 3. 📖 In-depth reviews

Long-form, numbers-heavy walkthroughs with full results tables, ablations, and limitations. Each review goes deeper than the per-paper summary pages — use these when you want the *how* and *why*, not just the *what*.

| Review | Scope | Format |
|---|---|---|
| **[[π0.7 — long-form review\|Review-pi07]]** | Physical Intelligence's Apr 2026 steerable generalist — full architecture, all accuracy tables, ablations, limitations. Cross-links to [[π series evolution\|pi-series-evolution]]. | Single paper |
| **[[VLM4VLA — long-form review\|Review-VLM4VLA]]** | The "VLM score ≠ VLA performance" paper — 9 VLM backbones × 3 benchmarks with full tables, 7 auxiliary-task ablations, vision-encoder-is-the-bottleneck finding. | Single paper |
| **[[VLA Memory Architectures\|Review-VLA-Memory]]** | MEM (π0.6/0.7) / MemoryVLA / HAMLET / MemER / SAM2Act+ and 13 others — **categorized into 6 groups** with pros/cons and a practical decision guide. | Cross-paper |
| **[[Cross-Embodiment Training\|Review-Cross-Embodiment]]** | X-VLA / XR-1 / UniVLA / X-Sim / DexUMI / Gemini Robotics 1.5 / GR00T / π0.7 and 19 others — **7 categories** from unified-token to scale+prompt, with AnyBody as the falsifier for novel-morphology claims. | Cross-paper |

## 4. Series evolution

- **[[π series evolution\|pi-series-evolution]]** — π0 → π0.5 → π0.6 → π*0.6 → π0.7 side-by-side on model / data / training. The π series is the production baseline most 2026 VLA papers compare against.

## Latest surveys

- **[[ICLR 2026 — VLA & Manipulation Survey|ICLR-2026-VLA-Manipulation-Survey]]** *(April 2026)*
  Five categories — VLA architecture, data, training approaches, dexterous manipulation, RL for VLA — plus 8 trend analyses and per-paper appendix entries (~37 papers).
- **[[CoRL 2025 — VLA & Manipulation Survey|CoRL-2025-VLA-Manipulation-Survey]]** *(compiled in retrospect)*
  Seven sections plus a CoRL 2025 → ICLR 2026 lineage map. Covers the π0.5 flagship + 14 standout papers (awards, DSRL, DreamGen, DexUMI, …).

## What's new

*Most recent additions — newest first.*

- 🆕 **[[Cross-Embodiment Training Review|Review-Cross-Embodiment]]** — 27-paper cross-paper review across 7 categories (X-VLA, XR-1, UniVLA, X-Sim, DexUMI, Gemini Robotics 1.5, GR00T, π0.7, …). Frames the π0.7 UR5e zero-shot result against the AnyBody extrapolation falsifier.
- 🆕 **[[VLA Memory Architectures Review|Review-VLA-Memory]]** — 18-paper cross-paper review across 6 categories (MEM, MemoryVLA, HAMLET, MemER, SAM2Act+, ContextVLA, CronusVLA, …). Practical decision guide for shipping VLAs.
- 🆕 **[[π0.7 in-depth review|Review-pi07]]** and **[[VLM4VLA in-depth review|Review-VLM4VLA]]** — long-form per-paper reviews with paper figures, accuracy tables, ablations, limitations.
- 🆕 **[[π0.7|ICLR-2026-pi07]]** *(Apr 16, 2026)* — Physical Intelligence's new steerable generalist. Matches RL-specialist performance out-of-the-box, shows compositional generalization (operates a never-seen air fryer), and zero-shots UR5e laundry folding at expert teleoperator level. See [[π series evolution|pi-series-evolution]] for the π0 → π0.7 side-by-side.
- 🆕 **[[CoRL 2025 — VLA & Manipulation Survey|CoRL-2025-VLA-Manipulation-Survey]]** — retrospective compilation with the flagship [[π0.5|CoRL-2025-pi05]] and 14 standout papers.

## How this wiki is organized

```
Home
├── 1. Conferences (by venue)
│   ├── ICLR
│   │   └── ICLR 2026
│   │       ├── VLA & Manipulation Survey  (overview, trends, reading list)
│   │       └── Per-paper pages           (one wiki page per paper)
│   ├── CoRL
│   │   └── CoRL 2025
│   │       ├── VLA & Manipulation Survey
│   │       └── Per-paper pages
│   └── ICML / CVPR / IROS                 (placeholders)
│
├── 2. Topics (by research theme)
│   └── RL                                 (cross-venue RL for VLA)
│
└── 3. In-depth reviews (long-form)
    ├── Per-paper:  π0.7, VLM4VLA
    └── Cross-paper: Memory, Cross-Embodiment
```

Papers are leaf nodes reachable from all three axes. A paper published at ICLR 2026 on RL will appear under `ICLR → ICLR 2026`, under `Topics → RL`, and — if covered — in the relevant cross-paper in-depth review.

Per-paper pages follow a fixed format:
- **Metadata** — venue, category, links to arXiv / OpenReview / project page
- **Approach diagram** — a mermaid flowchart describing the paper's pipeline (so you can grasp the method at a glance even without the original figures)
- **Problem → Method → Results → Significance** — same four-field structure as the survey appendix
- **Links** — pointer to the original paper, project page, and code where available

In-depth review pages go further: they include the original paper's key figures (with attribution), full accuracy tables, ablation breakdowns, stated and inferred limitations, and — for cross-paper reviews — a taxonomy with pros, cons, and a practical decision guide.

## Contributing

When adding a new paper page, follow the template at `_Paper-Template.md`. Each page should:
1. Live at the path `<Venue>-<Year>-<short-name>.md` (e.g., `ICLR-2026-PLD.md`).
2. Use a **mermaid diagram** rather than embedding figures from the original paper (copyright).
3. Link back to the year's survey page.

## Disclaimer

Summaries are compiled from public listings (conference websites, arXiv abstracts, OpenReview, author blogs, project pages) at the time the page was created. They are not substitutes for reading the original papers — verify numbers and technical details against the source before citing.
