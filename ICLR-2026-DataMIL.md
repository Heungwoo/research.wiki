# DataMIL — Datamodel-Based Data Selection for Imitation Learning

> **Venue:** ICLR 2026
> **Category:** Data · Imitation learning
> **Trend tag:** Policy-aware data curation

## Approach diagram

```mermaid
flowchart LR
  Big[Large robot dataset] --> DM[Datamodel: per-sample impact on policy]
  Spec[Task-specific data] --> Surr[Surrogate loss<br/>no real-world rollouts]
  DM --> Sel[Select beneficial subset]
  Surr --> Sel
  Sel --> Pol[Imitation-learned policy]
```

## Problem
Pretraining on large robot datasets helps generalist policies but often **hurts** specialized-task performance when naively combined with task-specific data. Standard heuristics — semantic or visual similarity filters — do not reliably identify which prior-data samples actually help the downstream policy.

## Method
DataMIL applies the **datamodels** paradigm to imitation learning: estimate each training sample's causal impact on the policy's downstream success and select beneficial subsets. Crucially, it replaces expensive real-world rollouts during selection with a **surrogate loss on task-specific data**, making the procedure usable on real robots without environment rollout budgets.

## Results
- Validated on **60+** simulation and real-world manipulation tasks.
- Includes experiments on **Open X-Embodiment (OXE)**.
- Reports consistent success-rate gains over prior data-selection methods (specific deltas not stated in abstract).

## Significance
Data selection becomes **policy-aware** rather than feature-aware — the policy itself defines which samples are useful. A practical recipe for the increasingly common workflow of fine-tuning a generalist policy on a narrow target task using a giant heterogeneous prior dataset.

## Links
- OpenReview: <https://openreview.net/forum?id=AcTsKglDdh>

## Related pages
- [[LBM Co-training Study (TRI)|ICLR-2026-LBM-Cotraining]]
- [[Hybrid Training|ICLR-2026-Hybrid-Training]]

← Back to [[ICLR-2026]]
