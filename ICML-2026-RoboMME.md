# RoboMME — Benchmarking and understanding memory for robotic generalist policies

> **Venue:** ICML 2026 (Oral)
> **Category:** Analysis-Insight
> **Affiliations:** University of Michigan; Stanford; Figure AI
> **Traction (2026-06-09):** ★111 GitHub · 6 citations (arXiv preprint)

> 📖 **In-depth review** with the paper's figures, full results tables, and the memory-implementation breakdown: **[[Review-RoboMME]]**

## Problem
Memory is critical for long-horizon and history-dependent robotic manipulation, tasks that involve counting repeated actions or manipulating objects that become temporarily occluded. Recent VLA models have begun adding memory mechanisms, but their evaluations remain confined to narrow, non-standardized settings, which limits systematic understanding, comparison, and progress measurement.

## Method
- Introduces **RoboMME**, a large-scale standardized benchmark for evaluating and advancing VLA models on long-horizon, history-dependent scenarios.
- Comprises **16 manipulation tasks** built under a carefully designed taxonomy spanning **temporal, spatial, object, and procedural memory**.
- Develops a suite of **14 memory-augmented VLA variants built on the π0.5 backbone** to systematically explore different memory representations across multiple integration strategies.
- Compares memory designs head-to-head under a shared backbone and task taxonomy.

## Results
The headline scope is **16 manipulation tasks ... 14 memory-augmented VLA variants built on the π0.5 backbone**. Experimental results show that the effectiveness of memory representations is highly task-dependent, with each design offering distinct advantages and limitations across different tasks. The abstract reports this as a qualitative cross-design finding rather than a single aggregate score.

## Significance
RoboMME is an insight/analysis and benchmark contribution rather than a new architecture: its value is that it evaluates diverse memory structures, temporal, spatial, object, and procedural, on a common π0.5 backbone, turning an ad-hoc design question into a standardized comparison. The finding that no single memory representation dominates and that effectiveness is strongly task-dependent gives the field a principled testbed and a clear message: memory for generalist policies must be matched to task structure. In the 2026 VLA landscape, where long-horizon and occlusion-heavy tasks are a frontier, this standardization is timely.

## Links
- arXiv: [2603.04639](https://arxiv.org/abs/2603.04639)
- ICML 2026: https://icml.cc/virtual/2026/poster/65933
- Code: [RoboMME/robomme_benchmark](https://github.com/RoboMME/robomme_benchmark)

← Back to [[ICML-2026]]
