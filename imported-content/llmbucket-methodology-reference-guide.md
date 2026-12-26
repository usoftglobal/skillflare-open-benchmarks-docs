---
description: "Compare true out-of-pocket LLM API token prices, multi-model gateways, image/video/audio AIGC APIs, and cloud GPU hourly costs after top-up fees and caching."
---

# LLMBucket Methodology & Reference Guide

LLMBucket tracks real effective pricing across frontier LLM providers, cloud inference endpoints, multi-model API routers, and AIGC media APIs (image, video, voice). Developers and AI teams can benchmark input/output token rates, prompt caching discounts, batch API savings, payment top-up spreads, and self-hosted GPU VRAM cost curves to pick the lowest-cost verified route for production workloads.

## Key Scope & Highlights

- Verified LLM API token pricing across direct providers, clouds, and gateways
- Image, video, and audio AIGC API generation cost benchmarks
- Prompt caching, batch tier, and payment top-up fee effective-rate calculators
- Cloud GPU rental and VRAM self-hosting break-even calculators

## Methodology & FAQ Topics

- Methodology: how LLMBucket normalizes effective out-of-pocket cost (published rate card + payment top-up spread, prompt-cache and batch discounts) across direct labs, cloud endpoints and multi-model gateways
- Data dictionary: aigc_catalog (updated 2026-12-06) — Image (GPT Image, Imagen 4, FLUX, Grok, Seedream), Video (Veo 3.1, Sora 2, Runway Gen-4.5, Kling, Hailuo, Wan, Seedance, HeyGen) and Audio (ElevenLabs, OpenAI TTS/Whisper, Cartesia, Kokoro, Suno) modalities, each with pricing model and billing unit
- Data dictionary: gpu_meta (updated 2026-11-27) — VRAM, memory bandwidth, FP8/BF16 throughput and cloud $/hr bands, e.g. NVIDIA B200 SXM 192GB $4.5–8.9/hr, H200 SXM 141GB $2.8–4.8/hr, H100 SXM 80GB $1.9–3.5/hr, AMD MI300X 192GB
- FAQ: why effective cost differs from the headline per-token price once top-up spreads and caching are applied, and when renting a GPU beats paying per token
- Outbound canonical link: https://llmbucket.com/ (summary + deep link only, no dataset dump)

## Data Sources & Attribution

- **Intended audience**: AI engineers, LLM application developers, indie hackers, and FinOps teams

---

*Explore the live interactive calculator & full verified dataset on [LLMBucket](https://llmbucket.com).*
