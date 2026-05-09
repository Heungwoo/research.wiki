# VLMgineer — VLMs as Robotic Toolsmiths

> **Venue:** ICLR 2026
> **Category:** Embodied reasoning · Tool design
> **Trend tag:** Co-design / VLM creativity

## Approach diagram

```mermaid
flowchart LR
  Task[Task spec] --> VLM[VLM proposes tool geometry + action plan]
  VLM --> Evo[Evolutionary search<br/>refine geometry & policy]
  Evo --> Out[Co-designed tool + policy]
```

## Problem
Most robot-learning work fixes the gripper/tool and improves the controller. The paper asks the inverse question: can foundation models **invent the tool** so that control becomes easy? Tool geometry is reframed as a form of physical intelligence complementary to the policy.

## Method
VLMgineer pairs a Vision-Language Model — used to propose creative tool shapes and corresponding manipulation strategies — with an **evolutionary search** loop that iteratively refines both the tool geometry and the control policy. Tools and policies are generated from scratch in an end-to-end co-design loop rather than fine-tuning predefined tools.

## Results
- VLMgineer-designed tool+policy pairs consistently outperform human-specified VLM designs and human-crafted tools across diverse manipulation scenarios (specific numbers not stated in abstract).
- Successful sim-to-real transfer reported.
- Authors plan to release benchmark + code.

## Significance
Pushes VLA-adjacent research beyond "policy as the only learnable thing" — the **morphology** of the tool itself becomes a search variable. Connects to the trend of using foundation models for higher-level design decisions rather than just action prediction.

## Links
- OpenReview: <https://openreview.net/forum?id=nESyz4PvJL>

## Related pages
- [[OmniEVA|ICLR-2026-OmniEVA]]
- [[From Seeing to Doing|ICLR-2026-From-Seeing-To-Doing]]

← Back to [[ICLR-2026]]
