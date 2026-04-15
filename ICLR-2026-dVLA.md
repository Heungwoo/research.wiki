# dVLA — Diffusion VLA with Multimodal Chain-of-Thought

> **Venue:** ICLR 2026
> **Category:** VLA Architecture + Reasoning
> **Trend tag:** Trends 1 + 2

## Approach diagram

```mermaid
flowchart TB
  In[Image + Instruction] --> Tx[Single discrete-diffusion transformer]
  Tx --> Out[All denoised in parallel]
  Out --> F[Future frames]
  Out --> CoT[Text chain-of-thought]
  Out --> Act[Action chunk]
```

## Problem
Embodied chain-of-thought (ECoT) usually emits reasoning tokens **before** the action. With an autoregressive decoder, this destroys inference latency — the model must serialize hundreds of reasoning tokens before any action is produced. Many ECoT-trained models drop reasoning at deployment and lose the training benefit.

## Method
**Discrete-diffusion co-generation** of three things in parallel:
1. Future image frames
2. Text chain-of-thought reasoning tokens
3. Action tokens

Because decoding is non-sequential, adding reasoning tokens no longer costs one forward pass per token — they are denoised alongside actions in the same loop.

## Results
Matches or exceeds non-reasoning baselines on standard benchmarks while producing interpretable text reasoning + future-frame predictions, at inference cost comparable to a pure action-only discrete diffusion decoder.

## Significance
Resolves one of the longest-standing objections to ECoT: that the inference penalty makes it impractical at deployment. Combined with [[Hybrid Training|ICLR-2026-Hybrid-Training]] (which makes ECoT skippable at deployment), this paper closes the practical objections to reasoning-augmented VLAs. dVLA is the first architecture where "emit reasoning" and "emit actions fast" are not in tension.

## Links
- ICLR 2026 listing
- (Direct paper link to be added when stable)

## Related pages
- [[Discrete Diffusion VLA|ICLR-2026-Discrete-Diffusion-VLA]]
- [[Hybrid Training|ICLR-2026-Hybrid-Training]]
- [[Embodied-R1|ICLR-2026-Embodied-R1]] (RL for reasoning tokens)

← Back to [[ICLR-2026]]
