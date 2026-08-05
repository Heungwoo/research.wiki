# HiWET: Hierarchical World-Frame End-Effector Tracking for Long-Horizon Humanoid Loco-Manipulation

> **Venue:** RSS 2026 (Sydney, Jul 13–17) · **Session:** Humanoids · paper **#30**
> **Authors:** Zhanxiang Cao, Liyun Yan, Yang Zhang, Sirui Chen, Jianming Ma, Tianyue Zhan, Shengcheng Fu, Yufei Jia, Cewu Lu, Yue Gao
> **Program page:** <https://roboticsconference.org/program/papers/30/>

*Reference page generated from the official RSS 2026 program — the abstract below is **verbatim** from the program page (verified snapshot, Jul 2026). Trend placement and neighbors: [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]].*

## Abstract

Humanoid loco-manipulation requires executing precise manipulation tasks while maintaining dynamic stability amid base motion and impacts. Existing approaches typically formulate commands in body-centric frames, fail to inherently correct cumulative world-frame drift induced by legged locomotion. We reformulate the problem as world-frame end-effector tracking and propose HiWET, a hierarchical reinforcement learning framework that decouples global reasoning from dynamic execution. The high-level policy generates subgoals that jointly optimize end-effector accuracy and base positioning in the world frame, while the low-level policy executes these commands under stability constraints. We introduce a Kinematic Manifold Prior (KMP) that embeds the manipulation manifold into the action space via residual learning, reducing exploration dimensionality and mitigating kinematically invalid behaviors. Extensive simulation and ablation studies demonstrate that HiWET achieves precise and stable end-effector tracking in long-horizon world-frame tasks. We validate zero-shot sim-to-real transfer of the low-level policy on a physical humanoid, demonstrating stable locomotion under diverse manipulation commands. These results indicate that explicit world-frame reasoning combined with hierarchical control provides an effective and scalable solution for long-horizon humanoid loco-manipulation.

## Wiki context

Related topic reviews: [[Review-Humanoid-VLA]] · [[Review-System-0-1-2]]

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
