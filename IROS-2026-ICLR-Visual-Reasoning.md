# IROS 2026 — ICLR: In-Context Imitation Learning with Visual Reasoning

> **Venue:** IROS 2026 (Pittsburgh) · paper **#268** · **University of Southern California · Autodesk Research** (Nguyen, Yuan, Wei, Li, Seita, Wang).
> **The in-context-imitation datapoint of IROS 2026** — augment demonstration prompts with **visual reasoning traces** (anticipated future trajectories in image space) so the policy mimics *intent*, not just actions. *(Note: "ICLR" here is the paper's name, not the conference.)* Companions: [[In-Context Imitation|Review-In-Context-Imitation]] · [[RoboMME|Review-RoboMME]] · [[IROS 2026 survey|IROS-2026-VLA-Manipulation-Survey]].

## 1. Problem
In-context imitation learning lets robots adapt to new tasks from a few demos **without additional training** — but existing approaches **condition only on state–action trajectories** and lack an explicit representation of **task intent**. In ambiguous settings *the same actions can serve different objectives*, so action-only prompts underperform.

## 2. Method
**ICLR** augments the demonstration prompt with **structured visual reasoning traces** — *anticipated future robot trajectories rendered in image space* — and **jointly learns to generate the reasoning traces and the low-level actions in one autoregressive transformer**. The policy thus mimics **not only action prediction but the reasoning process that leads to those actions** — embodied visual chain-of-thought for in-context demo-following.

## 3. Results
- Sim + real-world manipulation: **consistent improvements in success rate and generalization to unseen tasks and novel object configurations** vs other in-context imitation methods.
- Take-away: *embodied visual reasoning* is a promising axis for robust robotic in-context learning.

## 4. Why it matters (in-context / memory lens)
ICLR maps directly onto the [[In-Context Imitation|Review-In-Context-Imitation]] taxonomy as an **token-sequence ICL (E) × visual-reasoning** hybrid: the demo is context, and the added *image-space reasoning trace* is the "intent" channel that pure state-action prompts lack — the same gap [[RoboMME|Review-RoboMME]]'s Imitation (procedural-memory) suite probes. It pairs with IROS 2026's other in-context entries — **RoboSSM** (state-space long-context ICL) and **RoboTTT**-style fast-weight memory — to show the [[survey §5.2|IROS-2026-VLA-Manipulation-Survey]] point: **in-context imitation is maturing from "condition on trajectories" to "condition on reasoned intent."** The visual-reasoning-trace idea also echoes the subgoal/keyframe-imagination line ([[π0.7|PI-pi07]], HALO's EM-CoT).

**Limitations (reviewer):** generating image-space traces adds an inference step (latency vs pure action ICL); trace quality bounds action quality; evaluated on manipulation tasks, not long-horizon compositional suites.

## 5. Links
- Official program: [IROS 2026](https://2026.ieee-iros.org/program/) (paper #268) · survey: [[IROS 2026|IROS-2026-VLA-Manipulation-Survey]]
- Related: [[In-Context Imitation|Review-In-Context-Imitation]] · [[RoboMME|Review-RoboMME]] · [[RoboTTT|Review-RoboTTT]] · [[VLA Memory|Review-VLA-Memory]]

← Back to [[IROS 2026 survey|IROS-2026-VLA-Manipulation-Survey]] · [[Home]]
