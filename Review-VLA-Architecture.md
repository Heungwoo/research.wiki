# In-Depth Review — VLA Architectures

> Compiled April 2026 · **updated June 2026 (ICML 2026; diagrams converted to tables for reliable rendering)** · Focus: how VLA policies are *structurally* organized — how the VLM connects to the action generator, what objective trains actions, and where novel research directions sit.

This is the canonical "which architecture should I pick?" cross-paper review. Companion reviews: [[RL for VLA|RL]] · [[VLA Memory|Review-VLA-Memory]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · per-paper: [[Review-pi07]] · [[Review-VLM4VLA]].

---

## 1. Why architecture matters

Two VLAs with the same data and the same VLM backbone can have wildly different capabilities depending on **how the action head is wired in**. The CoRL 2025 → ICLR 2026 → CVPR 2026 → **ICML 2026** landscape now has ten+ distinct architectural directions — some orthogonal, some competing. Picking the wrong one costs you:

- **Inference latency** (AR token-by-token decoding vs. parallel diffusion refinement)
- **Training stability** (action-head gradients corrupting a VLM is a real failure mode — why Knowledge Insulation exists)
- **Sample efficiency** (hierarchical / reasoning-augmented architectures can halve data needs)
- **Cross-embodiment transfer** (tokenizer-centric designs couple tightly to one action space)
- **Deployment cost** (billion-scale video backbones make desktop inference a no-go)

The 2026 question isn't "what's the best VLA?" but **"which architectural family matches my constraints?"** — this page lays out the families.

---

## 2. The 13 categories at a glance

**Pick a family by what matters most:**

| If what matters most is… | → Category |
|---|---|
| Simplest LLM-style recipe | **A. Autoregressive action tokens** |
| Smooth continuous control | **B. Flow-matching action expert** |
| Multimodal action distribution | **C. Continuous diffusion head** |
| One unified transformer | **D. Discrete diffusion in the VLM** |
| Video-pretrain wins / world simulator | **E. World-model / video-action / VAM** |
| Decouple reasoning from servo | **F. Hierarchical / dual-system / MoE** |
| Interpretable / few-shot | **G. Reasoning-augmented CoT** |
| Latency / training cost | **H. Tokenizer-centric efficiency** |
| Edge deployment | **I. Small / efficient** |
| Contact-rich / native 3D sensor | **J. Sensory-augmented (3D-input / tactile / event)** |
| Can't choose between AR and diffusion | **K. Hybrid AR + diffusion** |
| 3D-aware from RGB via foundation models | **L. 3D-foundation-aligned VLA** |
| Unlabeled-video pretraining | **M. Latent-action / video-pretrained** |

§5 details each category with exemplars, pros, cons, when to pick. **Categories E, L, M are new or expanded in this rebuild** — E now distinguishes five world-model sub-patterns, while L (3D-foundation-aligned) and M (latent-action / video-pretrained) are promoted to full categories given ICLR 2026's volume of papers in each.

---

## 2.5 What's new — ICML 2026 (Jul 2026)

The [[ICML 2026 index|ICML-2026]] (99 manipulation papers, each with an in-depth page) confirms and sharpens the picture above. Architecture-relevant takeaways:

- **The action-representation question got a definitive answer.** [[Demystifying Action Space|ICML-2026-Demystifying-Action-Space]] (13k+ real rollouts) shows **delta > absolute** (only if *chunk-wise* — step-wise integration amplifies prediction noise O(k) vs O(1)), and that **joint-space vs end-effector/SE(3) is complementary**: joint space wins for control stability on a single platform and *improves with scale*, while **EEF wins for cross-embodiment / transfer**. This is the cross-cutting axis under every category here.
- **Category D (discrete diffusion in the VLM) matured into a real contender.** [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]] reaches 96.5% LIBERO with adaptive decode-order + re-masking — discrete diffusion is now a credible structural alternative to the flow-matching action expert (B).
- **Category E (world-model-augmented VLA) is now a mature cluster, not a frontier.** [[DUST|ICML-2026-DUST]] (dual-stream diffusion), [[VLAW|ICML-2026-VLAW]] (policy↔world-model co-improvement), [[DreamDojo|ICML-2026-DreamDojo]] (real-time human-video world model) instantiate the E1–E5 sub-patterns at scale.
- **Category G/M (reasoning + latent action) is going *latent and test-time*.** [[Latent Reasoning VLA|ICML-2026-Latent-Reasoning-VLA]] (−90% latency vs explicit CoT) and [[XR-1|ICLR-2026-XR-1]] (unified vision-motion codes) move CoT out of token space; [[BehaviorVLA|ICML-2026-BehaviorVLA]] adds a causal-Mamba behavior representation.
- **Category H (efficiency) is the single largest ICML cluster.** [[SpecPrune-VLA|ICML-2026-SpecPrune-VLA]], [[EcoVLA|ICML-2026-EcoVLA]], [[See What Matters|ICML-2026-See-What-Matters]] (−76% FLOPs), and streaming/real-time inference — on-robot deployment is now a first-class architectural concern.
- **π0 / π0.5 is the universal baseline** every new architecture reports against (the role OpenVLA played in 2024).

> Net: no category was overturned — but **action-representation choice (delta + joint-vs-EEF)** is now established as orthogonal to the head family, **discrete diffusion (D)** earned its seat next to flow-matching (B), and **efficiency (H)** moved from optional to mandatory.

---

## 3. The papers in this review

*Per-family paper list moved to a companion page for faster rendering →* **[[VLA Architectures — The Papers|Review-VLA-Architecture-Papers]]** (the 100+ papers in this review, grouped by architectural family).

## 4. Representative architectural diagrams

### 4.1 The three dominant action-head patterns

| Pattern | Where actions are generated | Training objective | Inference |
|---|---|---|---|
| **A. Autoregressive** | the **same** transformer as the VLM | cross-entropy over action tokens | sequential, token-by-token → action chunk |
| **B. Flow-matching expert** | a **separate** action expert reading VLM features | flow-matching from noise | ~5 Euler steps → continuous chunk |
| **D. Discrete diffusion** | the **same** transformer (masked action tokens) | masked cross-entropy | parallel unmask → action chunk |

The VLM backbone is shared across all three; what differs is **where actions are generated** (same transformer vs. separate expert) and **by what objective** (cross-entropy vs. flow-matching vs. masked CE).

### 4.2 World-model / video-based action — five sub-patterns

The "world model in a VLA" thread is large enough that the five sub-patterns deserve to be named explicitly. Each sub-pattern uses the world / video model at a different point in the policy lifecycle — summarized in the table below (each row is a one-line pipeline: **input → where the world model sits → action**):

| Sub-pattern | Pipeline (input → WM role → action) | Where the world model lives | Exemplars |
|---|---|---|---|
| **E1** auxiliary loss | obs → VLM (+ future-frame loss branch) → action head | Parallel head on top of VLM features; supervises representation | [[Cosmos Policy\|ICLR-2026-Cosmos-Policy]], [[Vid2World\|ICLR-2026-Vid2World]], [[Genie Envisioner\|ICLR-2026-Genie-Envisioner]] (GE-Base), WorldVLA, DreamVLA, [[VideoVLA\|NeurIPS-2025-VideoVLA]] |
| **E2** data factory | prompt → video generator → IDM/re-caption → synthetic data → policy SFT | Generates trajectories; policy never queries WM at inference | [[DreamGen\|CoRL-2025-DreamGen]], [[ViPRA\|ICLR-2026-ViPRA]] (NSVQ + DINOv2 video pretrain), GR00T-Dreams blueprint, "Robotic Manipulation by Imitating Generated Videos" |
| **E3** environment for RL/MPC | policy → action → learned WM → next state + reward → policy | World model serves as simulator; policy is optimized against it | [[Ctrl-World\|ICLR-2026-Ctrl-World]], [[WMPO\|ICLR-2026-WMPO]] (OpenSora + VideoMAE reward → GRPO), RLVR-World |
| **E4** VAM — video-gen as backbone | obs + language → video-gen backbone → small action decoder → action | The "VLM" *is* a video-generation model; small action decoder rides on top | mimic-video, DiT4DiT, S-VAM, [[Genie Envisioner\|ICLR-2026-Genie-Envisioner]] (GE-Act on LTX-Video features) |
| **E5** geometry-first | obs + language → predict 4D / point cloud → IK / contact search → action | Predict 4D geometry / point cloud / Gaussians and solve for action | Avi (point cloud → IK), [[Geometry-aware 4D Video\|ICLR-2026-Geometry-4D-Video]] (Stanford + MIT + TRI), 4DPiVAE |

The five sub-patterns reflect progressively more aggressive claims about how much of the policy should be ceded to the world model: from "regularize features" (E1) → "generate data" (E2) → "replace the simulator" (E3) → "replace the backbone" (E4) → "skip action generation" (E5).

§5 Category E expands each sub-pattern with pros/cons and when to pick.

### 4.2b World-model × VLA hybrids — the 2026 frontier

E1–E5 each place a *single* world model at one point in the lifecycle. The frontier NVIDIA's WAM blog names (see [[NVIDIA WAM thesis|Review-NVIDIA-WAM-Cosmos3]] §2.6) is the **WAM+VLA hybrid**: fuse a world model and a VLA in *one* model because neither pure form closes the language→action grounding gap alone. Its canonical shape is a **three-tower Mixture-of-Transformers** — an understanding/VLM tower, a video-generation tower, and an action-expert tower, each with specialized weights, exchanging through **shared self-attention**. Two *orthogonal* axes organize the space:

**Axis 1 — fusion style (how tightly the WM and VLA are joined).**

| Style | How the WM fuses with the VLA | Detailed examples |
|---|---|---|
| **Modular / bolted-on** | a separate WM conditions a distinct action expert at test time | **[[π0.7\|PI-pi07]]** — BAGEL turns subtask text into subgoal *images*; the action expert executes on `obs + subgoal`. **[[Cortex 2.0\|Review-Cortex2]]** (Sereact) — WM generates candidate future trajectories in visual latent space, **scores them for progress / risk / efficiency**, then conditions execution (foresight planning). |
| **Unified / single model** | one pretraining, per-modality towers fused from inception | **[[MOTUS\|Review-MOTUS]]** (unified latent-action WAM, scheduled MoT, 8B); **[[BagelVLA\|RSS-2026-BagelVLA]]** (interleaved vision-language-action generation); **[[Being-H0.7\|Review-Being-H07]]** (latent-query posterior/prior; InternVL3.5 + Qwen3 + V-JEPA 2.1 on Being-H0.5; *reactive*); **[[Cosmos 3\|Review-NVIDIA-WAM-Cosmos3]]** (reasoning-tower + generation-tower MoT, native joint-angle/gripper action output). |

**Axis 2 — where the WM sits at inference (in-path vs co-training).** Orthogonal to fusion style is *whether the video model actually runs at action time*:
- **In the action path** (= E4): the model generates/consumes future frames to act — strongest prior, but **3–4× latency** ([[DreamZero\|Review-DreamZero]], [[Cosmos Policy\|ICLR-2026-Cosmos-Policy]]).
- **Co-training, dropped at inference → reactive** (the *lean* hybrid): a full video-generation stream is trained jointly but **not run at inference**, so the policy stays real-time. **[[DYNA-2\|Review-Dyna2]]** is a two-tower MoT (video + action) whose action head **never sees the video latent** and drops the video tower at inference — NVIDIA's three-tower hybrid *minus the VLM tower*. **[[ω-0\|Review-Omega0]]** does the same with *latent* (reconstruction-free) futures instead of pixels.

```mermaid
flowchart LR
  IN[obs · language] --> U[Understanding / VLM tower<br/>grounding, reasoning]
  IN --> V[Video-generation tower<br/>imagine future frames/latents]
  U -. shared self-attention .- V
  U --> A[Action-expert tower]
  V -. shared self-attention .- A
  A ==> OUT[action]
  V -. kept in-path E4 — or dropped reactive .-> A
  classDef opt fill:#eef,stroke:#88a;
  class V opt
```

**Synthesis.** DYNA-2, Cosmos 3, and Being-H0.7 all converge on a **Mixture-of-Transformers**; the live design choices are now (i) *how many towers* (VLM? video? action?) and (ii) *which towers run at inference*. NVIDIA frames the endpoint two ways — **bolted-on** (π0.7, Cortex 2.0) vs **unified** (Cosmos 3, Being-H0.7) — while the reactive corner (DYNA-2, ω-0) shows a WM tower can be *training-only*, buying the world prior without E4's latency. **Deep-dive with a three-expert (vision-as-separate-tower) comparison + a design guide: [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]].** Full model-side treatment: [[Review-World-Models]]; NVIDIA's thesis + Cosmos 3: [[Review-NVIDIA-WAM-Cosmos3]].

### 4.3 Hierarchical / dual-system pattern

**Dual-system flow:** the observation feeds both a slow **System 2** (VLM, reasoning) and a fast **System 1** (small continuous action expert, ~50 Hz). System 2 passes a *subtask text / latent* down to System 1, which also reads the raw observation and emits actions at ~50 Hz. *π0.7 / GR00T N1 / HiMoE-VLA all instantiate this.*

---

## 5. Categories compared — pros, cons, when to pick

*The full per-category deep-dive (Categories A–M — pros, cons, exemplars, when to pick) moved to a companion page for faster rendering →* **[[VLA Architectures — Categories A–M|Review-VLA-Architecture-Categories]]**.

## 6. Cross-axis comparison

| Axis | Best in class |
|---|---|
| Simplest recipe | **VLA-0** (A) — actions as text; **SmolVLA** (I) |
| Lowest inference latency | **π0.6 / π0.7** (B) — 63 ms on H100; **Fast-dVLA** (D+H) — catching up |
| Most accurate on LIBERO | **Discrete Diffusion VLA** (D) — 96.3%; **VLA-0** (A) — competitive |
| Strongest zero-shot cross-embodiment | **π0.7** (B+F+G) — UR5e laundry ≈ expert teleop |
| Best long-horizon | **[[π0.7\|PI-pi07]]** / **GR00T N1.6** (F+G) · air-fryer compositional generalization |
| Best interpretability | **dVLA** (D+G) — text CoT + future frames + action in one pass |
| Best contact-rich | **Tactile-VLA** / **TaF-VLA** (J) · **[[RFS\|ICLR-2026-RFS]]** (B residual) |
| Lowest training cost | **FLOWER** (B+I) — 200 H100-hr pretrain |
| Edge deployment | **RoboMamba** (I) · **Lite VLA** (I) · **SmolVLA** (I) |
| Most data-efficient | **UniVLA** latent (bonus) — 1/20 compute vs OpenVLA |
| Counter-argument to everything | **VLA-0** (A) — "zero modification beats heavy custom heads" |

---

## 7. Research trends (2023 → 2026)

1. **AR → flow matching → back to discrete (diffusion) → counter-swing to AR.** 2023–early 2024 was OpenVLA-style AR tokens; mid 2024–2025 the π-series made flow matching dominant; ICLR 2026 brought discrete diffusion (DDVLA, UDVLA, dVLA, DIVA); and **VLA-0** (2510.13054, NVIDIA 2025) is the counter-swing arguing the simplest AR-over-text recipe already wins.

2. **Decoupling reasoning from control — dual-system and MoE ascendant.** GR00T N1's System-2/System-1 split (Mar 2025) has become reference architecture. **NeurIPS 2025 cemented this**: [[ChatVLA-2|NeurIPS-2025-ChatVLA-2]] (Dynamic MoE), [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] (embedded S1-in-S2), [[ThinkAct|NeurIPS-2025-ThinkAct]] (RL visual plans) all appeared in the same conference — and [[VLA-OS|NeurIPS-2025-VLA-OS]]'s controlled study empirically validated Hierarchical > Integrated > Action-Only. Extensions into ICLR 2026: RoboDual, OpenHelix, [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]], [[WholeBodyVLA|ICLR-2026-WholeBodyVLA]], AdaMoE. Open question: where the inter-tier interface lives (token stream vs. latent vs. action chunk).

3. **World models eat VLAs — and the category forks into five sub-patterns.** §5 Category E now distinguishes **E1 auxiliary loss** ([[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[Vid2World|ICLR-2026-Vid2World]], [[Geometry-aware 4D|ICLR-2026-Geometry-4D-Video]], [[DreamVLA|NeurIPS-2025-DreamVLA]], [[VideoVLA|NeurIPS-2025-VideoVLA]]), **E2 data factory** ([[DreamGen|CoRL-2025-DreamGen]], [[ViPRA|ICLR-2026-ViPRA]], "Imitating Generated Videos"), **E3 environment for RL/MPC** ([[Ctrl-World|ICLR-2026-Ctrl-World]], [[WMPO|ICLR-2026-WMPO]], [[WorldGym|ICLR-2026-WorldGym]], RLVR-World), **E4 VAM-as-backbone** (mimic-video, [[Genie Envisioner|ICLR-2026-Genie-Envisioner]], DiT4DiT, S-VAM) and **E5 geometry-first** (Avi, [[Geometry-aware 4D|ICLR-2026-Geometry-4D-Video]]). ICLR 2026 confirmed the empirical wins: WMPO **53→70% real**, Genie-Envisioner 1M-episode scale, ViPRA +16% SIMPLER. **This is now the largest growth area in the ICLR 2026 VLA cohort by paper count.**

4. **3D-foundation-aligned VLAs emerge as a distinct family (new Category L).** ICLR 2026 introduced **at least 5 papers** that train RGB VLAs to align with frozen 3D foundation models — [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] (VGGT alignment, 5.9× data efficiency, LIBERO 98.5%), [[Spatially Guided / ST4VLA|ICLR-2026-Spatially-Guided]] (66→84% SimplerEnv VA), [[FALCON|ICLR-2026-Spatial-to-Actions]] (Kosmos-2 + 1B ESM), [[EquAct|ICLR-2026-EquAct]] (SE(3)-equivariant), [[PA3FF|ICLR-2026-PA3FF]] (part-aware 3D feature field). The pattern bypasses depth-sensor deployment cost while keeping geometric grounding. **[[Seeing Across Views|ICLR-2026-Seeing-Across-Views]]** evaluation companion shows the gap is real — GPT-5 only **56.4%** vs human **91.0%** on multi-view spatial reasoning.

5. **Tokenizer arms race.** FAST → [[FASTER|ICLR-2026-FASTER]] → [[OmniSAT|ICLR-2026-OmniSAT]] → [[HyperVLA|ICLR-2026-HyperVLA]] → [[AutoQVLA|ICLR-2026-AutoQVLA]] → RVQ + DCT variants. Compute/latency wins increasingly come from action-encoding, not generation.

6. **Modality expansion: 3D / tactile / event / depth.** 2025 saw the first wave of native-3D VLAs (**PointVLA**, **Avi**, **DexMove** at ICLR 2026) and native-tactile VLAs (**Tactile-VLA**, **VLA-Touch**, **TaF-VLA**, **OmniVTLA**). **E-VLA** (2026) is the first event-camera VLA. With Category L now separating *foundation-prior-aligned* from *native-sensor* approaches, the two threads can co-exist (use both for contact-rich tasks).

7. **Latent-action / video-pretraining matures into Category M.** LAPA (ICLR 2025) → UniVLA → [[villa-X|ICLR-2026-villa-X]] (PaliGemma 3B + 18-layer ACT-latent + ACT-robot, SIMPLER Google 77.7%, transfers to XHand 12-DoF dexterous w/o dexterous pretrain) → BayesianVLA. **Caveat from [[LBM Co-training|ICLR-2026-LBM-Cotraining]]:** at LBM scale, latent-action variants of human-video co-training do *not* help — the gain comes from text captions, not the latent codebook.

8. **"Zero modification" and efficiency backlash.** **VLA-0**, **SmolVLA**, **RoboMamba**, **FLOWER**, **NORA**, **Lite VLA** argue the field has overbuilt. Expect a 2026 shakeout where simple strong baselines displace many custom-head recipes.

9. **Hybrid AR + diffusion emerges.** **[[HybridVLA|ICLR-2026-HybridVLA]]** (+14–19% over SOTA — confirmed at ICLR 2026), **AR-VLA**, **MMaDA-VLA**, **[[OneTwoVLA|ICLR-2026-OneTwoVLA]]** (adaptive AR-vs-reasoning switching) suggest the pure "AR vs diffusion" framing is ending — the winning recipe may combine both.
10. **WAM+VLA hybrids converge on Mixture-of-Transformers (§4.2b).** NVIDIA's WAM blog predicts the next generation is **WAM+VLA hybrids** — a three-tower MoT (VLM + video-gen + action expert, shared self-attention) — as **bolted-on** ([[π0.7|PI-pi07]] BAGEL subgoal images, [[Cortex 2.0|Review-Cortex2]] foresight scoring) or **unified** ([[Cosmos 3|Review-NVIDIA-WAM-Cosmos3]], [[Being-H0.7|Review-Being-H07]], [[BagelVLA|RSS-2026-BagelVLA]], [[MOTUS|Review-MOTUS]]). Meanwhile the **reactive** corner ([[DYNA-2|Review-Dyna2]], [[ω-0|Review-Omega0]]) keeps a video tower training-only and drops it at inference — the world prior without E4's 3–4× latency.

### ICRA 2026 developments

ICRA 2026 ([[VLA topic|ICRA-2026-Topic-VLA]], 45 VLA papers; [[Diffusion/Flow topic|ICRA-2026-Topic-Diffusion-Policy]], 46 generative-policy papers) does not add new *architectural families* so much as it shifts the center of gravity along axes the ML venues underweight: **deployment, sensors, and reward**. Three observations matter for the taxonomy above.

First, the conference **ratifies the existing categories rather than redrawing them**. Flow matching (Cat B) is treated as the settled default action head, and the open work is now about *fixing* it — [[FPO|ICRA-2026-RFT-Flow]] makes it RL-improvable from sparse reward (likelihood-free, no sampler change), ACG damps its jitter — rather than proposing alternatives. The dual-system split (Cat F) likewise appears as infrastructure, not novelty, in [[Galaxea + G0|ICRA-2026-Galaxea-G0]], whose real contribution is a *single-embodiment* 500 h dataset that beats cross-embodiment scale in the few-shot regime — a data-side counterpoint to the scaling debate (§8 Q4).

Second, ICRA strongly favors **cheap upgrades to frozen pretrained VLAs over new training recipes**: [[VLA-Reasoner|ICRA-2026-VLA-Reasoner]] adds test-time MCTS lookahead through a world model (Cat G, 22%→41% real OpenVLA); [[LightVLA|ICRA-2026-Token-Pruning]] adds differentiable token pruning that cuts FLOPs *and* raises success (Cat H+I); [[Goal-VLA|ICRA-2026-Goal-VLA]] reaches strong zero-shot via a generated-goal-image interface with no learned action head at all (Cat E/F boundary). This "wrap, don't retrain" posture is the venue's signature.

Third, **sensor grounding is ICRA's single largest cluster**, and its dominant trick is to deliver a non-RGB modality *without requiring the sensor at deployment* — [[FD-VLA|ICRA-2026-FD-VLA]] distills force into a token (Cat J) so an F/T sensor is training-only, the same privileged-distillation move that keeps Category L's 3D grounding RGB-only at inference. The net effect on the architecture picture: the frontier question is migrating from "which action head?" toward "which signals, at what deployment cost, with how little retraining?" — exactly the practitioner framing of §9.

---

## 8. Open architectural questions

1. **Is discrete diffusion strictly better than AR for action decoding, or does the win come from the chunk structure?** [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]], [[DIVA|ICLR-2026-DIVA-Fast-dVLA]], [[dVLA|ICLR-2026-dVLA]] all beat AR baselines, but none has cleanly ablated "discrete diffusion" vs. "parallel chunk prediction at all." VLA-0's strong AR numbers reopen this.

2. **Where should the VLM ↔ action-head interface live?** Options span token stream (VLA-0), cross-attention conditioning (π0), distilled action expert (VITA-VLA), System-2 latent (GR00T), masked-in-sequence (DDVLA). No consensus on which best preserves VLM knowledge while enabling continuous control — Knowledge Insulation (π0.5-KI) suggests this is a first-order design decision.

3. **Can video-generation backbones fully replace VLMs, or is language grounding structurally necessary?** VAM / mimic-video claim yes; every Category G paper implicitly says no. Open benchmark: can a VAM do zero-shot instruction-following on truly novel verbs?

4. **What is the right action representation for cross-embodiment?** AR tokens assume a shared DoF vocabulary (doesn't scale); continuous flow heads need per-embodiment projection; Avi's "predict geometry, solve IK" sidesteps the question. No winner yet — see [[Review-Cross-Embodiment]].

5. **Does reasoning CoT generalize, or does it just memorize traces?** ECoT, MolmoAct, VLA-R1, ACoT-VLA, Vlaser all report gains, but evaluations are on similar train/test distributions. Whether reasoning traces deliver real OOD generalization vs. just chain-lengthening is unresolved.

6. **Is the 13-category taxonomy stable, or will VAMs + hybrid AR+diffusion collapse several categories into one?** If mimic-video / Genie-Envisioner's thesis holds (video backbones replace VLMs — E4) and HybridVLA's thesis holds (AR + diffusion unify — K), 2027 might reduce to 6–7 architectural families, not 13. A third pressure: **WAM+VLA hybrids (§4.2b)** may fold E entirely into F (dual-system) — a three-tower MoT is a dual-system stack with a video tower added.

6b. **In a WAM+VLA hybrid, must the video tower run at inference?** DreamZero/Cosmos-Policy keep it in the action path (E4, 3–4× latency); [[DYNA-2|Review-Dyna2]] and [[ω-0|Review-Omega0]] drop it (co-training only → reactive) and still claim the world-prior benefit. Whether a training-only WM tower matches an in-path one at equal data is unablated — the central open question for the lean-hybrid bet.

7. **Does E1 (auxiliary world-model loss) actually improve the action head, or only the representation?** Cosmos Policy, Vid2World, and Geometry-aware 4D Video all show better video-generation metrics but the *direct* benefit to action prediction (vs. extra regularization on shared features) hasn't been cleanly ablated. Without that ablation, E1 is empirically beneficial but theoretically unclear.

8. **E3 (world model as environment) vs. real-robot RL — when does the WM-to-reality gap kill the win?** WMPO reports **53→70%** on real Franka, but no paper has shown a regime where real-robot RL is impossible and E3 still wins by a clear margin. The empirical line where E3 dominates is unknown.

9. **L (3D-foundation-aligned) vs. J (native 3D sensor) — when each wins.** Spatial Forcing reports 5.9× data efficiency by aligning to VGGT; native-3D Avi reports cross-embodiment wins. No head-to-head at matched data and matched task suite. Practitioners should default to L (cheaper deployment), but the comparison is open.

10. **Does Category M (latent-action) survive the [[LBM Co-training|ICLR-2026-LBM-Cotraining]] verdict?** TRI's controlled study (Feb 2026) found latent-action variants of human-video co-training "do not help at LBM scale." villa-X's strong 2026 results contradict this. The reconciliation — whether it's data scale, latent codebook design, or evaluation distribution — is the open empirical question for the category.

---

## 9. Practical decision guide

If you're shipping a VLA and wondering which family to pick:

1. **Just need a strong baseline fast?** → **VLA-0** (A) or **OpenVLA** (A). Don't overthink it.
2. **Production latency budget (<100 ms)?** → **[[π0.6|PI-pi06]] / [[π0.7|PI-pi07]]** (B) or **Fast-dVLA** (D+H).
3. **Long-horizon tasks or compositional generalization?** → **[[π0.7|PI-pi07]]** (B+F+G) or **GR00T N1.6** (F).
4. **Want interpretability + few-shot adaptation?** → **[[dVLA|ICLR-2026-dVLA]]** (D+G) — discrete diffusion + text CoT in one transformer.
5. **Edge deployment / consumer hardware?** → **SmolVLA** (I), **RoboMamba** (I), **FLOWER** (B+I).
6. **No real robot data for the target?** → **E2** ([[DreamGen|CoRL-2025-DreamGen]] / [[ViPRA|ICLR-2026-ViPRA]] / [[Genie Envisioner|ICLR-2026-Genie-Envisioner]] data factory), **E3** ([[WMPO|ICLR-2026-WMPO]] world model as RL environment), **E4** (mimic-video / VAM-as-backbone), or **E5** (Avi geometry-first).
7. **Contact-rich dex / 3D-critical tasks?** → **Tactile-VLA** / [[DexMove|ICLR-2026-DexMove]] (J), **PointVLA** (J), **[[RFS|ICLR-2026-RFS]]** (B residual). Stack with **L** if you have only RGB sensors but want geometric grounding.
8. **RGB-only deploy but want 3D awareness?** → **L** — [[Spatial Forcing|ICLR-2026-Spatial-Forcing]] (VGGT alignment), [[FALCON|ICLR-2026-Spatial-to-Actions]], [[ST4VLA|ICLR-2026-Spatially-Guided]], [[EquAct|ICLR-2026-EquAct]], [[PA3FF|ICLR-2026-PA3FF]] — 5-10× data efficiency without depth sensors.
9. **Cross-embodiment-first?** → See [[Review-Cross-Embodiment]] — different taxonomy, choose from there. Strong candidates: **M** (latent-action via UniVLA / [[villa-X|ICLR-2026-villa-X]]) or **E5** (geometry-first sidesteps the action-vocabulary problem).
10. **Abundant video data but scarce robot data?** → **M** ([[villa-X|ICLR-2026-villa-X]] latent action, LAPA, UniVLA). **Heed the [[LBM Co-training|ICLR-2026-LBM-Cotraining]] caveat:** at LBM scale, latent variants of human-video may not help — captions might be more valuable.
11. **Want to be on the 2026 research frontier?** → **Discrete diffusion** (D), **World model / VAM** (E — pick a sub-pattern E1–E5), **3D-foundation-aligned** (L), or **Latent-action** (M). All four are active with open problems.

**Don't mix categories thoughtlessly.** Some stack cleanly (A + G; B + F; D + G; H stacks with A or D; **L stacks with any action-head category B/C/D**; **E1 stacks with B/C/D as auxiliary loss**; **M stacks with B for video-pretrained flow matching à la villa-X**). Others conflict (B and D compete for the same action-head slot; **E4 VAM-as-backbone replaces** what A/B/C/D's VLM produces; **E5 geometry-first skips** action token generation entirely).

---

## 10. Sources

arXiv links are inline in §3. For the deepest per-paper treatments:
- **Per-paper reviews:** [[π0.7|Review-pi07]] · [[VLM4VLA|Review-VLM4VLA]]
- **Companion cross-paper reviews:** [[RL for VLA|RL]] · [[VLA Memory|Review-VLA-Memory]] · [[Cross-Embodiment|Review-Cross-Embodiment]]
- **π series evolution:** [[π series evolution|pi-series-evolution]]
- **Surveys:** [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]]

External references consulted:
- ICLR 2026 VLA state-of-the-field blog (Moritz Reuss): https://mbreuss.github.io/blog_post_iclr_26_vla.html
- Efficient VLA survey: https://arxiv.org/abs/2510.17111
- Pure VLA Models — Comprehensive Survey: https://arxiv.org/abs/2509.19012
- Action Tokenization Perspective survey: https://arxiv.org/abs/2507.01925
- VAM position piece (Elvis Nava, Jan 2026): https://www.elvisnava.com/posts/2026_01_06_video_backbones/
- ICRA 2026 VLA Pipelines Workshop: https://icra2026vlapipeline.github.io/

---

## 🗓 State of the Field *(updated Aug 2026)*

> **Verdict:** flow-matching experts are the production default; ordered tokenization (OAT) made AR competitive again; the family choice still rests on lab lineage, not controlled evidence.

### 📈 Trend

| Era | Dominant recipe | Driver |
|---|---|---|
| 2023–24 | Autoregressive discrete tokens (RT-2, OpenVLA: FAST/bin vocabularies) | Reuse LLM machinery wholesale |
| 2025 | **Flow-matching continuous experts** become the standard (π0.5/π0.6, GR00T N1.x, TRI LBM) | Continuous precision, multimodal actions, few-step inference |
| H1 2026 | Flow universal in flagships (Qwen suite, Ψ₀'s MM-DiT); RL blocker solved 3 ways; **AR revived** by [[OAT\|RSS-2026-OAT]] | RL-from-experience and anytime inference became requirements |
| ICML 2026 | **Recipe & latent-action era**: [[VLANeXt\|ICML-2026-VLANeXt]] distills 12 controlled findings into a recipe; [[From Pixels to Tokens\|ICML-2026-From-Pixels-to-Tokens]] (Oral) finds **discrete *latent*-action tokens are the best VLM supervision**; [[XR-1\|ICLR-2026-XR-1]] (Oral) unifies vision-motion codes (12k+ real rollouts, 6 embodiments); [[Neural Implicit Action Fields\|ICML-2026-Neural-Implicit-Action-Fields]] moves from waypoints to continuous-time action functions | ICML's signature: controlled studies over systems |

### ⚖️ Approaches & trade-offs

| Family | Pros | Cons | 2026 status |
|---|---|---|---|
| AR discrete tokens | LLM-native, KV reuse, token-level reasoning | Lossy discretization, sequential decode | OAT restores competitiveness (52.3% vs DP 41.0% over 20+ tasks; anytime prefix decoding) — single-paper evidence |
| Flow-matching expert | Continuous precision, multimodal, 4–10 steps | No native log-probs; chunk-boundary breaks | Default everywhere; log-probs via [[RECAP\|PI-RECAP]] / [[ReinFlow\|NeurIPS-2025-ReinFlow]] / ODE→SDE; boundaries fixed by [[Legato\|RSS-2026-Legato]] |
| Discrete diffusion in-VLM | Parallel decode, native log-probs | Little production traction | Dormant in 2026 flagships |
| Video/dynamics backbone (VAM/UWM) | Physics priors, sample efficiency | Abandons VLM instruction depth | Challenger: [[mimic-video\|RSS-2026-mimic-video]] 10×, [[LDA-1B\|RSS-2026-LDA-1B]] +48% dexterous — see [[Review-World-Models]] |

### ✅ Established findings

1. **Discrete *robot*-action tokens as auxiliary co-training signal don't help** — 3× replicated. Scope matters: ICML 2026's [[From Pixels to Tokens|ICML-2026-From-Pixels-to-Tokens]] (Oral) shows discrete ***latent*-action tokens as direct VLM supervision** *are* effective, and OAT wins with tokens as the *primary* representation — the negative verdict is specifically about raw-action-token auxiliaries.
2. **~4B backbone + ~0.3–1B expert** is the convergent size class (π, LBM, Qwen, Ψ₀).
3. **Action-representation alignment gates cross-embodiment scaling** — an architecture decision disguised as a data decision ([[Review-Cross-Embodiment]]).

### ⚠️ Limitations & open problems

- No matched-scale, matched-data comparison of AR vs flow vs discrete diffusion exists.
- Latency is systematically under-reported, so efficiency claims motivating family choice are unverifiable.
- In-distribution benchmarks are insensitive to this axis — architecture claims need OOD evaluation ([[Review-VLA-Evaluation]]).

← Back to [[Home]]
