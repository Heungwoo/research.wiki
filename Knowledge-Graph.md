# 🕸️ Knowledge Graph — navigate the wiki visually

A visual map of how the wiki's pages connect. **Click any node to jump to that page** (GitHub renders these Mermaid graphs; if your viewer disables click-through, use the wikilink legend under each graph). Four views: the overall map, how the cross-paper reviews interconnect, the model lineages, and the world-model thematic cluster.

← Back to [[Home]] · full list in the sidebar.

---

## 1. Overall map — three ways in

```mermaid
flowchart TB
  HOME(["🏠 Home"])
  HOME --> V["By venue"]
  HOME --> R["By topic review"]
  HOME --> L["By model lineage"]
  HOME --> F["Foundational refs"]

  V --> ICLR["ICLR 2026"]
  V --> ICRA["ICRA 2026"]
  V --> CVPR["CVPR 2026/25"]
  V --> NEUR["NeurIPS 2025"]
  V --> CORL["CoRL 2025"]
  V --> IROS["IROS 2025"]

  R --> ARCHm["VLA Architectures<br/>(hub review)"]
  R --> WMm["World Models"]
  R --> RLm["RL for VLA"]
  R --> more["+ 8 more reviews →<br/>see graph 2"]

  L --> pim["π-series"]
  L --> grootm["GR00T N1→N1.7"]
  L --> rtcm["RTC → REMAC"]

  click ICLR "https://github.com/Heungwoo/research/wiki/ICLR-2026-VLA-Manipulation-Survey"
  click ICRA "https://github.com/Heungwoo/research/wiki/ICRA-2026-VLA-Manipulation-Survey"
  click CVPR "https://github.com/Heungwoo/research/wiki/CVPR-2026-VLA-Manipulation-Survey"
  click NEUR "https://github.com/Heungwoo/research/wiki/NeurIPS-2025-VLA-Manipulation-Survey"
  click CORL "https://github.com/Heungwoo/research/wiki/CoRL-2025-VLA-Manipulation-Survey"
  click IROS "https://github.com/Heungwoo/research/wiki/IROS-2025-VLA-Manipulation-Survey"
  click ARCHm "https://github.com/Heungwoo/research/wiki/Review-VLA-Architecture"
  click WMm "https://github.com/Heungwoo/research/wiki/Review-World-Models"
  click RLm "https://github.com/Heungwoo/research/wiki/RL"
```

**Legend:** Venues → [[ICLR 2026|ICLR-2026-VLA-Manipulation-Survey]] · [[ICRA 2026|ICRA-2026-VLA-Manipulation-Survey]] · [[CVPR 2026|CVPR-2026-VLA-Manipulation-Survey]] · [[NeurIPS 2025|NeurIPS-2025-VLA-Manipulation-Survey]] · [[CoRL 2025|CoRL-2025-VLA-Manipulation-Survey]] · [[IROS 2025|IROS-2025-VLA-Manipulation-Survey]].

---

## 2. Cross-paper reviews — how the topics interconnect

```mermaid
flowchart LR
  ARCH["VLA Architectures"]
  WM["World Models"]
  VLMA["VLM↔Action"]
  ATTN["VLA Attention"]
  SYS["System 0/1/2"]
  RL["RL for VLA"]
  MEM["VLA Memory"]
  XEMB["Cross-Embodiment"]
  GOAL["Goal-Image Cond."]
  DEX["Dexterous Manip."]
  WAM["WAM vs VLA Robustness"]
  MLF["ML foundations"]

  ARCH ---|"Category E, expanded"| WM
  ARCH ---|"wiring axis"| VLMA
  ARCH ---|"attention axis"| ATTN
  ARCH --- XEMB
  ARCH --- MEM
  ARCH --- DEX
  WM ---|"empirical check"| WAM
  WM ---|"WM-as-prompt overlap"| GOAL
  WM ---|"world-model RFT"| RL
  GOAL --- ARCH
  SYS ---|"S2→S1 hand-off"| VLMA
  SYS --- DEX
  DEX --- XEMB
  MEM --- XEMB
  MLF --- ATTN

  click ARCH "https://github.com/Heungwoo/research/wiki/Review-VLA-Architecture"
  click WM "https://github.com/Heungwoo/research/wiki/Review-World-Models"
  click VLMA "https://github.com/Heungwoo/research/wiki/Review-VLM-Action-Connection"
  click ATTN "https://github.com/Heungwoo/research/wiki/Review-VLA-Attention"
  click SYS "https://github.com/Heungwoo/research/wiki/Review-System-0-1-2"
  click RL "https://github.com/Heungwoo/research/wiki/RL"
  click MEM "https://github.com/Heungwoo/research/wiki/Review-VLA-Memory"
  click XEMB "https://github.com/Heungwoo/research/wiki/Review-Cross-Embodiment"
  click GOAL "https://github.com/Heungwoo/research/wiki/Review-Goal-Image-Conditioning"
  click DEX "https://github.com/Heungwoo/research/wiki/Review-Dexterous-Manipulation"
  click WAM "https://github.com/Heungwoo/research/wiki/Review-WAM-vs-VLA-Robustness"
  click MLF "https://github.com/Heungwoo/research/wiki/ML"
```

**Legend:** [[VLA Architectures|Review-VLA-Architecture]] · [[World Models|Review-World-Models]] · [[VLM↔Action|Review-VLM-Action-Connection]] · [[VLA Attention|Review-VLA-Attention]] · [[System 0/1/2|Review-System-0-1-2]] · [[RL for VLA|RL]] · [[VLA Memory|Review-VLA-Memory]] · [[Cross-Embodiment|Review-Cross-Embodiment]] · [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]] · [[Dexterous Manipulation|Review-Dexterous-Manipulation]] · [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] · [[ML foundations|ML]].

---

## 3. Model lineages

```mermaid
flowchart LR
  subgraph PI["π-series (Physical Intelligence)"]
    p0["π0"] --> p05["π0.5"] --> p06["π0.6"] --> rec["π*0.6 / RECAP"] --> p07["π0.7"]
  end
  subgraph GR["NVIDIA GR00T"]
    g1["N1"] --> g15["N1.5"] --> g16["N1.6"] --> g17["N1.7"]
  end
  subgraph OV["OpenVLA family"]
    ov["OpenVLA"] --> oft["OpenVLA-OFT / FASTER"]
  end
  subgraph RTC["Real-time chunking line"]
    rtc["RTC"] --> ttr["training-time RTC<br/>(PI, ext.)"] --> rem["REMAC"] --> asy["AsyncVLA"]
  end

  click p05 "https://github.com/Heungwoo/research/wiki/CoRL-2025-pi05"
  click p06 "https://github.com/Heungwoo/research/wiki/PI-pi06"
  click rec "https://github.com/Heungwoo/research/wiki/PI-RECAP"
  click p07 "https://github.com/Heungwoo/research/wiki/PI-pi07"
  click g17 "https://github.com/Heungwoo/research/wiki/Review-GR00T-Series"
  click g1 "https://github.com/Heungwoo/research/wiki/Review-GR00T-Series"
  click ov "https://github.com/Heungwoo/research/wiki/CoRL-2024-OpenVLA"
  click oft "https://github.com/Heungwoo/research/wiki/ICLR-2026-FASTER"
  click rtc "https://github.com/Heungwoo/research/wiki/NeurIPS-2025-Real-Time-Chunking"
  click rem "https://github.com/Heungwoo/research/wiki/ICLR-2026-Masked-Action-Chunking"
  click asy "https://github.com/Heungwoo/research/wiki/Review-AsyncVLA"
```

**Legend:** π — [[π series evolution|pi-series-evolution]] · [[π0.5|CoRL-2025-pi05]] · [[π0.6|PI-pi06]] · [[π*0.6/RECAP|PI-RECAP]] · [[π0.7|PI-pi07]] ([[long-form|Review-pi07]]). GR00T — [[N1→N1.7|Review-GR00T-Series]]. OpenVLA — [[OpenVLA|CoRL-2024-OpenVLA]] → [[FASTER|ICLR-2026-FASTER]]. RTC — [[RTC|NeurIPS-2025-Real-Time-Chunking]] → [[REMAC|ICLR-2026-Masked-Action-Chunking]] → [[AsyncVLA|Review-AsyncVLA]].

---

## 4. World-model cluster (what predicts × how used)

```mermaid
flowchart TB
  WMR["World Models review"]
  WMR --> back["Backbone / VAM"]
  WMR --> rlenv["RL environment"]
  WMR --> data["Data factory"]
  WMR --> plan["Planner / IDM-decode"]

  back --> cosmos["Cosmos-Policy"]
  back --> genie["Genie-Envisioner"]
  rlenv --> wmpo["WMPO"]
  rlenv --> ctrl["Ctrl-World"]
  rlenv --> wgym["WorldGym"]
  data --> dgen["DreamGen"]
  plan --> goalv["Goal-VLA"]
  WMR --> aux["Aux loss → DreamVLA"]
  WMR ---|"empirical check"| wamr["WAM vs VLA Robustness"]
  WMR ---|"WM-as-prompt"| goalc["Goal-Image review"]

  click WMR "https://github.com/Heungwoo/research/wiki/Review-World-Models"
  click cosmos "https://github.com/Heungwoo/research/wiki/ICLR-2026-Cosmos-Policy"
  click genie "https://github.com/Heungwoo/research/wiki/ICLR-2026-Genie-Envisioner"
  click wmpo "https://github.com/Heungwoo/research/wiki/ICLR-2026-WMPO"
  click ctrl "https://github.com/Heungwoo/research/wiki/ICLR-2026-Ctrl-World"
  click wgym "https://github.com/Heungwoo/research/wiki/ICLR-2026-WorldGym"
  click dgen "https://github.com/Heungwoo/research/wiki/CoRL-2025-DreamGen"
  click goalv "https://github.com/Heungwoo/research/wiki/ICRA-2026-Goal-VLA"
  click aux "https://github.com/Heungwoo/research/wiki/NeurIPS-2025-DreamVLA"
  click wamr "https://github.com/Heungwoo/research/wiki/Review-WAM-vs-VLA-Robustness"
  click goalc "https://github.com/Heungwoo/research/wiki/Review-Goal-Image-Conditioning"
```

**Legend:** [[World Models|Review-World-Models]] · [[Cosmos-Policy|ICLR-2026-Cosmos-Policy]] · [[Genie-Envisioner|ICLR-2026-Genie-Envisioner]] · [[WMPO|ICLR-2026-WMPO]] · [[Ctrl-World|ICLR-2026-Ctrl-World]] · [[WorldGym|ICLR-2026-WorldGym]] · [[DreamGen|CoRL-2025-DreamGen]] · [[Goal-VLA|ICRA-2026-Goal-VLA]] · [[DreamVLA|NeurIPS-2025-DreamVLA]] · [[WAM vs VLA Robustness|Review-WAM-vs-VLA-Robustness]] · [[Goal-Image Conditioning|Review-Goal-Image-Conditioning]].

---

> **Note on interactivity:** GitHub renders Mermaid in wikis and supports node click-through to URLs. A fully interactive force-directed graph (Obsidian/Foam-style) would need JavaScript, which GitHub's wiki sandbox strips — so this page uses Mermaid (static but clickable) plus the wikilink legends. If you clone/serve the wiki in Obsidian or Foam, the wiki's internal links across all pages already form a live force-directed graph there.

← Back to [[Home]]
