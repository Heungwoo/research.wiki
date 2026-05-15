# Action-Sketcher — From Reasoning to Action via Visual Sketches for Long-Horizon Robotic Manipulation

> **Venue:** CVPR 2026 *(Highlight)*
> **Category:** Reasoning / CoT VLA (image-space reasoning)
> **Trend tag:** Trend 4
> **Affiliations:** PKU + BAAI + U Sydney + CASIA

## Approach diagram

```mermaid
flowchart LR
  OBS["current obs<br/>+ language goal"] --> FM["foundation model<br/>VLM"]
  FM --> SEE["See — perceive scene"]
  SEE --> THINK["Think — decide intent"]
  THINK --> SKETCH["Sketch — emit points,<br/>arrows, boxes on the image"]
  SKETCH --> HUMAN_OPT["optional: human edits<br/>the sketch"]
  HUMAN_OPT --> ACT["Act — low-level policy<br/>conditioned on sketch"]
```

## Problem

Reasoning VLAs that emit text CoT are not human-readable in the same sense that *the picture of what should happen* is. For long-horizon manipulation, an interpretable visual trace would let a human (a) understand what the policy is about to do, and (b) **correct it before the action**.

## Method

The **See–Think–Sketch–Act** loop. A VLM observes, reasons, and emits a **human-readable sketch** on the image — points, arrows, and boxes annotating the next goal. The low-level policy is conditioned on the sketch. A human-in-the-loop variant lets the operator *edit the sketch* before execution, correcting the policy's intent without retraining.

## Results

Reports gains over text-CoT and frame-CoT baselines on long-horizon manipulation tasks. The human-in-the-loop sketch correction is the headline qualitative result.

## Significance

Action-Sketcher's sketches are the cleanest **interpretable interface** between a VLM's reasoning and a low-level policy published to date — strictly easier to inspect and edit than generated subgoal images (which require pixel-level scrutiny) or text plans (which require reading). Sits adjacent to CVPR 2025's **CrayonRobo** (which takes sketches as input, not output); Action-Sketcher closes the loop by *generating* the sketches.

## Links

- arXiv: [2601.01618](https://arxiv.org/abs/2601.01618)
- Project: `action-sketcher.github.io`

## Related pages

- [[Goal-Image Conditioning review|Review-Goal-Image-Conditioning]] — the "visual reasoning interface" family
- [[CoT-VLA|CVPR-2025-VLA-Manipulation-Survey]] (subgoal-image CoT predecessor)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
