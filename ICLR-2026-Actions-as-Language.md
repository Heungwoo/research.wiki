# Actions as Language — Fine-Tuning VLMs into VLAs Without Catastrophic Forgetting

> **Venue:** ICLR 2026
> **Category:** Training Approach
> **Trend tag:** Trend 2

## Approach diagram

```mermaid
flowchart LR
  D[Existing teleop dataset] --> Re[Relabel with subtask text<br/>+ intermediate motion plans]
  Re --> Stream[Token stream:<br/>language ↔ actions ↔ language ↔ ...]
  Stream --> LM[Standard language modeling loss<br/>actions are 'just another modality']
  LM --> M[Fine-tuned VLA<br/>preserves VQA + reasoning]
```

## Problem
Fine-tuning a VLM into a VLA typically causes **catastrophic forgetting**: the resulting model's VQA and language capabilities degrade. Gradient updates focused on action prediction perturb the shared backbone. Users were forced to choose between strong language reasoning and strong action prediction.

## Method
Relabel existing robot datasets with **subtask text** and **intermediate motion plans**, treating actions as **just another language modality**. The fine-tuning loss is a standard language-modeling loss where action tokens are interleaved with natural language. Keeps the training signal aligned with the original VLM objective → no domain shift, no forgetting.

## Results
Competitive manipulation performance **without** the VQA degradation seen in prior VLA fine-tuning. The resulting model retains base VLM language capabilities.

## Significance
Reframes VLA fine-tuning as an **instruction-tuning** problem rather than a modality-injection problem. A cheap trick: no architectural change, just different relabeling. With [[InstructVLA|ICLR-2026-InstructVLA]] this paper establishes that "catastrophic forgetting in VLA fine-tuning" is now a solved problem.

## Links
- ICLR 2026 listing

## Related pages
- [[InstructVLA|ICLR-2026-InstructVLA]] (architectural counterpart)

← Back to [[ICLR-2026]]
