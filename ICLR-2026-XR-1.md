# XR-1 — Unified Vision-Motion Codes (UVMC) for Cross-Embodiment VLA

> **Venue:** ICLR 2026
> **Category:** VLA Architecture — Cross-Embodiment
> **Trend tag:** Trend 4

## Approach diagram

```mermaid
flowchart LR
  V[Visual dynamics] --> Vbr[Vision branch VQ-VAE]
  M[Motion trajectory] --> Mbr[Motion branch VQ-VAE]
  Vbr --> CB((SHARED codebook<br/>UVMC))
  Mbr --> CB
  CB --> Lat[Common embodiment-free latent]
  Lat --> Df[Decode for Franka]
  Lat --> Du[Decode for UR5]
  Lat --> Dh[Decode for hand]
```

## Problem
Vision and motion are typically learned as **separate** modalities in VLAs — a vision encoder for pixels, an action head for motor output. This separation wastes the strong correlation between visual dynamics and the motions that caused them — a correlation that is **embodiment-independent**.

## Method
**Unified Vision-Motion Codes (UVMC):** a dual-branch VQ-VAE with a **shared codebook** pretrains on paired (visual dynamics, motion trajectory) data. The shared codebook forces the two branches into a **common latent space**. Any downstream embodiment decodes from this latent into its own action space, so the backbone reasons in an embodiment-agnostic representation.

## Results
Transfer to new embodiments with far less data than naive approaches — the heavy lifting happens in the shared latent.

## Significance
The strongest version of the "learn in a common embodiment-free latent" idea in 2026. The shared codebook is a commitment: it forces vision and motion to negotiate a joint vocabulary, and the **quality** of that vocabulary determines downstream cross-embodiment transfer.

## Links
- ICLR 2026 listing

## Related pages
- [[X-VLA|ICLR-2026-X-VLA]]
- [[HiMoE-VLA|ICLR-2026-HiMoE-VLA]]

← Back to [[ICLR-2026]]
