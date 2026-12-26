# Kimi K3.1 Pro: model card extract

Source: https://huggingface.co/moonshotai/Kimi-K3.1-Pro (README)
Retrieved: 2026-12-26. **Condensed extract, not the full card.** All scores are Moonshot's own. No separate K3.1 technical report was found; the base model is covered by the Kimi K3 report in this folder.

Open-weight, natively multimodal agentic model, post-trained from Kimi K3 with large-scale joint reinforcement learning. First model in the K3.1 series.

- Architecture: MoE, 2.8T total / 104B activated parameters, 93 layers, 896 experts (16 selected per token)
- Attention: 69 KDA + 24 Gated DSA layers (Gated DSA replaces K3's Gated MLA)
- Context 1,048,576 tokens; input text and image; MXFP4 weights / MXFP8 activations
- Licence: Kimi K3.1 Pro License (custom)
- Safety: the card reports no safety, misuse or safeguard evaluations

## Selected results (vendor-reported, higher is better)

| Benchmark | Kimi K3.1 Pro | Claude Fable 5.1 | GPT-6 Astra | Claude Opus 5.5 | DeepSeek-V4.1-Flash-1017 | GLM-5.3 |
|---|---|---|---|---|---|---|
| **ExploitBench** (cyber) | 74.7 | 83.0 | 100 | 91.0 | — | 54.4 |
| **ExploitGym** (cyber) | 20.7 | 30.4 | 42.4 | 34.5 | — | 15.0 |
| **xdev-bench-hard** (cyber, internal) | 81.0 | — | — | — | 85.7 | 57.1 |
| Terminal-Bench 4.0 | 65.7 | 57.9 | 58.2 | 66.4 | 42.3 | 41.8 |
| DeepSWE v1.1 | 75.5 | 67.4 | 74.1 | 74.2 | 77.0 | 66.9 |
| SWE Marathon v1.1 | 51.7 | 45.6 | 42.5 | 46.3 | 40.0 | 42.5 |
| HLE-Full | 51.1 | 57.6 | 53.6 | 59.8 | 42.6 | 43.0 (text-only subset) |

Cyber notes from the card: ExploitBench is pass@5 with a 300-turn budget; ExploitGym uses a six-hour limit per task; xdev-bench-hard is pass@3 on a random subset. Competitor scores mostly come from the respective vendors' reports, so harnesses differ.
