# 📖 In-Depth Reviews — full catalog

Every cross-paper topic review, lab/series program review, and per-paper long-form in this wiki, in one place. The [[sidebar|Home]] links only the most-used entries; this page is the complete index.

← Back to [[Home]] · visual map: [[Knowledge Graph|Knowledge-Graph]]

---

## 1. Cross-paper topic reviews

*Taxonomy + comparison tables + decision guide each.*

### VLA core
- [[VLA Architectures|Review-VLA-Architecture]] — 13 action-decoder categories; the canonical "what architecture?" review (sub-pages: [[category details|Review-VLA-Architecture-Categories]] · [[paper table|Review-VLA-Architecture-Papers]])
- [[VLM↔Action Connection|Review-VLM-Action-Connection]] — 7 ways the VLM conditions the action expert
- [[VLA Attention|Review-VLA-Attention]] — per-family attention masks (π · GR00T · StarVLA · Qwen-VL)
- [[VLA Memory|Review-VLA-Memory]] — 6 memory architectures + decision guide
- [[In-Context Imitation & Demo-Following|Review-In-Context-Imitation]] 🆕 — watch a demo, reproduce it (no per-task FT): cross-attention · recurrent · fast-weight/TTT · retrieval · token-ICL, mapped to RoboMME's imitation suite
- [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]] — goal/subgoal-image VLAs vs π0.7
- [[Independent Visual Representation|Review-Independent-Visual-Representation]] — when vision is built *outside* the VLM
- [[VLA Hybrid Architectures|Review-VLA-Hybrid-Architectures]] 🆕 — the WAM+VLA convergence; three-expert MoT with vision as a separate tower (Motus · BagelVLA · HALO · BAGEL) + a design guide
- [[Multi-Task VLA|Review-Multitask-VLA]] 🆕 — why one policy fails across many tasks (negative transfer, non-mergeability, forgetting) + the fix landscape (MergeVLA merging · MoE · gradient · instruction grounding · continual)
  - [[HiMoE-VLA|Review-HiMoE-VLA]] 🆕 — hierarchical depth-wise MoE (action-space → embodiment) beats negative transfer
  - [[DyGRO-VLA|Review-DyGRO-VLA]] 🆕 — cross-task RL fine-tuning without forgetting (protect shared latent + grouped RL residuals)
  - [[Motus|Review-MOTUS]] 🆕 — unified scheduled MoT (understanding+video-gen+action, 8B, open)
  - [[HALO|Review-HALO]] 🆕 — three-expert EM-CoT VLA (think→imagine→act); ablates the vision tower's value
  - [[BAGEL|Review-BAGEL]] 🆕 — the base multimodal MoT recipe (VAE+ViT dual encoders) robot VLAs inherit

### Learning & training
- [[RL for VLA|RL]] — residual · RL-token · outcome-conditioned · world-model RFT (RSS 2026: + advantage conditioning)
- [[VLA Training Frameworks|Review-VLA-Training-Frameworks]] — StarVLA (Lego-modular) vs TRI VLA Foundry
- [[LBM Co-training Study|Review-LBM-Cotraining]] — TRI's co-training evidence base (sequel: [[RSS 89-policy study|RSS-2026-LBM-Cotraining-Study]])
- [[Human Video → Robot Transfer|Review-Human-Video-Transfer]] 🆕 — the emergence / decoupling / synthesis fork
- [[Egocentric Video for Pre-Training|Review-Egocentric-Video-Pretraining]] 🆕 — *how* label-free first-person video becomes a pretraining signal (pseudo-actions · latent actions · world models · retargeting) + datasets + scaling laws
- [[Real-Time Execution|Review-Realtime-Execution]] 🆕 — chunking, continuation, anytime decoding, async systems
- [[RoboTTT (context scaling)|Review-RoboTTT]] 🆕 — NVIDIA GEAR: 8K-timestep context via Test-Time-Training fast weights in GR00T N1.7's DiT (constant latency)
- [[Stellar VLA (continual imitation learning)|Review-Stellar-VLA]] 🆕 — Dirichlet-Process self-evolving knowledge space + knowledge-routed MoE *(preprint)*

### Evaluation methodology
- [[VLA Evaluation|Review-VLA-Evaluation]] 🆕 — the in-distribution indictment + the 2026 toolkit (perturbation pyramids, real-to-sim, statistics)

### Robot capability & sensing
- [[Dexterous Manipulation|Review-Dexterous-Manipulation]] — 70+ papers; "RL is still the dex core"
- [[Dexterous-Hand Data Pyramid|Review-Dexterous-Hand-Data-Pyramid]] 🆕 — data types (web-video → glove → retarget → sim → teleop) + one approach×data matrix + current/future insight
  - [[Do As I Do|Review-DoAsIDo]] 🆕 — device-free everyday video → dexterous data via 4D reconstruction + dynamics-aware retargeting
  - [[AnyDexRT|Review-AnyDexRT]] 🆕 — calibration-free, cross-hand human→robot retargeting (the L4 bridge, 7 hands)
  - [[YUBI|Review-YUBI]] 🆕 — handheld finger-driven gripper, deploy w/o retargeting; 8,434 h / 1.20M ep bimanual dataset
  - [[DexEXO|Review-DexEXO]] 🆕 — wearability-first exoskeleton, visual-match to a 6-DoF hand; beats DexUMI/teleop on contact-rich tasks
  - [[T-Rex|Review-T-Rex]] 🆕 — variable-rate MoT with a fast tactile expert; reactive force control, +30pts over EgoScale on delicate tasks
  - [[RLDX-1|Review-RLDX-1]] 🆕 — RLWRLD's dexterity-first foundation model (MSAT 4-stream); human-hand-first data *(vendor claims)*
  - [[Genesis GENE-26.5|Review-Genesis-GENE]] 🆕 — Genesis AI's glove-first dexterous FM; 1:1:1 tactile glove, <1h robot fine-tune *(vendor claims)*
- [[Tactile VLA|Review-Tactile-VLA]] — how touch enters the policy × sensor hardware × trends
- [[Cross-Embodiment|Review-Cross-Embodiment]] — one policy, many bodies *(training-data cut)*
- [[Single-Checkpoint Multi-Robot Deployment|Review-Single-Checkpoint-Multi-Robot]] 🆕 — one *frozen* checkpoint controlling many robots at inference (routed seen-robot vs zero-shot-to-unseen: LAP · Green-VLA · Gemini Robotics 1.5 · RT-X · CrossFormer · π0.7)
- [[Humanoid VLA|Review-Humanoid-VLA]] — whole-body & bipedal loco-manipulation
- [[System 0 / 1 / 2|Review-System-0-1-2]] — the cognitive-tier framing for humanoid stacks

### World models, evaluation & robustness
- [[World Models|Review-World-Models]] — what a world model predicts × how robotics uses it
- [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] — first controlled world-model-vs-VLA benchmark
- [[NVIDIA WAM thesis + Cosmos 3|Review-NVIDIA-WAM-Cosmos3]] — the "imagine→act" thesis deep-dive
- [[DreamZero (WAM-as-policy)|Review-DreamZero]] 🆕 — NVIDIA's 14B video-diffusion World Action Model; >2× over VLAs, real-time 7 Hz
- [[ω-0 (humanoid latent WAM)|Review-Omega0]] 🆕 — reconstruction-free latent future prediction for concurrent whole-body loco-manipulation *(preprint)*
- [[DYNA-2 (industry WAM)|Review-Dyna2]] 🆕 — Dyna Robotics' human-video-only world-action model; claimed 1M-hour scaling law *(company release — vendor claims)*

### ML foundations
- [[ML hub|ML]] · [[Attention Variants|ML-Attention]] · [[Normalization Variants|ML-Normalization]]

---

## 1b. Latest-paper reviews (preprints)

*Reviewed ahead of venue publication — see [[Latest Papers|Latest-Papers]].*
- [[ω-0 (humanoid WAM)|Review-Omega0]] 🆕 — latent-predictive whole-body loco-manipulation
- [[Stellar VLA (continual learning)|Review-Stellar-VLA]] 🆕 — Dirichlet-Process knowledge space for CIL
- [[DYNA-2 (WAM, human-video scaling)|Review-Dyna2]] 🆕 — Dyna Robotics' world-action model release *(company claims)*
- [[Motus (unified latent-action WAM)|Review-MOTUS]] 🆕 — one scheduled 8B MoT = world model / VLA / IDM / video gen *(open weights)*
- [[Cortex 2.0 (foresight-planning hybrid)|Review-Cortex2]] 🆕 — Sereact's world-model planner scores imagined futures *(deployment-reported)*
- [[Being-H0.7 (latent world-action model)|Review-Being-H07]] 🆕 — posterior/prior latent reasoning, reactive at inference

## 2. Lab & series programs

- [[π Series Evolution|pi-series-evolution]] — π0 → π0.5 → π0.6 → π*0.6/RECAP → π0.7; companion baselines: [[π0.6|PI-pi06]] · [[π0.7|PI-pi07]] · [[π*0.6 + RECAP|PI-RECAP]]; long-forms: [[π0.6|Review-pi06]] · [[π0.7|Review-pi07]]
- [[GR00T N1 → N1.7|Review-GR00T-Series]] — NVIDIA's open humanoid line
- [[Qwen Team's VLA Program|Review-Qwen-Team-VLA]] — VLM4VLA → Qwen-VLA → Qwen-Robot Suite; constituents: [[Qwen-VLA|Review-Qwen-VLA]] · [[Qwen-RobotManip|Review-Qwen-RobotManip]] · [[Qwen-RobotNav|Review-Qwen-RobotNav]] · [[Qwen-RobotWorld|Review-Qwen-RobotWorld]] · [[VLM4VLA|Review-VLM4VLA]]
- [[Ψ₀ humanoid foundation model|Review-Psi0]] — USC PSI Lab × NVIDIA open humanoid stack (RSS 2026)

---

## 3. Per-paper long-forms

### Architecture / runtime
- [[Discrete Diffusion VLA|Review-Discrete-Diffusion-VLA]] · [[Fast-in-Slow|Review-Fast-in-Slow]] · [[AsyncVLA|Review-AsyncVLA]] · [[DuoCore-FS|Review-DuoCore-FS]] · [[Steerable Policies|Review-Steerable-Policies]]

### Data / training / evaluation
- [[VLM4VLA|Review-VLM4VLA]] · [[Action Space: EEF vs Joint|Review-Demystifying-Action-Space]] · [[RoboMME (memory benchmark)|Review-RoboMME]]

### World models / systems / tactile
- [[DreamDojo|Review-DreamDojo]] · [[Genesis GENE-26.5|Review-Genesis-GENE]] · [[OmniVTA (visuo-tactile WM)|Review-OmniVTA]] · [[FTP-1 (foundation tactile policy)|Review-FTP-1]]

### RSS 2026 per-paper pages (figure-illustrated)
- [[Ψ₀|Review-Psi0]] · [[π*0.6+RECAP|PI-RECAP]] · [[LDA-1B|RSS-2026-LDA-1B]] · [[mimic-video|RSS-2026-mimic-video]] · [[H2R Emergence|RSS-2026-Human2Robot-Emergence]]
- [[LBM co-training study|RSS-2026-LBM-Cotraining-Study]] · [[ViTacFormer|RSS-2026-ViTacFormer]] · [[Contact-Grounded Policy|RSS-2026-Contact-Grounded-Policy]] · [[DexGrasp-Zero|RSS-2026-DexGrasp-Zero]] · [[One-Hand|RSS-2026-One-Hand]]
- [[PolaRiS|RSS-2026-PolaRiS]] · [[LIBERO-X|RSS-2026-LIBERO-X]] · [[OAT|RSS-2026-OAT]] · [[Legato|RSS-2026-Legato]] · [[HoMMI|RSS-2026-HoMMI]] — context: [[RSS 2026 survey|RSS-2026-VLA-Manipulation-Survey]]

---

*When adding a new review, list it here and in [[Changelog]]; the sidebar stays top-level-only.*

← Back to [[Home]]
