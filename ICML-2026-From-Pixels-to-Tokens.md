# From Pixels to Tokens — A systematic study of latent-action supervision for VLAs

> **Venue:** ICML 2026 (Oral)
> **Category:** Analysis-Insight
> **Affiliations:** Renmin University (KBReasoning)
> **Traction (2026-06-09):** ★28 GitHub · 0 citations (arXiv preprint)

## Problem
Latent actions are widely used as an intermediate representation that lets vision-language-action (VLA) models learn consistently across heterogeneous datasets. But the ways people supervise VLAs with latent actions are fragmented across the literature and have never been compared head-to-head under a common setup. This makes it unclear which latent-action supervision design actually works best and when.

## Method
- Structures the design space of latent-action supervision along two perspectives: (i) regularizing the trajectory via **image-based latent actions**, and (ii) unifying the target space via **action-based latent actions**.
- Instantiates and compares **four representative integration strategies** under a single unified VLA baseline, so differences come from the supervision formulation rather than incidental architecture changes.
- Tests the strategies across task types to surface a formulation-task correspondence.
- Examines latent-action supervision in mixed-data training regimes.

## Results
The study reveals a clear formulation-task correspondence: image-based latent actions benefit long-horizon reasoning, whereas action-based latent actions excel at complex motor coordination. The headline finding is that **directly supervising the VLM with discrete latent action tokens yields the most effective performance**. Experiments also give initial evidence that latent-action supervision helps in mixed-data settings. The abstract reports these as qualitative comparative findings rather than a single benchmark number.

## Significance
This is an insight/analysis paper rather than a new architecture: its contribution is settling, under a controlled baseline, how latent-action supervision should be wired into VLAs. The takeaway that discrete latent action tokens supervised directly on the VLM win, plus the image-vs-action formulation split, gives practitioners a principled default rather than ad-hoc choices. In the crowded 2026 VLA landscape where latent actions are a common scaling lever for cross-embodiment data, this kind of systematic disambiguation is valuable groundwork.

## Links
- arXiv: [2605.04678](https://arxiv.org/abs/2605.04678)
- ICML 2026: https://icml.cc/virtual/2026/poster/63621
- Code: [RUCKBReasoning/From_Pixels_to_Tokens](https://github.com/RUCKBReasoning/From_Pixels_to_Tokens)

← Back to [[ICML-2026]]
