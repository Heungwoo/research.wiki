# Embodied-R1 — Reinforced Embodied Reasoning for General Robotic Manipulation

> **Venue:** ICLR 2026
> **Category:** Training / RL
> **Trend tag:** Trends 2 + 3

## Approach diagram

```mermaid
flowchart LR
  Img[Image] --> VLM[Pointing VLM]
  Inst[Instruction] --> VLM
  VLM --> R{Pointing primitives}
  R --> REG[REG: refer-to-object]
  R --> RRG[RRG: refer-to-relation]
  R --> OFG[OFG: refer-to-functional-part]
  R --> VTG[VTG: visual trace]
  R --> RFT[Two-stage Reinforced Fine-Tuning<br/>on Embodied-Points-200K]
  RFT --> Pol[Policy with embodiment-agnostic<br/>intermediate representation]
```

## Problem
Chain-of-thought reasoning is typically learned via **supervised** fine-tuning on human-written reasoning traces — expensive and brittle. **Reinforcement-based reasoning** (as in R1-style LLMs) may work better but had not been applied to embodied tasks.

## Method
A **pointing VLM** trained via **Reinforced Fine-Tuning (RFT)**. Intermediate representations are four pointing primitives:
- **REG** — refer to object
- **RRG** — refer to relation-defined place
- **OFG** — refer to functional part (e.g., handle)
- **VTG** — output point sequence as visual trace

These primitives are **embodiment-agnostic**. Training uses a two-stage RFT curriculum on the new **Embodied-Points-200K** dataset (200k trajectory annotations).

## Results
Strong embodied reasoning transfer across manipulation tasks and robots, outperforming SFT-only baselines on generalization metrics.

## Significance
Establishes that **R1-style RL** can be applied to embodied reasoning, not just textual reasoning. The pointing-primitive vocabulary is a promising candidate for the **transferable interface** that Trend 2 calls for.

## Links
- ICLR 2026 listing

## Related pages
- [[Hybrid Training|ICLR-2026-Hybrid-Training]]
- [[InstructVLA|ICLR-2026-InstructVLA]]

← Back to [[ICLR-2026]] · Topic: [[RL]]
