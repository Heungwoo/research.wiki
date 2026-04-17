# ReinFlow — Online RL Fine-Tuning for Flow-Matching Policies

> **Venue:** NeurIPS 2025 · **arXiv:** [2505.22094](https://arxiv.org/abs/2505.22094)
> **Category:** RL / Flow-Matching Policies

## Approach diagram

```mermaid
flowchart LR
  Base[Pretrained flow policy:<br/>π0 / π0.5 / GR00T-N1.5] --> Noise[Inject learnable noise<br/>at each flow step]
  Noise --> Markov[Discrete-time Markov process<br/>with EXACT likelihoods]
  Markov --> RL[Online RL fine-tune<br/>PPO/GRPO with exact log-probs]
  RL --> Better[+135% reward legged<br/>+40% manipulation<br/>at very few denoising steps]
```

## Problem
Flow-matching policies (the π-series, GR00T-N1.5) are **deterministic** by construction — they don't expose action log-probabilities. That makes the standard RL toolkit (PPO, policy gradient) non-trivial to apply. Prior workarounds either change the architecture (discrete-diffusion VLAs) or use log-prob-free signals ([[RECAP|ICLR-2026-RECAP]]'s outcome conditioning, DSRL's noise-latent). Neither is a drop-in for flow matching.

## Method
**Inject learnable noise into the deterministic flow path** so that each flow integration step becomes a probabilistic Markov transition with **exact likelihoods**. This makes the policy a discrete-time Markov process that standard RL (PPO, GRPO) can optimize.

Crucially, the noise injection is:
- **Learnable** (not hand-designed)
- **Trainable via RL** alongside the policy
- **Drop-in** on existing flow-matching VLAs (π0, π0.5, GR00T-N1.5)

## Results
- **+135% reward** on legged locomotion tasks vs. flow-matching baseline.
- **+40% on manipulation** with very few denoising steps.
- Works with **PPO and GRPO** out of the box.

## Significance
Solves a specific technical blocker: *how do you run standard RL on a deterministic flow policy?* ReinFlow is the mechanism-complete answer, orthogonal to [[RECAP|ICLR-2026-RECAP]]'s outcome conditioning and the ICLR 2026 residual-RL stack ([[PLD|ICLR-2026-PLD]], [[RL Tokens|ICLR-2026-RL-Tokens]], [[RFS|ICLR-2026-RFS]]).

Extends [[DSRL|CoRL-2025-DSRL]]'s noise-latent-RL thesis from diffusion policies to flow-matching policies.

## Links
- arXiv: https://arxiv.org/abs/2505.22094
- NeurIPS virtual page: https://neurips.cc/virtual/2025/loc/san-diego/poster/119473
- GitHub: https://github.com/ReinFlow/ReinFlow

## Related pages
- [[DSRL|CoRL-2025-DSRL]] (CoRL 2025 noise-latent-RL ancestor)
- [[RECAP|ICLR-2026-RECAP]] · [[RL Tokens|ICLR-2026-RL-Tokens]] · [[VLA-RFT|ICLR-2026-VLA-RFT]] · [[SimpleVLA-RL|ICLR-2026-SimpleVLA-RL]] (ICLR 2026 RL-for-VLA siblings)
- [[RL for VLA|RL]]

← Back to [[NeurIPS-2025]]
