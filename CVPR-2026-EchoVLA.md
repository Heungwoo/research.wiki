# EchoVLA — Synergistic Declarative Memory for VLA-Driven Mobile Manipulation

> **Venue:** CVPR 2026 *(likely — pending CVF virtual-page confirmation)*
> **Category:** Mobile Manipulation / Memory
> **Trend tag:** Trend 1
> **Affiliations:** SYSU + Huawei

## Approach diagram

```mermaid
flowchart LR
  EXP["episode experience"] --> SS["spatial-semantic<br/>scene map"]
  EXP --> ET["episodic task memory"]
  SS --> DM["declarative memory<br/>brain-inspired"]
  ET --> DM
  DM --> VLA["mobile-manipulation VLA"]
  OBS["current obs"] --> VLA
  VLA --> ACT["mobile manipulation action"]
```

## Problem

Mobile manipulation requires both **spatial memory** (where things are in the environment) and **episodic memory** (what the robot just did and how it went). Most VLAs have neither; the few that do treat them as a single bank.

## Method

A **brain-inspired declarative memory** with two complementary stores:

- **Spatial-semantic scene map** — persists the layout of objects and rooms in the environment.
- **Episodic task memory** — persists recent task experience, including failures and recoveries.

The two are jointly queried by the VLA, with mutual reference (the spatial map's affordances inform the episodic interpretation, and vice versa).

## Results

Reports gains on long-horizon mobile manipulation suites. Details on project page.

## Significance

EchoVLA's bet: **mobile manipulation needs cortical-style memory**, not LLM-style context-window memory. The split between spatial-semantic and episodic stores mirrors the cognitive-science distinction; the empirical question is whether the split helps. CVPR 2026 will be the first venue to evaluate the bet at scale.

## Links

- arXiv: [2511.18112](https://arxiv.org/abs/2511.18112)

## Related pages

- [[VLA Memory|Review-VLA-Memory]] · [[OptimusVLA|CVPR-2026-OptimusVLA]] (sister dual-memory paper)
- [[CVPR 2026 survey|CVPR-2026-VLA-Manipulation-Survey]]

← Back to [[CVPR-2026]]
