# Knowledge Insulation — Train Fast, Run Fast, Generalize Better

> **Venue:** NeurIPS 2025 **(Spotlight)** · **Authors:** Driess, Springenberg, Ichter, Yu, Li-Bell, Pertsch, Ren, Walke, Vuong, Shi et al. — **Physical Intelligence** · **arXiv:** [2505.23705](https://arxiv.org/abs/2505.23705)
> **Category:** VLA Architecture / Training
> **Significance:** Published formalism bridging [[π0.5|CoRL-2025-pi05]] → [[π0.6|ICLR-2026-pi06]] → [[π0.7|ICLR-2026-pi07]]

## Approach diagram

```mermaid
flowchart LR
  V[Vision] --> VLM[VLM backbone]
  L[Language] --> VLM
  VLM -- FAST-tokenized actions --> CE[Cross-entropy loss<br/>trains VLM representation]
  VLM -- conditioning features --> AE[Continuous action expert<br/>flow-matching]
  AE --> A[Actions]
  AE -. 🚫 NO gradient propagation back to VLM .-> VLM
```

## Problem
Training a continuous flow-matching action expert attached to a VLM has a quiet failure mode: the action-expert loss back-propagates into the VLM and **corrupts language-grounded representations** (the thing you paid web-scale pretraining to get). Naive joint training degrades generalization; training the VLM only on language and bolting on a frozen action head leaves performance on the table. Prior π-series work had the recipe informally; it needed to be published and ablated.

## Method
**Knowledge Insulation (KI)** does two things at once:
1. **VLM training signal via FAST-discretized actions.** Continuous actions are tokenized (FAST, DCT-based) and used as **discrete prediction targets** for the VLM — training its representations with the stable cross-entropy objective it was built for.
2. **Continuous action expert** attends the VLM's conditioning features and is trained with flow matching to produce continuous actions.
3. **The gradient from the action expert is blocked** from propagating back into the VLM. The VLM is trained only by its own cross-entropy loss on FAST tokens + standard co-training tasks.

Net effect: **same VLM learns from discrete action supervision AND is used as conditioning for continuous control — but its parameters are insulated from the continuous-head gradient.**

## Results
- π0.5-KI (the KI-trained variant of π0.5) matches or exceeds joint-trained counterparts on standard benchmarks.
- Generalizes better on open-world evaluations.
- The recipe used directly in **[[π0.6|ICLR-2026-pi06]]** (Nov 2025) and **[[π0.7|ICLR-2026-pi07]]** (Apr 2026).

## Significance
The cleanest published bridge from CoRL 2025 to ICLR 2026:
- [[π0.5|CoRL-2025-pi05]] (Oral, Apr 2025) used an informal version;
- **KI (Dec 2025)** formalizes and ablates it;
- [[π0.6|ICLR-2026-pi06]] (Nov 2025) and [[π0.7|ICLR-2026-pi07]] (Apr 2026) inherit it verbatim — "Knowledge Insulation" appears in both as a cited training recipe.

Also a conceptual generalization: "insulate pretrained representations from task-specific gradients" is now the default pattern across [[FASTER|ICLR-2026-FASTER]], [[OmniSAT|ICLR-2026-OmniSAT]], and [[HyperVLA|ICLR-2026-HyperVLA]] (different realizations of the same principle).

## Links
- arXiv: https://arxiv.org/abs/2505.23705
- NeurIPS virtual page: https://neurips.cc/virtual/2025/poster/117079
- OpenReview: https://openreview.net/forum?id=cb0xbZ3APM
- Project page: https://www.pi.website/research/knowledge_insulation
- OpenPi: https://github.com/Physical-Intelligence/openpi

## Related pages
- [[π0.5|CoRL-2025-pi05]] (informal predecessor)
- [[π0.6|ICLR-2026-pi06]] · [[π0.7|ICLR-2026-pi07]] (direct descendants)
- [[π series evolution|pi-series-evolution]]
- [[Review: VLA Architectures|Review-VLA-Architecture]]

← Back to [[NeurIPS-2025]]
