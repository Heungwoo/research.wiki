# RFS — Residual Flow Steering for Dexterous Manipulation

> **Venue:** ICLR 2026
> **Category:** Dexterous Manipulation / RL
> **Trend tag:** Trends 3 + 6

## Approach diagram

```mermaid
flowchart LR
  Obs[Observation] --> Base[Base flow-matching policy<br/>FROZEN<br/>provides coarse trajectories]
  Obs --> Res[Small residual 'steering' policy<br/>trained with RL]
  Base --> Sum((+))
  Res --> Sum
  Sum --> Act[Final action<br/>fine contact-level corrections]
```

## Problem
Contact-rich dexterous manipulation (deformable objects, in-hand) is hard to learn by **pure imitation** — small contact-dynamics deviations compound quickly. **Full policy RL** is unstable because it destabilizes pretrained weights.

## Method
Apply the **residual-RL pattern** (same family as [[PLD|ICLR-2026-PLD]]) specifically to dexterous manipulation. A **base flow-matching policy** provides coarse trajectories; a small **residual "steering" policy** trained with RL makes fine contact-level corrections. The residual is specifically a **flow-field correction** that integrates with the base flow-matching action expert.

## Results
Stabilizes fine-grained dexterous tasks where pure imitation and pure RL both fail. Sample efficiency far better than training a full policy from scratch.

## Significance
Brings the residual-RL approach from tabletop manipulation ([[PLD|ICLR-2026-PLD]]) to dexterity. Combined with [[EgoDex|ICLR-2026-EgoDex]] (data) and [[UniHM|ICLR-2026-UniHM]] (generalist backbone), RFS is the **fine-tuning** pillar of the "dexterity enters data + RL era" story.

## Links
- ICLR 2026 listing

## Related pages
- [[PLD|ICLR-2026-PLD]] (residual-RL ancestor)
- [[π0.6|ICLR-2026-pi06]] (base policy candidate)
- [[EgoDex|ICLR-2026-EgoDex]]
- [[UniHM|ICLR-2026-UniHM]]

← Back to [[ICLR-2026]] · Topic: [[RL]]
