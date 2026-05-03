# In-Depth Review — Steerable VLA Policies for Embodied Reasoning and Hierarchical Control

> **Paper:** *Steerable Vision-Language-Action Policies for Embodied Reasoning and Hierarchical Control*
> **Authors:** William Chen, Jagdeep Singh Bhatia, Catherine Glossop, Nikhil Mathihalli, Ria Doshi, Andy Tang, Danny Driess, Karl Pertsch, Sergey Levine
> **Affiliations:** UC Berkeley · Stanford · Physical Intelligence (Driess, Pertsch)
> **arXiv:** [2602.13193](https://arxiv.org/abs/2602.13193) · Feb 13, 2026
> **Project page:** https://steerable-policies.github.io/

This page sits in the [[Review-VLA-Architecture|VLA architectures review]] as a **Category F (hierarchical / dual-system) + Category G (reasoning-augmented)** instance, and complements [[Review-System-0-1-2|System 0/1/2 review]] as a concrete realization of explicit S2 steering on top of S1.

---

## 1. TL;DR

Standard hierarchical VLA stacks (GR00T, π0.5, Hi Robot) use **natural-language subtask strings** as the System-2 ↔ System-1 interface. The authors argue this NL bottleneck is too vague to actually steer low-level control — "move arm left" doesn't distinguish 1 cm from 10 cm, and "pick the carrot" doesn't say *which* carrot or *which side* to grasp. Their fix: train **Steerable Policies** that accept a **mixed multi-level command vocabulary** (subtasks + atomic motions + pixel-grounded points + gripper traces + hybrids) generated automatically by a foundation-model annotator. They then drive the steered policy two different ways — (a) a fine-tuned chain-of-thought reasoner, (b) an off-the-shelf API VLM (Gemini) via in-context learning — and beat ECoT, ECoT-Lite, OpenVLA, π0.5, and SayCan-like baselines on real-robot Bridge WidowX evaluations.

The headline contribution is **the interface, not a new architecture** — Steerable Policies are instantiated on existing backbones (**OpenVLA** AR-token and **π0.5** flow-matching) without changing their attention or action head.

---

## 2. Motivation — what the NL bottleneck breaks

```mermaid
flowchart LR
  subgraph Old[Prior hierarchical VLA — NL subtask interface]
    direction LR
    S2A[High-level VLM] --> NL["NL subtask:<br/>'pick up the carrot'"]
    NL --> S1A[Low-level policy]
  end

  subgraph New[Steerable Policies — multi-level command interface]
    direction LR
    S2B[High-level VLM<br/>or Gemini ICL] --> CMD[Steering command at<br/>any of 5 levels]
    CMD --> S1B[Steerable low-level policy<br/>OpenVLA / π0.5]
  end

  classDef old fill:#ffebee,stroke:#c62828,color:#000
  classDef new fill:#e8f5e9,stroke:#2e7d32,color:#000
  class S2A,NL,S1A old
  class S2B,CMD,S1B new
```

Specific failure modes the NL interface causes:
- **Too coarse** — "reach the carrot" can't distinguish overhead approach vs. side approach.
- **Compositionally rigid** — subtask vocabulary is fixed at training time.
- **Spatially ungrounded** — "move left" is unitless; the policy guesses scale.
- **Brittle to phrasing** — paraphrases don't reliably hit the same skill.

The authors quote Sec. 1: NL subtasks "remain too formulaic and vague to induce the full range of physical skills."

---

## 3. The 5-level steering vocabulary

```mermaid
flowchart TB
  subgraph Levels[5 abstraction levels — concurrent during training]
    direction TB
    L1["1. Semantic subtask<br/>'reach for the carrot'"]
    L2["2. Atomic motion<br/>'move left and grasp'"]
    L3["3. Pointing<br/>pixel (u, v) of target"]
    L4["4. Gripper trace<br/>short (u, v) sequence<br/>= proto-trajectory"]
    L5["5. Hybrid<br/>combine any of the above"]
    L1 --> L2 --> L3 --> L4 --> L5
  end

  classDef l fill:#fff9c4,stroke:#f57f17,color:#000
  class L1,L2,L3,L4,L5 l
```

A single training example may attach **multiple levels** to the same trajectory. At inference, the high-level controller picks the **right level per step** — language for easy steps, point or trace when fine spatial control matters. This is the structural claim: **the right abstraction is task- and step-dependent, so the policy needs to accept all of them**.

---

## 4. Architecture — backbone-agnostic

The paper instantiates Steerable Policies on two existing VLA backbones to show the recipe transfers:

| Instantiation | Backbone | Action head | Attention | What's added |
|---|---|---|---|---|
| **Steerable-OpenVLA** | Prismatic 7B (Llama-2 + SigLIP/DINO) | AR discretized tokens | causal LM | Steering tokens prepended to the AR stream |
| **Steerable-π0.5** | PaliGemma-3B | flow-matching expert | block-causal (PaliGemma prefix-LM + bidir on actions) | Steering tokens go into the prefix |

No new attention pattern is introduced. **All capability gain is from the input-side conditioning**, similar in spirit to π0.7's "prompt is the new integration surface" claim — except where π0.7 adds *modalities* (subgoal images, metadata), this paper adds *abstraction levels* of language/spatial commands.

```mermaid
flowchart TB
  subgraph S2[System 2 — high-level controller, 2 variants]
    direction TB
    R1[Variant A: fine-tuned CoT reasoner<br/>VLM emits grounded rationale + steering command]
    R2[Variant B: Gemini API in-context learning<br/>off-the-shelf, no fine-tune]
  end

  S2 --> CMD[Steering command<br/>any of 5 levels — subtask / motion / point / trace / hybrid]

  subgraph S1[System 1 — Steerable low-level policy]
    direction TB
    BB[Backbone — OpenVLA OR π0.5<br/>untouched architecture]
    BB --> ACT[Action chunk]
  end

  CMD --> BB
  OBS[Robot observation] --> BB
  ACT --> ROB[WidowX robot 5 Hz]

  classDef s2 fill:#bbdefb,stroke:#1565c0,color:#000
  classDef cmd fill:#fff9c4,stroke:#f57f17,color:#000
  classDef s1 fill:#c8e6c9,stroke:#2e7d32,color:#000
  class R1,R2 s2
  class CMD cmd
  class BB,ACT s1
```

---

## 5. Method — automated multi-level annotation pipeline

The training data isn't human-labeled at multiple levels — that would not scale. Instead, a **foundation-model (Gemini)-based pipeline** re-labels existing demonstrations:

```mermaid
flowchart LR
  D["Bridge V2 demos<br/>WidowX trajectories"] --> G["Gemini-based labeler"]
  G --> S1["Subtask labels"]
  G --> S2["Atomic-motion labels"]
  G --> S3["Point labels<br/>(u, v) per step"]
  G --> S4["Gripper-trace labels<br/>short (u, v) sequences"]
  G --> S5["Hybrid combinations"]
  S1 --> T["Training data<br/>each frame paired with<br/>multiple steering commands"]
  S2 --> T
  S3 --> T
  S4 --> T
  S5 --> T
  T --> POL["Steerable Policy<br/>OpenVLA or π0.5 fine-tune"]
  classDef data fill:#e1bee7,stroke:#6a1b9a,color:#000
  classDef step fill:#fff9c4,stroke:#f57f17,color:#000
  class D,T data
  class G,S1,S2,S3,S4,S5,POL step
```

Each demo trajectory yields **all 5 levels of steering commands** automatically. During training the policy is conditioned on a randomly sampled level per training example — so at inference any level can drive it.

This pipeline is the practical bottleneck: **the multi-level command quality is upper-bounded by the Gemini labeler's quality**. The paper acknowledges this as a limitation.

---

## 6. Two ways to steer at inference

### 6.1 Fine-tuned chain-of-thought reasoner

A separate VLM is fine-tuned to emit, for each robot observation:
1. A **grounded rationale** ("the carrot is on the left side of the cutting board, the gripper needs to approach from above to avoid the knife")
2. A **steering command at the appropriate level** (often a point or trace for fine steps, language for navigation)

This is in the **ECoT lineage** but with a key difference: rationales are followed by **structured steering primitives** (points, traces) rather than only text — closer to MolmoAct's pointing-as-action than to ECoT's pure-text CoT.

### 6.2 Off-the-shelf API VLM (Gemini) via in-context learning

No fine-tuning on the high level. The authors prompt Gemini with:
- The robot observation
- A few in-context examples of "(observation → multi-level steering command)"
- Ask Gemini to emit the next steering command

This works because the Steerable Policy itself accepts any of the 5 levels — so Gemini can match its emission to whatever level it finds easiest to reason about (often points or short language).

---

## 7. Experimental setup

- **Real-robot platform:** Bridge V2 WidowX 250.
- **Tasks:** four generalization axes — in-distribution / motion generalization / spatial generalization / semantic generalization. Plus long-horizon multi-step tasks for the ICL evaluation.
- **Baselines:**
  - Standard OpenVLA (no steering)
  - Standard π0.5 (no steering)
  - **ECoT-Lite** (chain-of-thought distilled to a small head)
  - **ECoT** (full chain-of-thought)
  - Non-reasoning hierarchical ablation
  - **SayCan-like baseline** (for the ICL long-horizon comparison)

---

## 8. Results — headline numbers

The paper's key claim is that **Steerable Policies + reasoner** beats all of {OpenVLA, π0.5, ECoT, ECoT-Lite, non-reasoning hierarchical} on Bridge WidowX across all four generalization axes. Specific percentages are in Figs. 5–6 of the paper PDF.

The **ICL (Gemini) variant** beats a SayCan-like baseline on long-horizon multi-step tasks — the more interesting result, because it's *zero fine-tune on the high level*. This implies the steering interface is rich enough that a frozen, general-purpose VLM can drive it without retraining.

Open question the paper does not directly answer: **how much of the gain is from steering richness vs. better reasoning training data?** A clean ablation would be Steerable Policy + ECoT-style reasoner (same data, same recipe, only the interface differs).

---

## 9. Comparison table — Steerable Policies vs. peers

| Axis | Steerable Policies | π0.7 | GR00T N1.7 | ECoT | RT-H | MolmoAct |
|---|---|---|---|---|---|---|
| New architecture? | ✗ (backbone-agnostic) | ✗ (same as π0.6) | ✓ (vl_self_attention) | ✗ | ✗ | ✓ (Molmo + pointing) |
| Hierarchy | Explicit S2/S1 | Explicit S2/S1 | Explicit S2/S1 | Implicit (single model) | Implicit | Implicit |
| Steering interface | **5-level multi-modal commands** | task + subtask + subgoal img + metadata + ctrl | NL subtask + image | NL CoT trace | NL motion vocabulary | Pointing as action |
| Reasoning style | CoT + grounded primitives | metadata-conditioned | Cosmos-Reason CoT | Pure text CoT | Motion vocab | Reasoning in 3D |
| Backbone | OpenVLA / π0.5 | Gemma3-4B + 860M expert | Qwen3-VL-2B + DiT | OpenVLA | RT-2 family | Molmo |
| Data | Bridge V2 + Gemini auto-labels | π0.5/0.6 mix + autonomous + RL | thousand-h teleop + EgoScale 20kh | Bridge | Multi-task | Molmo training |
| Headline OOD claim | beats ECoT/ECoT-Lite/π0.5/OpenVLA | air fryer / RL specialist parity | language-following improvement | strong on Bridge | mid-level abstraction wins | pointing as primitive |

The interesting positioning vs. **π0.7**: both papers use the word "steerable," but they mean different things. π0.7's steerability = multi-modal prompt with independent dropout + CFG → one foundation model that can be coaxed to different modes via prompt. This paper's steerability = explicit S2/S1 split where the S1 policy accepts a richer command vocabulary than NL alone. Orthogonal axes — could in principle stack.

---

## 10. Limitations

### Authors' (per Sec. 1 + Appendix E.D)
1. **Multi-level annotation depends on Gemini quality** — the labeler ceiling is the policy ceiling.
2. **NL subtasks remain too vague** for the full range of physical skills — motivates the work but flags that NL alone isn't fixed.
3. **Single embodiment** — Bridge WidowX, tabletop only.
4. **Closed API dependency** — both annotation and one of two inference modes use a closed Gemini API.

### Reviewer's concerns
1. **No comparison to π0.7 or GR00T N1.7** in the headline tables — both are concurrent (Apr 2026) so this is understandable, but the positioning vs. them is left to the reader.
2. **No ablation isolating "interface richness" from "reasoning quality"** — Steerable + non-reasoning, or non-Steerable + Gemini ICL would help disentangle.
3. **Bridge V2 evaluation is the standard but limited** — generalizing to mobile, bimanual, or long-horizon home tasks (where π0.5/0.7 operate) is the natural next test.
4. **The 5-level vocabulary is hand-designed.** Would the recipe scale to 10 or 20 levels? Or would diminishing returns kick in?
5. **No reported latency** — adding multi-level steering to OpenVLA's AR stream presumably increases sequence length; impact on inference time is unreported.

---

## 11. Takeaways — what this paper changes

1. **NL is a leaky S2/S1 interface.** This is the strongest empirical statement to date that natural language alone is insufficient for hierarchical steering — multi-level commands measurably help.
2. **Backbone-agnostic interface.** The same recipe works on AR-token (OpenVLA) and flow-matching (π0.5) backbones — the contribution is the conditioning layer, not architecture.
3. **Off-the-shelf VLM ICL can drive a robot policy.** The Gemini-ICL variant beating SayCan on long-horizon is striking — implies frozen general VLMs can steer custom-trained low-level policies if the interface is right.
4. **Foundation-model auto-labeling as data infrastructure.** Like π0.7's metadata-via-annotation and GR00T N1.7's EgoScale, this paper assumes that a strong VLM labeler is an infrastructure-level resource. The trend is now clear: **2026 VLA training is partly a labeling-pipeline-engineering problem**.

---

## 12. Open questions

1. Does the multi-level vocabulary scale to dexterous hands or whole-body humanoid control where atomic motions are higher-dimensional?
2. Could the steering vocabulary be **learned** instead of hand-designed (e.g., autoencoder-discovered command primitives)?
3. How does Steerable + π0.7's metadata + CFG compose? They're orthogonal axes — both "steerable" by different mechanisms.
4. The pointing/trace primitives overlap with [[MolmoAct|ICLR-2026-X-VLA]]'s and [[Embodied-R1|ICLR-2026-Embodied-R1]]'s pointing-as-output. Where's the dividing line between "pointing as action" and "pointing as steering command"?
5. Can the **reasoner be self-trained** by distilling Gemini's ICL outputs back into the fine-tuned reasoner — closing the loop without staying API-dependent?

---

## 13. Sources

- **arXiv abstract:** https://arxiv.org/abs/2602.13193
- **arXiv HTML:** https://arxiv.org/html/2602.13193
- **arXiv PDF:** https://arxiv.org/pdf/2602.13193
- **Project page:** https://steerable-policies.github.io/

### Related wiki pages
- [[Review-VLA-Architecture]] — §5.F (hierarchical) + §5.G (reasoning-augmented) place this paper
- [[Review-System-0-1-2]] — System 2 / System 1 framing this paper instantiates concretely
- [[Review-pi07]] — the contemporary "steerable" paper from PI; orthogonal mechanism (multi-modal prompt vs. multi-level command)
- [[Review-VLM-Action-Connection]] — interface taxonomy; Steerable Policies fit "command-stream conditioning" between KV-share and unified-stream
- [[ICLR-2026-Embodied-R1]] · [[CVPR-2025-VLA-Manipulation-Survey]] — pointing/trace primitive lineage (ECoT → MolmoAct → Embodied-R1 → Steerable)

← Back to [[Home]]
