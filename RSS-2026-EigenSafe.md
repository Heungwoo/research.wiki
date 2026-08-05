# EigenSafe: A Spectral Framework for Learning-Based Probabilistic Safety Assessment

> **Venue:** RSS 2026 (Sydney, Jul 13–17) · **Session:** Imitation learning 2 · paper **#146**
> **Authors:** Inkyu Jang, Jonghae Park, Sihyun Cho, Chams Eddine Mballo, Claire Tomlin, H. Jin Kim
> **Program page:** <https://roboticsconference.org/program/papers/146/>

*Reference page generated from the official RSS 2026 program — the abstract below is **verbatim** from the program page (verified snapshot, Jul 2026). Trend placement and neighbors: [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]].*

## Abstract

We present EigenSafe, an operator-theoretic framework for safety assessment of learning-enabled stochastic systems. In many robotic applications, the dynamics are inherently stochastic due to factors such as sensing noise and environmental disturbances, and it is challenging for conventional methods such as Hamilton-Jacobi reachability and control barrier functions to provide a well-calibrated safety critic that is tied to the actual safety probability. We derive a linear operator that governs the dynamic programming principle for safety probability, and find that its dominant eigenpair provides critical safety information for both individual state-action pairs and the overall closed-loop system. The proposed framework learns this dominant eigenpair, which can be used to either inform or constrain policy updates. We demonstrate that the learned eigenpair effectively facilitates safe reinforcement learning. Further, we validate its applicability in enhancing the safety of learned policies from imitation learning through robot manipulation experiments using a UR3 robotic arm in a food preparation task.

## Wiki context

Related topic reviews: [[Review-LBM-Cotraining]] · [[RL]]

← Back to [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]] · [[Home]]
