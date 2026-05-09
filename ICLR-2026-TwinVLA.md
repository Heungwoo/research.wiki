# TwinVLA — Bimanual Manipulation by Composing Two Single-Arm VLAs

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Bimanual / data efficiency
> **Trend tag:** Data efficiency / bimanual

## Approach diagram

```mermaid
flowchart LR
  PT[Pretrained single-arm VLA] --> L[Left-arm copy]
  PT --> R[Right-arm copy]
  L --> COORD[Coordinated bimanual VLA]
  R --> COORD
  COORD --> ACT[Bimanual actions<br/>no bimanual pretraining required]
```

## Problem
State-of-the-art bimanual VLAs (e.g., π₀) rely on **large proprietary bimanual datasets** to pre-train. Most groups lack such data, and the existing public route — pre-train on mixed single-arm + bimanual data and then fine-tune — is data-hungry. TwinVLA asks whether two pre-trained single-arm policies can be **composed** to handle bimanual tasks without any bimanual pre-training.

## Method
**Compose two copies of a pretrained single-arm VLA into a coordinated bimanual VLA.** The architecture is modular: the twin policies share the pretrained weights and are coordinated via the design rather than via large-scale bimanual data. Fine-tuning happens only on the target bimanual tasks. (Specific coordination mechanism details not stated in abstract.)

## Results
- Outperforms a comparably-sized monolithic **RDT-1B** baseline **without any bimanual pre-training**.
- Narrows the gap to **π₀**, which uses proprietary bimanual data.
- Comparable or better performance across diverse bimanual tasks in simulation and on real robots. (Specific success-rate numbers not stated in abstract.)

## Significance
A practical recipe for groups without proprietary bimanual data: **buy two single-arm policies, glue them**. Argues that bimanual coordination is largely an **architectural** problem given strong single-arm priors, not a data-scale problem — a counterpoint to the π₀-style "more bimanual data" hypothesis. Aligns with the broader 2026 trend toward modular, composable VLAs (cf. [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]]).

## Links
- OpenReview: https://openreview.net/forum?id=jG9W6nAwVz

## Related pages
- [[Compose Your Policies|ICLR-2026-Compose-Your-Policies]] — policy composition
- [[π0.6|ICLR-2026-pi06]]
- [[X-VLA|ICLR-2026-X-VLA]]
- [[Survey: VLA & Manipulation|ICLR-2026-VLA-Manipulation-Survey]]

← Back to [[ICLR-2026]]
