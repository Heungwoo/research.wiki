# Changelog

Reverse-chronological log of page additions and major updates to this wiki. Dates are page-addition dates; **month-level** where the exact day is approximate. Back to [[Home]].

## 2026-07

- **2026-07-25** — [[Home]] redesign: stat strip added, Research Decision Map reorganized into four themed tables (🏗 Building · ⚡ Running & improving · 📊 Data & evaluation · 🦾 Embodiment) with a "current answer in one line" column, emoji section headers, compact 3-row reviews table; the Page Format / Maintenance Rule section moved off Home to the new [[Maintenance]] page (footer link).
- **2026-07-25** — Navigation restructure: new [[Reviews]] page as the full in-depth-review catalog (topic reviews · lab programs · per-paper long-forms · RSS 2026 figure pages); [[_Sidebar|Home]] slimmed from ~250 to ~45 lines, keeping only top-level entries (reviews hub + 6 star topics, model lineages, ML hub, one link per venue year, foundational refs) — per-paper links now live on venue pages and in Reviews; [[Home]] §3/§5 merged into a compact reviews section pointing at the catalog.
- **2026-07-25** — [[Knowledge Graph|Knowledge-Graph]] updated with RSS 2026: venue node added to the overall map (+ previously-missing ICML), Tactile-VLA/Humanoid-VLA nodes and RSS-labeled edges in the reviews graph, lineage extensions (RECAP marked RSS-oral; RTC → Legato branch + Ψ₀ adoption; new TRI-LBM and LIBERO robustness lines), world-model cluster additions (mimic-video, LDA-1B under a new unified-WM branch, Qwen-RobotWorld), and a new **fifth view**: the RSS 2026 improvement-loop cluster mapping all six threads to their 15 pages.
- **2026-07-25** — [[Home]] Research Decision Map refreshed with RSS 2026 findings: four new question rows (policy improvement from experience · human-video-vs-robot-data fork · co-training data selection · credible evaluation) and five rows updated with RSS evidence (Legato/OAT for real-time inference, LDA-1B/mimic-video for world models, ViTacFormer/CGP for dexterity, cross-hand pages + camera-frame EEF for cross-embodiment, Ψ₀ for humanoids). Header stats and start-here pointer (→ RSS survey) updated.
- **2026-07-25** — Remaining six RSS 2026 per-paper pages upgraded to figure-illustrated reviews with confirmed arXiv IDs: [[RSS-2026-OAT]] (2602.04215, Harvard×Stanford — desiderata Venn + anytime-decoding chart), [[RSS-2026-Legato]] (2602.12978, SJTU×Spirit AI — smoothness-vs-time scatter + hesitation traces), [[RSS-2026-Contact-Grounded-Policy]] (2603.05687, Purdue×Meta — teleop channels + predicted-contact pipeline; CVPR-workshop Outstanding award noted), [[RSS-2026-DexGrasp-Zero]] (2603.16806 — paradigm comparison + unseen-hand deployment grid), [[RSS-2026-One-Hand]] (2602.16712, UNC — canonical-hand overview), [[RSS-2026-LIBERO-X]] (2602.06556, Meituan×Beihang — L1–L5 pyramid; 2,520 demos/600 tasks/100 scenes added). Sidebar: RSS added to Conferences + full RSS 2026 section + recent in-depth reviews (Qwen series, Ψ₀) listed.
- **2026-07-25** — RSS 2026 major papers upgraded to figure-illustrated 1-page reviews: key figures extracted from the arXiv originals (all verified) with explanatory captions added to [[PI-RECAP]] (RECAP loop overview), [[Review-Psi0]] (G1 pantry teaser), [[RSS-2026-LDA-1B]] (data-tier/objective/results teaser), [[RSS-2026-Human2Robot-Emergence]] (emergence-vs-diversity chart), [[RSS-2026-mimic-video]] (VLA-vs-VAM + 10× chart), [[RSS-2026-LBM-Cotraining-Study]] (modality-matrix overview), [[RSS-2026-ViTacFormer]] (CVAE architecture + SharpaWave hardware details), [[RSS-2026-PolaRiS]] (4-part system + correlation scatter), [[RSS-2026-HoMMI]] (collection/gap/skills). arXiv IDs confirmed for all nine.
- **2026-07-25** — [[RSS 2026 — VLA & Manipulation Survey|RSS-2026-VLA-Manipulation-Survey]] — Sydney, Jul 13–17; 210 accepted papers, ~116 manipulation/hand/humanoid in scope, all abstracts verified against the official program. Six threads: RL-from-experience for VLAs (π*0.6/RECAP flagship), human-video transfer (emergence vs decoupling), video/world models vs VLA backbones, contact-as-representation, cross-embodiment dexterous hands, evaluation infrastructure. + [[RSS]] venue hub, 14 new per-paper pages (LDA-1B · H2R-Emergence · mimic-video · LBM co-training study · ViTacFormer · DexGrasp-Zero · One-Hand · Contact-Grounded Policy · PolaRiS · LIBERO-X · OAT · Legato · HoMMI), and [[PI-RECAP]] updated with the RSS camera-ready results.
- **2026-07-25** — [[Ψ₀ (in-depth)|Review-Psi0]] — open humanoid loco-manipulation foundation model (USC PSI Lab × NVIDIA, RSS 2026, arXiv 2603.12263): decoupled human-video→VLM / robot-data→MM-DiT recipe; 800 h EgoDex + 30 h robot data beats >10× corpora (incl. GR00T N1.6) by >40 pp on 8 real Unitree-G1 tasks; full-paper verified.
- **2026-07-24** — [[Qwen-VLA (in-depth)|Review-Qwen-VLA]] *(minor update)* — re-verified against arXiv v2 (Jun 1, 2026): added the new no-T2A baseline (60.9% → T2A worth **+10.2 pp**) and the v2 clarification that T2A shares the downstream action representation (chunk-first-frame delta EEF); T2A ablation numbers aligned to v2's one-decimal precision. All benchmark tables unchanged between versions.
- **2026-07-24** — [[VLM4VLA (in-depth)|Review-VLM4VLA]] *(minor update)* — re-verified against arXiv v2 (May 2026): corrected π0 Calvin Task-3 (0.786 → 0.686, the only substantive v1→v2 change); added version history and explicit Tsinghua × Qwen affiliation split to the header.
- **2026-07-24** — [[Qwen-RobotNav (in-depth)|Review-Qwen-RobotNav]] — navigation specialist on Qwen3-VL: parameterized observation interface (token budget · temporal decay · camera weights) with training-time randomization, 15.6M-sample corpus, agentic two-tier system (Qwen3.6-Plus planner + evidence notebook) with EQA SOTA; beats Qwen-VLA's nav numbers by ~15 pp.
- **2026-07-24** — [[Qwen-RobotWorld (in-depth)|Review-Qwen-RobotWorld]] — language-actioned video world model: 20B double-stream MMDiT + frozen Qwen2.5-VL action encoder, 8.6M-pair EWK corpus with five-layer action-language annotation, Scene2Robot H2R editing; 1st on EWMBench/DreamGen Bench. Program page updated with both.
- **2026-07-24** — [[Qwen Team's VLA Program|Review-Qwen-Team-VLA]] — cross-paper review of the Qwen team's VLA line (VLM4VLA → Qwen-VLA → Qwen-Robot Suite incl. RobotNav/RobotWorld): the shared doctrine (Qwen3.5-4B · flow matching · λ=0.1 VL co-training · synthetic-data scaling · language-as-interface), the diagnostic-to-flagship trace, and the internal contradictions between the two flagship VLAs.
- **2026-07-24** — [[Qwen-RobotManip (in-depth)|Review-Qwen-RobotManip]] — the Qwen team's second VLA (arXiv 2606.17846): alignment-first scaling thesis (80-dim canonical rep · camera-frame delta EEF + CaPE · in-context adaptation), ~38,100 h open-data-only corpus (24,808 h human-to-robot synthesis across 15 platforms), new RoboTwin-IF / RoboTwin-XE OOD benchmarks, RoboChallenge Table30-v1 generalist #1.

## 2026-06

- **2026-06-11** — [[Action Space: EEF vs Joint (in-depth)|Review-Demystifying-Action-Space]] — taxonomy (joint vs EEF · absolute vs delta · chunking), the EEF-vs-joint verdict, and the O(k)-vs-O(1) chunk-wise-delta result.
- **2026-06-11** — [[VLA Training Frameworks|Review-VLA-Training-Frameworks]] — cross-paper review of StarVLA (Lego-modular) vs TRI VLA Foundry (LLM→VLM→VLA); structure, supported features, pros/cons.
- **2026-06-10** — [[RoboMME (in-depth)|Review-RoboMME]] — memory-implementation breakdown (3 representations × 3 integration mechanisms on π0.5), full results tables, and the FrameSamp+Modulator code analysis.
- **2026-06-08** — [[ICML 2026 index|ICML-2026]] — 99 manipulation papers in 10 categories (abstract-verified), the 🏅 Top-20 synthesized ranking, and 16 new per-paper pages.
- **2026-06** — [[Qwen-VLA|Review-Qwen-VLA]] — the Qwen team's first dedicated VLA.
- **2026-06** — [[DuoCore-FS|Review-DuoCore-FS]] — Astribot's parallel fast-slow whole-body stack.
- **2026-06** — [[Tactile VLA|Review-Tactile-VLA]] — touch/force-grounded VLAs: architecture × sensor hardware × 2026 trends.
- **2026-06** — [[World Models|Review-World-Models]] — model-centric robotics world-model taxonomy (incl. WM + inverse-dynamics).
- **2026-06** — [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] — first controlled world-model-vs-VLA benchmark.

## 2026-05

- [[ICRA 2026 Survey|ICRA-2026-VLA-Manipulation-Survey]] — Vienna; record 5,088 submissions; 728 manip/VLA papers; deployment/sensor-centric (+12 topic analyses).
- [[CVPR 2026 Survey|CVPR-2026-VLA-Manipulation-Survey]] — Denver; VLA is now the modal manipulation contribution (+29 per-paper pages).
- [[Genesis GENE-26.5|Review-Genesis-GENE]] · [[AsyncVLA|Review-AsyncVLA]] · [[LBM Co-training (TRI)|Review-LBM-Cotraining]] · [[Steerable Policies|Review-Steerable-Policies]] · [[GR00T N1→N1.7|Review-GR00T-Series]].
- [[OmniVTA (visuo-tactile WM)|Review-OmniVTA]] — visuo-tactile world model.
- [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]] · [[System 0/1/2|Review-System-0-1-2]] · [[VLA Attention|Review-VLA-Attention]] · [[ML foundations|ML]].

## Earlier (2026-Q1 and before)

- Per-paper / per-series deep-dives: [[π0.7|Review-pi07]] · [[π0.6|Review-pi06]] · [[π Series Evolution|pi-series-evolution]] · [[Fast-in-Slow|Review-Fast-in-Slow]] · [[Discrete Diffusion VLA|Review-Discrete-Diffusion-VLA]] · [[VLM4VLA|Review-VLM4VLA]].
- Core topic reviews: [[VLA Architectures|Review-VLA-Architecture]] · [[VLM↔Action Connection|Review-VLM-Action-Connection]] · [[VLA Memory|Review-VLA-Memory]] · [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[RL for VLA|RL]].
- Venue surveys: [[NeurIPS 2025|NeurIPS-2025-VLA-Manipulation-Survey]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]] · [[IROS 2025|IROS-2025-VLA-Manipulation-Survey]] · [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[CVPR 2025|CVPR-2025-VLA-Manipulation-Survey]].
- Foundational references: [[OpenVLA|CoRL-2024-OpenVLA]] · [[ReKep|CoRL-2024-ReKep]] · [[AgiBot World Colosseo|IROS-2025-AgiBot-World]] · [[RoboBrain 2.0|RoboBrain-2]].

---

*How to maintain:* when adding a page, prepend a dated bullet under the current month. Use exact `YYYY-MM-DD` when known, else `YYYY-MM`. Keep [[Home]] §2 to the ~6 most recent; everything else lives here.

← Back to [[Home]]
