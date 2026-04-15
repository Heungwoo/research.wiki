# VLA / Manipulation Research Wiki

A living survey of recent papers on **Vision-Language-Action (VLA) models** and **robot manipulation**, organized by venue and year.

## Conferences

| Venue | Description | Status |
|---|---|---|
| [[ICLR]] | International Conference on Learning Representations | 2026 survey live |
| [[ICML]] | International Conference on Machine Learning | placeholder |
| [[CVPR]] | Computer Vision and Pattern Recognition | placeholder |
| [[CoRL]] | Conference on Robot Learning | placeholder |
| [[IROS]] | International Conference on Intelligent Robots and Systems | placeholder |

## Latest survey

- **[[ICLR 2026 — VLA & Manipulation Survey|ICLR-2026-VLA-Manipulation-Survey]]** *(April 2026)*
  Five categories — VLA architecture, data, training approaches, dexterous manipulation, RL for VLA — plus 8 trend analyses and per-paper appendix entries (~37 papers).

## How this wiki is organized

```
Home
├── ICLR
│   └── ICLR 2026
│       ├── VLA & Manipulation Survey  (overview, trends, reading list)
│       └── Per-paper pages           (one wiki page per paper)
├── ICML / CVPR / CoRL / IROS         (placeholders for future surveys)
```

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
