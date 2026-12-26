# DeepSeek-V4.1-Flash-1214: model card extract

Source: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (README)
Retrieved: 2026-12-26. **Condensed extract, not the full card.** Scores are DeepSeek's own.

Upgraded release of DeepSeek-V4.1-Flash and V4.1-Flash-1017. DeepSeek says it is on par with open models several times its size but "still trails leading proprietary models". MIT licence, 1M-token context. The architecture is covered by the V4.1-Flash technical report in this folder. The card contains no safety, misuse or cyber evaluations.

| Benchmark | V4.1-Flash-1214 | V4.1-Flash-1017 | Minimax M4 | Kimi K3.1 Pro | GPT 6.2 Sol | Claude Opus 5.5 |
|---|---|---|---|---|---|---|
| Terminal-Bench 4.1 | 61.1 | 39.2 | 56.6 | 68.2 | 61.5 | 66.4 |
| Terminal-Bench Science 0.1 | 46.5 | 11.3 | 42.9 | 38.1 | 67.1 | 63.3 |
| SWE-sweep | 13.1 | 4.9 | 3.9 | 2.9 | 11.6 | 10.1 |
| OSWorld V2.1 | 83.3* | 74.9* | 80.0 | 79.6 | 75.5* | 87.2* |
| THU-ResearchMath (private) | 65.7 | 42.7 | 44.3 | 53.9 | 86.2 | 81.3 |

\* Official offline subset (82 tasks); unmarked scores come from the respective vendors' reports, so they are not directly comparable.
