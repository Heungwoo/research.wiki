# In-Depth Review — Genesis AI **GENE-26.5**

> **Vendor:** Genesis AI · **Release:** May 7, 2026 (blog) / press May 6, 2026
> **Project page / blog:** https://www.genesis.ai/blog/gene-26-5-advancing-robotic-manipulation-to-human-level
> **Press release:** https://www.prnewswire.com/news-releases/genesis-ai-unveils-gene-26-5--the-first-ai-brain-to-enable-robots-with-human-level-physical-manipulation-capabilities-302763638.html
> **Status:** Closed weights · No arXiv preprint · No academic technical report · Demo videos + qualitative blog only

This page reviews **GENE-26.5**, the first publicly-named foundation model from **Genesis AI** — the Khosla/Eclipse-backed full-stack robotics startup co-founded by **Zhou Xian** (CMU PhD, lead author of the open-source Genesis simulator) and **Théophile Gervet** (CMU PhD, ex-Mistral). Companion reviews: [[VLA Architectures|Review-VLA-Architecture]] · [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[π series evolution|pi-series-evolution]] · [[GR00T series|Review-GR00T-Series]] · [[System 0/1/2|Review-System-0-1-2]].

> ⚠️ **Disclosure caveat.** Unlike most papers reviewed in this wiki, GENE-26.5 has **no arXiv preprint, no parameter count, no named VLM backbone, no benchmark numbers, and no baseline comparisons.** The headline numbers — 200,000+ hours of training data, 3 ms end-to-end latency, 500 Hz control, <1 hour fine-tuning data, "first general-purpose bimanual Rubik's Cube" — come from the company blog and press release. We treat them as marketing-grade claims pending the promised "upcoming release" of sim-to-real correlation data. §8 is a frank evidence-gap audit.

---

## 📎 Context — what GENE-26.5 is in the 2026 VLA landscape

In May 2026, GENE-26.5 lands in a crowded field that already has **production-grade closed VLAs (π0.7)**, **commercial-grade open-weights VLAs (GR00T N1.7 Apache 2.0)**, **humanoid stacks with explicit System 0/1/2 framing (Figure Helix-02, Sharpa CraftNet)**, and **specialized data-engine plays (NVIDIA EgoScale 20kh)**. Genesis is not the architecturally-novel entrant — it's the **vertical-integration entrant**.

What's distinctive about Genesis's pitch:

1. **Full-stack** — model + glove + dexterous hand + simulator, all proprietary. The hardware is positioned as a *data-engine multiplier*, not as the product.
2. **Data-engine-centric thesis** — 200,000+ hours of mixed-source data (glove + ego video + 3rd-person video + robot teleop + internet) is the headline; the architecture is intentionally backgrounded. Mirrors NVIDIA EgoScale's **"data is the moat"** posture for GR00T N1.7, but pushed further.
3. **Genesis simulator inheritance** — the open-source [Genesis physics engine](https://github.com/Genesis-Embodied-AI/genesis-world) (Dec 2024, 43M FPS, 430,000× real-time, 10–80× faster than Isaac Gym) was Xian's academic project across 18 universities. GENE-26.5 reportedly leverages a **"Genesis World"** evolved version of that simulator, distinct from the open-source release.
4. **French + Silicon Valley** — Paris office (Théophile Gervet) + Silicon Valley HQ (Zhou Xian). Bpifrance backing makes Genesis the highest-profile EU-anchored humanoid-foundation-model bet.

Where Genesis sits architecturally is harder to pin down because the blog discloses very little. What we can infer (§3) is that GENE-26.5 is most likely a **flow-matching multimodal VLA in [Category B](Review-VLA-Architecture#category-b--flow-matching-action-expert)**, closest in spirit to π0 / π0.5 / π0.6 — but with an aggressively expanded sensor stack (proprioception + tactile + EMF-glove labels) and a unified action-space across hand/arm/wrist DoF.

---

## 1. TL;DR

- **What it is.** GENE-26.5 is a **flow-matching unified VLA** that ingests **language + vision + proprioception + tactile + action** into one model, leveraging "VLMs and World Models (action-conditioned video-generation models) as priors." First in the announced **GENE family**.
- **What's new.** Three claims worth tracking: (a) **3 ms end-to-end latency** at **500 Hz** on bimanual arms via Genesis's own real-time middleware (PREEMPT_RT + EtherCAT Y-slave + isolated cores); (b) **<1 hour of task-specific data (≈200 episodes)** to learn skills under 20 s; (c) **first general-purpose bimanual robotic system to solve a Rubik's Cube** end-to-end, plus a **4-minute, 20+ subtask cooking task** at 1× speed.
- **What's not new.** The architectural family (flow-matching VLA) is the same as π0+. The data-pyramid framing (web video → ego → teleop → robot) is the same as GR00T N1's blueprint. The "scaling-pretrain-data improves zero-shot" curve is the same as EgoScale's. **Genesis's bet is on the integration, not the architecture.**
- **What's withheld.** Backbone identity, parameter count, action-chunk length, denoising-step count, inference hardware, LIBERO/SimplerEnv numbers, head-to-head comparisons with π0.7 / GR00T N1.7 / Figure Helix-02. No arXiv. No HF model card. No Apache-2.0 weights flip à la GR00T N1.7.
- **Where it sits in our taxonomy.** [[Category B|Review-VLA-Architecture]] (flow-matching action expert) + [[Category J|Review-VLA-Architecture]] (sensory-augmented — tactile-first); orthogonal to the [[System 0/1/2|Review-System-0-1-2]] framing (Genesis hasn't taken a public position on cognitive layering). Closest peers in the wiki: [[π series|pi-series-evolution]] and **Tactile-VLA / OmniVTLA** in the [[dexterous manipulation review|Review-Dexterous-Manipulation]].
- **Plausibility.** The latency and data-efficiency claims are *engineering*-plausible (PREEMPT_RT can hit 3 ms; <1 hour fine-tune is consistent with [[π0.7|Review-pi07]]'s reports on novel UR5e tasks). The Rubik's Cube and 4-minute-cooking demos are *qualitative*-plausible because video evidence exists. The "200 ep ≈ 20 s skill" data-efficiency claim is the least cross-validated and the most architecturally consequential.

---

## 2. The company

### 2.1 Founders, funding, geography

- **Founded:** December 2024.
- **Founders:**
  - **Zhou Xian** — CMU PhD in Robotics; led the academic Genesis simulator project across 18 universities; CEO.
  - **Théophile Gervet** — CMU PhD in AI; previously research scientist at **Mistral**; co-founder & President.
- **Seed round:** **$105 M** (announced July 2025; emerged from stealth).
- **Lead investors:** **Eclipse Ventures**, **Khosla Ventures**.
- **Other investors:** **Bpifrance**, **HSG**.
- **Angels:** **Eric Schmidt**, **Xavier Niel**, **Daniela Rus** (MIT CSAIL director), **Vladlen Koltun** (Apple, ex-Intel Labs).
- **Geography:** Three offices — **California** (HQ), **Paris**, and **London** (per TechCrunch, May 2026); team split roughly 40–45% Europe / 50–55% U.S. The Paris office plus Bpifrance backing makes Genesis the most prominent **EU-anchored** humanoid-foundation-model effort to date.
- **Headcount:** 20+ researchers at the seed round (July 2025); ~60-person team by the GENE-26.5 launch (TechCrunch, May 2026).

### 2.2 The "full-stack" thesis

CEO Zhou Xian (per [TechCrunch](https://techcrunch.com/2026/05/06/khosla-backed-robotics-startup-genesis-ai-has-gone-full-stack-demo-shows/)): *"So we decided to go full stack."* Practically this means Genesis ships:

```mermaid
flowchart LR
  subgraph DATA[Data engine]
    GLV[Glove · EMF finger tracking + tactile<br/>1:1:1 glove ↔ human hand ↔ robot hand<br/>~100× cheaper, 5× more efficient than teleop]
    EGO[Egocentric video]
    THIRD[Third-person video]
    TELEOP[Robot teleoperation]
    INET[Internet language + video]
  end

  subgraph SIM[Simulator]
    GW[Genesis World<br/>evolved closed version of<br/>open-source Genesis engine<br/>43M FPS / 430,000× RT]
  end

  subgraph MODEL[Foundation model]
    GENE[GENE-26.5<br/>flow-matching unified VLA<br/>vision + lang + proprio + tactile + action<br/>VLMs &amp; world models as priors]
  end

  subgraph HW[Hardware]
    HAND[Genesis Hand 1.0<br/>20 active back-drivable DoF<br/>1:1 human size · soft palm/fingers]
    ARMS[Bimanual arm platform<br/>3rd-party arms, Genesis controller]
  end

  GLV --> GENE
  EGO --> GENE
  THIRD --> GENE
  TELEOP --> GENE
  INET --> GENE
  GW --> GENE
  GENE --> HAND
  GENE --> ARMS

  classDef d fill:#e3f2fd,stroke:#1565c0,color:#000
  classDef s fill:#fff3e0,stroke:#ef6c00,color:#000
  classDef m fill:#e8f5e9,stroke:#2e7d32,color:#000
  classDef h fill:#fce4ec,stroke:#ad1457,color:#000
  class GLV,EGO,THIRD,TELEOP,INET d
  class GW s
  class GENE m
  class HAND,ARMS h
```

**Why full-stack matters for the data-engine pitch.** A glove that humans can wear *while doing their day jobs* is only useful if (a) the glove cheaply captures contact-rich finger kinematics + tactile, (b) the robot hand has a 1:1 morphology that minimises the embodiment gap, and (c) the model architecture can ingest both glove labels and robot teleop labels in a unified action space. Each component is a hardware multiplier on data quantity — Genesis claims **~100× cheaper than typical teleop hardware** and **up to 5× greater data-collection efficiency**. The bet is that the integration of the three closes the loop.

### 2.3 Genesis simulator legacy

The **open-source Genesis** engine ([github.com/Genesis-Embodied-AI/genesis-world](https://github.com/Genesis-Embodied-AI/genesis-world), released Dec 2024) is the academic precursor — Xian's project across 18 universities. Headline numbers from that release:

- **43 M FPS** simulating a Franka-arm manipulation scene
- **430,000× real-time** speedup
- **10–80× faster than Isaac Gym / MJX** on equivalent benchmarks
- Pure Python, photorealistic rendering, generative 4D worlds
- Apache-2.0

GENE-26.5 reportedly trains and evaluates inside a **closed-source successor called "Genesis World"** — the blog mentions *"the latest version of Genesis World"* and *"the realism boundary of simulation… pushed over a year."* The relationship between the open-source Genesis engine and the closed Genesis World is the same pattern as Isaac Sim (open) / Isaac Lab (commercial NVIDIA stack) — a research kernel + commercial differentiation. Sim-to-real correlation results are *promised* in an upcoming release; not yet published.

---

## 3. Architecture (what we know, and what we don't)

### 3.1 Flow-matching unified model

The Genesis blog describes the model as:

> "...uses **flow matching** to model the joint distribution over trajectories, allowing it to capture inherently multimodal futures."

This places GENE-26.5 squarely in **[[Category B — flow-matching action expert|Review-VLA-Architecture]]** of the architecture taxonomy — the same family as **π0 → π0.5 → π0.6 → π0.7**, **FLOWER**, **RFS**. Flow-matching specifically (rather than continuous diffusion or discrete diffusion) implies:

- Continuous action chunks — chunk length unspecified
- Few Euler integration steps (~5 typical for π series)
- Smooth multimodal trajectory distributions — important for contact-rich bimanual coordination
- Natural fit for high-frequency control (the 500 Hz claim is consistent with flow-matching's low NFE)

### 3.2 The "VLM + world model as prior" framing

The blog explicitly mentions:

> "Vision-Language models (VLMs) and **World Models (action-conditioned video-generation models)** as priors."

Two architectural inferences:

1. **VLM prior** — likely a 2B–4B-class open VLM (PaliGemma, Qwen-VL, Gemma3-VL, or similar). No backbone is named, so this is speculation. The "action-conditioned video-generation" half points to a **VAM-adjacent** (Video-Action Model) component — see [[Cosmos Policy|ICLR-2026-Cosmos-Policy]], [[DreamGen|CoRL-2025-DreamGen]], [[Ctrl-World|ICLR-2026-Ctrl-World]], **mimic-video** ([2512.15692](https://arxiv.org/abs/2512.15692)) for the pattern.
2. **Unified inputs.** Vision + language + **proprioception** + **tactile** + action. The **tactile** input is significant — it's the same architectural commitment as **Tactile-VLA**, **VLA-Touch**, **TaF-VLA**, **OmniVTLA** in the [[dexterous review|Review-Dexterous-Manipulation]] §J. Genesis is differentiating itself from π / GR00T (no native tactile) by going tactile-first.

### 3.3 What's NOT disclosed (and why it matters)

| Field | Disclosed? | Why it matters |
|---|---|---|
| VLM backbone identity | **No** | Determines reasoning capability ceiling — see [[VLM4VLA\|Review-VLM4VLA]] |
| Parameter count | **No** | Determines deployment economics (Jetson? DGX Spark? cloud?) |
| Action chunk length H | **No** | Determines latency × planning-horizon trade-off |
| Denoising / Euler steps K | **No** | Determines real latency vs theoretical chunk rate |
| Cross-embodiment design | **No** | Per-embodiment heads (GR00T pattern) vs unified token vocab (RT-X / VLA-0 pattern) |
| Memory architecture | **No** | See [[Review-VLA-Memory]] — long-horizon 4-min cooking implies memory but mechanism unspecified |
| Knowledge-Insulation analogue | **No** | Whether VLM gradients are protected during action fine-tuning ([[KI\|NeurIPS-2025-Knowledge-Insulation]]) |
| Reasoning / CoT capability | **No** | No claim of chain-of-thought or hierarchical S2 planning |
| Open weights / license | **No** | Closed; pricing and access model undisclosed |

**This is a deeper disclosure gap than any other VLA in the wiki.** Even GR00T N1.5/N1.6 — which lack arXiv papers — have HF model cards with parameter counts. Even π0.6 / π0.7 — which are closed weights — have detailed model cards listing backbone, KI mechanics, attention pattern, and chunk lengths. Genesis discloses **only the inputs, the loss family, and the latency**.

---

## 4. The data engine — Genesis's actual headline

### 4.1 The 200,000+ hour mix

Per the Genesis blog:

> "200,000+ hours across modalities (glove, egocentric video, third-person video, robot data, internet language/video)."

For comparison:

| Source | Hours | What it captures |
|---|---|---|
| **Robot teleop (high-quality)** | minutes–hours per task | Action labels grounded to actuator commands; expensive |
| **Glove (Genesis innovation)** | bulk of 200kh? | EMF finger tracking + tactile; cheap, daily-job-compatible |
| **Egocentric video** | tens of thousands of hours | Hand-object interaction; needs action-label inference |
| **Third-person video** | tens of thousands of hours | Scene + manipulation context; weakest action grounding |
| **Internet language + video** | unbounded | VLM pretraining priors |

**Cross-reference to other 2025–2026 data-pyramid efforts:**

| Effort | Headline data quantity | What's the unit |
|---|---|---|
| **GR00T N1** ([2503.14734](https://arxiv.org/abs/2503.14734)) | 88 h teleop + 780k DexMimicGen sim trajectories + 7 ego datasets | Mixed |
| **GR00T N1.7 + EgoScale** ([2602.16710](https://arxiv.org/abs/2602.16710)) | **20,854 h** action-labeled ego video | Action-labeled ego video specifically |
| **AgiBot World Colosseo** | **1,000,000+** real teleop trajectories | Robot teleop trajectories |
| **GENE-26.5** | **200,000+ hours** mixed | Unspecified per-source breakdown |

If Genesis's 200kh is genuinely *action-labeled* via the EMF glove, that puts it ~10× ahead of EgoScale's 20kh action-labeled ego video — the largest published action-labeled corpus before this. **The breakdown matters enormously**, and Genesis hasn't published it. The EgoScale paper ([2602.16710](https://arxiv.org/abs/2602.16710)) at least quantified its mix; GENE-26.5's 200kh is currently a single round number.

### 4.2 The glove — the upstream lever for the data engine

Per [TechCrunch coverage](https://techcrunch.com/2026/05/06/khosla-backed-robotics-startup-genesis-ai-has-gone-full-stack-demo-shows/) and the Genesis blog:

- **EMF-based finger tracking + tactile sensing** — sensor specifics undisclosed
- **1:1:1 mapping** — glove ↔ human hand ↔ robot hand
- **~100× cheaper** than typical hardware (presumably referencing teleop rigs like AgileX / Apple Vision Pro / haptic gloves)
- **Up to 5× more efficient** at data collection than traditional teleop
- **Wearable during daily work** — pharma/lab/manufacturing use case is the obvious data-engine multiplier

This is the **same data-collection design pattern** as **DexUMI** ([[CoRL-2025-DexUMI|CoRL-2025-DexUMI]]) and **DOGlove** ([RSS 2025, ~$600 haptic glove](https://github.com/wkwan7/DOGlove-public)) but at industrial scale and integrated with the robot hand morphology. The 1:1:1 morphology constraint is what makes the labels usable directly as action targets — no retargeting optimization (vs EgoScale's CasADi+IPOPT pipeline).

### 4.3 Genesis Hand 1.0 — the receiving end

| Spec | Value |
|---|---|
| **Active DoF** | **20** |
| **Driveability** | **Back-drivable** (compliant) |
| **Size** | **1:1 with human hand** |
| **Materials** | **Soft palm + soft fingertips** |
| **Hardware partner** | Designed in partnership with **Wuji Tech** (China), per TechCrunch |
| **Status** | "Next step in hardware roadmap" — current demos use **existing third-party hardware** |

For comparison from the [[dexterous review|Review-Dexterous-Manipulation]]:

| Hand | Active DoF | Driveable | Cost |
|---|---|---|---|
| **LEAP v2** (RSS 2025, CMU) | 16 | Tendon | **~$200** |
| **RUKA** | 17 | Tendon | research only |
| **Shadow Hand** | 24 | Tendon | $100k+ |
| **Allegro** | 16 | Direct-drive | ~$15k |
| **DOGlove** (haptic glove) | n/a | n/a | ~$600 |
| **Genesis Hand 1.0** | **20** | **Back-drivable** | undisclosed |

Genesis Hand 1.0's distinctive choices: **20 active DoF** (between Shadow Hand 24 and Allegro 16) + **back-drivable** (compliance is critical for safe contact + for matching the soft glove labels) + **1:1 human size** (preserves the EMF glove labels at deployment). It's positioned more as a *data-engine endpoint* than as a research-platform-quality hand.

### 4.4 Genesis World simulator — the synthetic data multiplier

The blog mentions sim-based evaluation:

> "200 evaluation setups and over 150 hours of robot execution time per data point."

This is a heavy sim-eval pipeline — per-data-point cost on the order of **150 robot-hours** simulated per scaling-curve point. The implicit claim is that Genesis World is realistic enough for sim-eval to substitute for real-robot eval. **Sim-to-real correlation evidence is promised in an upcoming release — not yet provided.**

### 4.5 Comparison to GR00T's data pyramid and π's data strategy

```mermaid
flowchart TB
  subgraph GR[GR00T pyramid - inherited N1 -> N1.7]
    GR1["Peak: real teleop<br/>~88h GR-1 N1 → thousands of hours N1.6"]
    GR2["Middle: synthetic<br/>780k DexMimicGen + DreamGen neural traj"]
    GR3["Base: ego video<br/>7 datasets N1 → 20kh EgoScale N1.7"]
    GR1 --> GR2 --> GR3
  end
  subgraph PI[Pi-series strategy]
    PI1["Real teleop dominates<br/>OXE + UR5e + DROID + own collection"]
    PI2["Synthetic minimal<br/>BAGEL subgoals at pi0.7 only"]
    PI3["Web video as VLM pretrain<br/>not as action signal"]
  end
  subgraph GE[Genesis full-stack data engine]
    GE1["Robot teleop minimal claim<br/>part of 200kh mix"]
    GE2["Glove EMF tactile<br/>likely the big chunk"]
    GE3["Genesis World sim<br/>150h robot execution per data point"]
    GE4["Ego + 3rd-person + internet<br/>VLM/WM pretraining"]
  end
  classDef gr fill:#e3f2fd,stroke:#1565c0,color:#000
  classDef pi fill:#fff3e0,stroke:#ef6c00,color:#000
  classDef ge fill:#e8f5e9,stroke:#2e7d32,color:#000
  class GR,GR1,GR2,GR3 gr
  class PI,PI1,PI2,PI3 pi
  class GE,GE1,GE2,GE3,GE4 ge
```

Three different bets:
- **GR00T** scaled the *base* of the pyramid hardest (EgoScale 20kh ego video at N1.7)
- **π series** doubled down on *teleop quality* + simulator-light strategy
- **Genesis** bets on a *new sensor modality* (cheap wearable EMF glove) to shift the cost curve of the *peak* of the pyramid

---

## 5. The control stack — 3 ms end-to-end

The most concretely-engineered claim in the blog is the **real-time control middleware**:

| Stage | Latency | Notes |
|---|---|---|
| Default 3rd-party arm controller | **~80 ms** | Vendor stock; consumer-grade communication |
| Genesis middleware (untuned) | **~9 ms** | First Genesis intervention |
| Genesis middleware (tuned) | **~3 ms** | Production target on bimanual arms |

**Stack composition:**
- **EtherCAT Y-slave network** — deterministic industrial fieldbus
- **PREEMPT_RT Linux kernel** — real-time scheduling
- **Isolated CPU cores** — affinity pinning for the control loop
- **500 Hz** control loop on bimanual arms
- **Tracking accuracy:** on a 15 cm circle-tracking task, mean tracking error drops from **~20 mm** (stock vendor controller) to **~2 mm** (Genesis middleware) — an order-of-magnitude improvement reported alongside the latency figures

**Why this matters for the architecture.** Most VLAs report inference latency at the *chunk* level — π0.6 at 63 ms / 16-chunk, GR00T N1 at 63.9 ms / 16-chunk on L40, [[Fast-in-Slow|NeurIPS-2025-Fast-in-Slow]] at 117.7 Hz / 8-chunk on RTX 4090. **3 ms end-to-end** is at least an order of magnitude faster than any published VLA inference latency — which means **3 ms must be the actuator-write latency, not the policy-inference latency**. The 500 Hz "control" loop is presumably the underlying **PD / impedance / tracking controller** — i.e., what [[Review-System-0-1-2]] would call the **System 0 reflex tier**. The VLA inference itself runs higher in the stack, presumably in the 10–100 Hz range, with the 500 Hz S0 loop interpolating between policy chunks.

This is consistent with how Figure Helix-02 splits 200 Hz S1 (visuomotor policy) from 1 kHz S0 (whole-body neural prior). **Genesis's blog does not invoke S0/S1/S2 vocabulary**, but the stack architecture suggests they've made the same design choice operationally.

---

## 6. Demo capabilities

The demo videos linked from the blog comprise the main empirical claims. All claims are at **1× speed**, single-model, on bimanual arms with the Genesis controller.

| Task | Significance | What it tests |
|---|---|---|
| **Cooking** | "Four-minute, long-horizon task with 20+ subtasks" | Long-horizon planning, scene tracking, manipulation diversity |
| **Rubik's Cube** | Claimed "first time a general-purpose bimanual robotic system can solve" | Bimanual coordination, fine motor, perception of state |
| **Lab pipetting** | "Millimeter-level precision" | Precision contact + force control |
| **Smoothie making** | Multi-object, long-horizon | Scene composition |
| **Straw flip** | Single-object dexterity | Wrist + finger coordination |
| **Multi-object grasping** | Cluttered scene | Scene parsing + sequencing |
| **Wire harnessing** | Industrial-relevant | Deformable manipulation |
| **Piano (Ferris Wheel, Rush-E)** | RL-in-sim guided by demos | Cross-domain transfer; rhythmic motor control |

**Data-efficiency claims** repeated across the blog:

- **<1 hour of task-specific robot data** for skills under 20 s duration
- **≈200 episodes** is the operational threshold
- Tasks "excluded from pre-training" are evaluated for novel capability — but no held-out task list disclosed
- Sim eval: **200 evaluation setups + 150 hours robot execution time** per data point

**Caveats on the Rubik's Cube claim.** OpenAI's 2019 Dactyl demonstrated single-hand cube solving with extensive RL + domain randomisation. Recent dexterous works (Dex1B at RSS 2025, AnyRotate, RobustDexGrasp) have shown bimanual cube manipulation. The Genesis claim is "**general-purpose bimanual** robotic system" — i.e., not a single-task RL specialist. Whether this distinction holds depends on whether competing claims (ALOHA-class systems, π0.5 + dexterous hand integrations) have demonstrated end-to-end Rubik's Cube without per-task fine-tuning at scale. As of May 2026 (the date of this review), no public counter-claim exists in the literature reviewed in this wiki.

---

## 7. Comparison vs the field

Apples-to-apples is impossible because Genesis publishes no benchmarks. This table compares the *posture* of GENE-26.5 vs the closest competitors:

| Axis | **GENE-26.5** (Genesis) | **π0.7** (PI) | **GR00T N1.7** (NVIDIA) | **Helix-02** (Figure) | **CraftNet** (Sharpa) |
|---|---|---|---|---|---|
| **Release** | May 2026 | Apr 2026 | Apr 2026 | Jan 2026 | Jan 2026 (CES) |
| **Architecture family** | Flow-matching (Cat B) | Flow-matching (Cat B) | Cross-attn DiT (Cat C/F) | S0/S1/S2 dual-stack | S0/S1/S2 (VTLA) |
| **Backbone** | **Undisclosed** | Gemma3-4B | Cosmos-Reason2 (Qwen3-VL) | **Undisclosed** | **Undisclosed** |
| **Param count** | **Undisclosed** | ~4B | ~3B | S2 + 80M S1 + 10M S0 | Undisclosed |
| **Tactile native** | **Yes (claimed)** | No | No | Yes (3g fingertip) | Yes (100 Hz S0) |
| **Whole-body** | Bimanual only | Bimanual + UR5e + mobile | Humanoid (multi-embodiment) | Whole-body humanoid | Whole-body humanoid |
| **System 0** | Engineering-stack only (3 ms) | None published | None | **Yes (1 kHz neural prior)** | **Yes (100 Hz tactile)** |
| **Latency claim** | **3 ms end-to-end / 500 Hz** | 63 ms / chunk | 63.9 ms / chunk on L40 | 1 kHz S0 / 200 Hz S1 / S2 async | 100 Hz S0 / 10 Hz S1 / 1 Hz S2 |
| **Training data** | 200,000+ h mixed | Teleop-heavy | 20,854 h EgoScale + thousands h teleop | 1,000+ h human motion-cap (S0) | Tactile teleop |
| **arXiv paper** | **No** | No (model card) | No | No | No |
| **Open weights** | **No** | **No** | **Yes (Apache 2.0)** | No | No |
| **Public benchmarks** | **None** | RECAP / mobile generalisation | DROID / LIBERO / SimplerEnv finetunes | None | None |
| **Hardware shipped** | Genesis Hand 1.0 + glove | None (cloud + 3rd-party robots) | None (works on 3rd-party humanoids) | Figure 02 humanoid | North humanoid |
| **Simulator** | **Genesis World (closed) + Genesis (open)** | Internal | Isaac Lab + Newton | Internal | Internal |
| **Distinctive bet** | **Wearable EMF glove + 1:1:1 hand morphology + sim-real loop** | Steerability + RECAP self-improvement | Apache-2.0 commercial-grade weights + EgoScale | Whole-body 1 kHz neural S0 | Tactile-fine-motor S0 |

**Reading the table.** Genesis's distinguishing positioning is the **glove+hand+sim integrated data engine**. The model architecture is the most opaque of the five — π0.7 and GR00T at least disclose their backbones; Genesis discloses neither backbone nor parameter count. Helix-02 and CraftNet sit in a different category (whole-body humanoid + explicit S0/S1/S2 framing); GENE-26.5 is a bimanual-arm play, not a humanoid play, and doesn't take a public position on cognitive layering.

---

## 8. The disclosure-vs-evidence gap

Compared to every other 2025–2026 VLA reviewed in this wiki, GENE-26.5 has the *thinnest* publicly-verifiable evidence base. This is a frank audit:

| Dimension | What's claimed | What's evidence | Gap |
|---|---|---|---|
| **Architecture** | "Flow-matching unified VLA, VLM + world-model priors" | 1 sentence in blog | Backbone undisclosed; no diagram; no ablation |
| **Data scale** | 200,000+ hours | Single round number | Per-source breakdown undisclosed; how many hours are *action-labeled* vs *unlabeled video* unknown |
| **Training compute** | None disclosed | None | No FLOPs, no GPU-hours, no batch size, no scaling-law constants |
| **Latency** | 3 ms end-to-end | Engineering-plausible (PREEMPT_RT supports it) | But what's the *policy-inference* component vs *actuator-write* component? |
| **Data efficiency** | <1 hr / 200 ep for <20 s skills | Demo videos only | No held-out task list; no comparison to π0.7 / GR00T fine-tune efficiency |
| **Generalization** | Zero-shot on tasks "excluded from pre-training" | Simulation scaling curve in blog | Held-out task identity undisclosed; sim-to-real correlation deferred |
| **Rubik's Cube "first"** | First general-purpose bimanual | Video demo | "General-purpose" not defined; competing claims not addressed |
| **Sim-to-real correlation** | Coming "in upcoming release" | Promised, not delivered | The single most important load-bearing claim of the data-engine pitch |
| **Comparison baselines** | None | None | No π0.7, no GR00T, no LIBERO, no SimplerEnv, no DROID |
| **Reproducibility** | None | None | Closed weights; no API; no academic engagement path |

**Why this matters.** Foundation-model claims in robotics are not idle marketing — Figure (Helix), NVIDIA (GR00T N1 paper), Physical Intelligence (π0 → π0.7 model cards), and Sharpa (CraftNet at CES) all shipped *more* technical detail than Genesis has so far. Even Skild AI publishes a longer technical blog. The current evidence base for GENE-26.5 is closest to **Tesla Optimus's** disclosure norm — heavy on demos, light on architecture — which has historically not been well-received in the academic VLA community.

**The promised correction.** Genesis explicitly says sim-to-real correlation evidence and a "Genesis World update" are coming. If those land with quantified scaling laws (analogous to EgoScale's `L_val = 0.024 − 0.003·ln(D)`, R²=0.9983), the disclosure picture changes substantially. **This page should be revisited at that release.**

---

## 9. Where Genesis sits in the wiki taxonomy

### 9.1 Architecture category mapping

In [[Review-VLA-Architecture]]'s 10+ category schema, GENE-26.5 lands in:

- **Primary: [Category B — flow-matching action expert](Review-VLA-Architecture#category-b--flow-matching-action-expert)**, alongside the π series, FLOWER, RFS, and the NeurIPS 2025 KI / RTC / ReinFlow recipes.
- **Secondary: [Category J — sensory-augmented (tactile)](Review-VLA-Architecture#category-j--sensory-augmented-3d--tactile--event)**, alongside Tactile-VLA, VLA-Touch, TaF-VLA, OmniVTLA. Native tactile is one of GENE-26.5's distinguishing inputs.
- **Tertiary: [Category E — world-model auxiliary](Review-VLA-Architecture#category-e--world-model-based--vam-backbones)**, given the "action-conditioned video-generation models as priors" framing, though without details this categorisation is speculative.

### 9.2 Where it doesn't fit

- **Not [Category A](Review-VLA-Architecture#category-a--autoregressive-action-tokens)** — flow matching, not AR
- **Not [Category D](Review-VLA-Architecture#category-d--discrete-diffusion-inside-the-vlm)** — continuous, not discrete diffusion
- **Not [Category F](Review-VLA-Architecture#category-f--hierarchical--dual-system--moe)** dual-system in the published sense — Genesis hasn't taken a public position on S2 hierarchical decomposition; the 500 Hz controller is engineering-tier S0, not a published cognitive split
- **Not [Category G](Review-VLA-Architecture#category-g--reasoning-augmented-cot)** reasoning-augmented — no published CoT, ECoT, or visual reasoning component

### 9.3 Comparison to siblings the wiki covers

- **vs [[π0.7|Review-pi07]]**: Same flow-matching family, different data strategy. π0.7 = teleop-pure + memory + steerable foundation-world-model subgoal; Genesis = glove + tactile + 1:1 hand + Genesis World sim.
- **vs [[GR00T N1.7|Review-GR00T-Series]]**: Both prioritise data-engine. GR00T scaled the *base* of the pyramid via EgoScale 20kh; Genesis claims a *bigger* mix (200kh) but obscures the breakdown. GR00T flipped to Apache-2.0; Genesis is closed.
- **vs [[Figure Helix-02|Review-System-0-1-2]] §5.1**: Both are full-stack. Figure ships a humanoid; Genesis ships a hand. Figure has explicit S0/S1/S2 framing; Genesis has implicit S0 only via the control stack.
- **vs [[Sharpa CraftNet|Review-System-0-1-2]] §5.2**: Both invest in tactile. Sharpa frames it as System 0; Genesis as a sensor modality input to the unified VLA.
- **vs [[Tactile-VLA family|Review-Dexterous-Manipulation]] §J**: Genesis is the *largest-scale tactile-native VLA claimed to date* if the 200kh number includes glove+tactile data. But the architectural integration of tactile is undisclosed.

---

## 10. Open questions

1. **What's the 200,000-hour breakdown?** If it's 50% glove + 30% ego video + 20% teleop, that's an unprecedented action-labeled corpus. If it's 90% internet video + 10% real action data, the headline is misleading. Genesis hasn't said.

2. **What's the VLM backbone?** Whether GENE-26.5 is built on PaliGemma, Qwen2.5-VL, Qwen3-VL, Gemma3-VL, or a custom backbone determines whether the model can be expected to inherit known [[VLM4VLA|Review-VLM4VLA]] strengths and limitations. The choice also signals whether Genesis is bandwagon-following (Qwen3-VL like NVIDIA) or independent (custom).

3. **Does the 3 ms / 500 Hz claim include policy inference, or only the actuator write?** Per §5, the answer determines whether GENE-26.5 implicitly has a System 0 / System 1 split — and if so, where the boundary lives.

4. **Is Genesis World genuinely realistic enough for sim-eval-as-real-eval?** The 150-robot-hour-per-data-point sim-eval cost only pays off if there's measurable sim-to-real transfer. The promised correlation paper is the load-bearing piece of evidence.

5. **Will Genesis follow GR00T to Apache-2.0?** GR00T N1.7's April 2026 license flip changed the field. Genesis's $105M seed + commercial-stack investment suggests they'll stay closed until at least a Series A, but the EU/Bpifrance angle could push them toward openness for regulatory / academic-engagement reasons.

6. **Is the wearable-glove data-collection model commercially viable at scale?** The pitch — pharma / lab / manufacturing workers wear gloves while doing daily jobs — is operationally novel. Whether enterprise customers actually consent to per-employee instrumentation is an open empirical question. If yes, Genesis has a permanent data moat. If no, the 200kh number plateaus at the current Genesis-internal collection.

7. **How does Genesis Hand 1.0 compare on benchmark dexterity tasks?** The claimed 20-DoF back-drivable hand has no published benchmark performance vs Shadow Hand, Allegro, LEAP v2, or Sharpa's North hand. The hand is the *receiving end* of the data engine; if it underperforms in fine motor, the whole stack's value proposition weakens.

8. **Where does GENE-26.5 stand on the [[System 0/1/2|Review-System-0-1-2]] framing?** The 3 ms / 500 Hz controller is functionally a System 0; the flow-matching VLA is functionally a System 1; an S2 reasoning tier is unmentioned. Genesis hasn't taken a public position. Whether they will adopt the framing in GENE-27.x or refuse it (à la π series) is signalling worth tracking.

---

## 11. Sources

### Primary
- **Genesis blog (May 7, 2026):** https://www.genesis.ai/blog/gene-26-5-advancing-robotic-manipulation-to-human-level
- **Press release (PR Newswire, May 6, 2026):** https://www.prnewswire.com/news-releases/genesis-ai-unveils-gene-26-5--the-first-ai-brain-to-enable-robots-with-human-level-physical-manipulation-capabilities-302763638.html

### Coverage
- **TechCrunch — "Genesis AI has gone full stack" (May 6, 2026):** https://techcrunch.com/2026/05/06/khosla-backed-robotics-startup-genesis-ai-has-gone-full-stack-demo-shows/
- **The Robot Report — "Genesis AI introduces GENE foundation model":** https://www.therobotreport.com/genesis-ai-introduces-gene-foundation-model-more-dexterous-manipulation/
- **Robotics Tomorrow:** https://www.roboticstomorrow.com/news/2026/05/06/genesis-ai-unveils-gene-265-the-first-ai-brain-to-enable-robots-with-human-level-physical-manipulation-capabilities/26519/
- **Fox News:** https://www.foxnews.com/tech/new-ai-brain-lets-robots-move-like-humans
- **Global Banking and Finance — "French startup unveils…":** https://www.globalbankingandfinance.com/french-startup-unveils-ai-model-robots-human-like-hand/

### Company background
- **TechCrunch — Genesis AI $105M seed (July 2025):** https://techcrunch.com/2025/07/01/genesis-ai-launches-with-105m-seed-funding-from-eclipse-khosla-to-build-ai-models-for-robots/
- **The Robot Report — $105M raise:** https://www.therobotreport.com/genesis-ai-raises-105m-building-universal-robotics-foundation-model/
- **TFN — emerge from stealth:** https://techfundingnews.com/genesis-ai-105m-seed-funding/
- **SiliconANGLE — universal robot foundation model:** https://siliconangle.com/2025/07/01/robotics-lab-genesis-ai-launches-105m-develop-universal-robot-foundation-model-ai-platform/
- **Zhou Xian on LinkedIn:** https://www.linkedin.com/in/zhou-xian-588128150/

### Open-source Genesis simulator (academic precursor)
- **Project page:** https://genesis-embodied-ai.github.io/
- **GitHub:** https://github.com/Genesis-Embodied-AI/genesis-world
- **Documentation:** https://genesis-world.readthedocs.io/
- **DataCamp guide:** https://www.datacamp.com/blog/genesis-physics-engine
- **Kingy AI announcement:** https://kingy.ai/news/announcing-the-genesis-project-ultra-fast-generative-physics-simulation-engine-sets-new-standard-for-robotics-and-ai/

---

## 12. Related wiki pages

- [[Review: VLA Architectures|Review-VLA-Architecture]] §5.B (flow-matching) and §5.J (sensory-augmented) — where GENE-26.5 sits in the taxonomy
- [[Review: π series evolution|pi-series-evolution]] · [[π0.6|Review-pi06]] · [[π0.7|Review-pi07]] — the closest architectural family
- [[Review: GR00T Series|Review-GR00T-Series]] — the data-engine peer (and Apache-2.0 counter-example)
- [[Review: System 0 / 1 / 2|Review-System-0-1-2]] §5 — Figure Helix-02 and Sharpa CraftNet for full-stack peer comparisons
- [[Review: Dexterous Manipulation|Review-Dexterous-Manipulation]] — for tactile/glove/dex-hand context
- [[Review: VLM↔Action Connection|Review-VLM-Action-Connection]] — the seven mechanisms for S2→action coupling, all unspecified for GENE-26.5
- [[Review: VLA Memory|Review-VLA-Memory]] — long-horizon (4-min cooking) implies memory but mechanism undisclosed
- [[EgoDex|ICLR-2026-EgoDex]] / [[Human-Video Pretraining|ICLR-2026-Human-Video-Pretraining]] — the academic-counterpart pipelines for ego-video data
- [[CoRL-2025-DexUMI|CoRL-2025-DexUMI]] — the closest published academic analogue to Genesis's glove approach

← Back to [[Home]]
