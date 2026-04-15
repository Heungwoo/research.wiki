# RoboCasa365 — Large-Scale Simulation Framework for Generalist Robots

> **Venue:** ICLR 2026 · **Project:** [robocasa.ai](https://robocasa.ai/)
> **Category:** Data / Benchmark
> **Trend tag:** Trend 5

## Approach diagram

```mermaid
flowchart LR
  Proc[Procedural generation] --> K[2,500 kitchen scenes]
  K --> Tasks[365 everyday tasks]
  Tasks --> Tele[~600 h human teleop]
  Tasks --> Synth[~1,600 h synthetic demos]
  Tele --> Train[Train generalist policy]
  Synth --> Train
  Train --> Bench[Evaluation:<br/>multi-task · foundation training · lifelong]
```

## Problem
Real teleop data is expensive and hard to scale. Simulation is cheap but historically too brittle and unrealistic to produce policies that transfer to real robots. The gap is closing — but no publicly available simulation dataset existed at the **scale required for generalist-policy training**.

## Method
**365 tasks** across **2,500 procedurally-generated kitchen environments**, totaling ~**2,200 hours** of demonstration data: roughly 600 h of human teleop + ~1,600 h of synthetically generated demonstrations. Benchmark supports evaluation in multi-task, foundation-model-training, and lifelong-learning settings.

## Results
Policies trained on RoboCasa365 transfer to real kitchen manipulation tasks with significantly less real-world fine-tuning than previous sim-trained baselines — suggesting the **quality bar for synthetic data has been crossed**.

## Significance
First publicly available simulation dataset with the scale, diversity, and quality needed for foundation-model-style training. Demonstrates that synthetic demonstrations can usefully **augment** (not replace) human teleop, validating a recipe that academic groups without large teleop farms can follow.

## Links
- Project: https://robocasa.ai/
- ICLR poster: https://iclr.cc/virtual/2026/poster/10006981
- GitHub: https://github.com/robocasa/robocasa

## Related pages
- [[EgoDex|ICLR-2026-EgoDex]] (the human-video data scaling alternative)

← Back to [[ICLR-2026]]
