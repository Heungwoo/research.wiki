# GS-Playground: A High-Throughput Photorealistic Simulator for Vision-Informed Robot Learning

> **Venue:** RSS 2026 (Sydney, Jul 13–17) · **Session:** Datasets and Benchmarks · paper **#93**
> **Authors:** Yufei Jia, Heng Zhang, Ziheng Zhang, Lei Han, Junzhe Wu, Mingrui Yu, Zifan Wang, Dixuan Jiang, Zheng Li, Chenyu Cao, Zhuoyuan Yu, Xun Yang, Haizhou Ge, Yuchi Zhang, Jiayuan Zhang, Zhenbiao Huang, Tianle Liu, Shenyu Chen, Jiacheng Wang, Bin Xie, ...more>
> **Program page:** <https://roboticsconference.org/program/papers/93/>

*Reference page generated from the official RSS 2026 program — the abstract below is **verbatim** from the program page (verified snapshot, Jul 2026). Trend placement and neighbors: [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]].*

## Abstract

Embodied AI research is undergoing a shift toward vision-centric perceptual paradigms. While massively parallel simulators have catalyzed breakthroughs in proprioception-based locomotion, their potential remains largely untapped for vision-centric tasks due to the prohibitive computational overhead of large-scale photorealistic rendering. Furthermore, the creation of simulation-ready 3D assets heavily relies on labor-intensive manual modeling, while the significant sim-to-real physical gap hinders the transfer of contact-rich manipulation policies. To address these bottlenecks, we propose gs_playground, a multi-modal simulation framework designed to accelerate end-to-end perceptual learning. We develop a novel high-performance parallel physics engine, specifically designed to integrate with a batch 3D Gaussian Splatting (3DGS) rendering pipeline to ensure high-fidelity synchronization. Our system achieves a breakthrough throughput of \mathbf{10^4} FPS at \mathbf{640 × 480} resolution, significantly lowering the barrier for large-scale visual RL. Additionally, we introduce an automated Real2Sim workflow that reconstructs photorealistic, physically consistent, and memory-efficient environments, streamlining the generation of complex simulation-ready scenes. Extensive experiments on locomotion, navigation, and manipulation demonstrate that gs_playground effectively bridges the perceptual and physical gaps across diverse embodied tasks. We will open-source the full-stack framework to empower the research community.

## Wiki context

Related topic reviews: [[Review-VLA-Evaluation]]

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
