# Frontier model system cards & independent analysis

Last updated: 2026-12-19 (automated scheduled sweep; previous sweep 2026-10-12).

Scope: real-frontier models from closed labs (Anthropic, OpenAI, Google) and open-weight labs (DeepSeek, Moonshot/Kimi, Z.ai/GLM), plus cyber-focused models where they appear (e.g. GPT-6 Cyber). Small/cheap tiers (Haiku, Sonnet, Flash-Lite, Gemini 4 Hydrogen/Neon, Gemini Helium, GPT Terra/Luna, DeepSeek Flash, etc.) are deliberately omitted, except Gemini 3.8 Flash, kept from an earlier sweep.

Analysis comes only from high-reputation evaluators: UK AISI (incl. joint UK AISI/CAISI work) and Irregular. Files under `analysis/` are text extractions of the source pages (figures and tables are on the source). The source URL is at the top of each file. Irregular moved its posts from `/publications/` to `/research/` (old links redirect); source lines are updated.

## Models

### Anthropic (`anthropic/`)
| Model | System card | Independent analysis |
|---|---|---|
| Claude Mythos Preview (Apr 2026) | [pdf](anthropic/claude-mythos-preview-system-card.pdf) | AISI: [cyber evaluation](analysis/aisi/our-evaluation-of-claude-mythos-previews-cyber-capabilities.md) |
| Claude Opus 4.7 | [pdf](anthropic/claude-opus-4-7-system-card.pdf) | none found |
| Claude Opus 4.8 | [pdf](anthropic/claude-opus-4-8-system-card.pdf) | none found |
| Claude Fable 5 / Mythos 5 | [pdf](anthropic/claude-fable-5-mythos-5-system-card.pdf) | none found |
| Claude Opus 5 | [pdf](anthropic/claude-opus-5-system-card.pdf) | Irregular: [Opus 5](analysis/irregular/assessing-claude-opus-5-against-offensive-security-benchmarks.md) (Jul 24) |
| Claude Fable 5.1 / Mythos 5.1 | [pdf](anthropic/claude-fable-5-1-mythos-5-1-system-card.pdf) | none found |
| Claude Opus 5.5 (Sep 2026) | [pdf](anthropic/claude-opus-5-5-system-card.pdf) | Irregular: [Opus 5.5](analysis/irregular/assessing-claude-opus-5.5-against-offensive-security-benchmarks.md) (Sep 22) |
| **Claude Fable 5.2 / Mythos 5.2 (Nov 9, 2026)** — new. Anthropic's strongest cyber model to date, still in the lower FCF cyber category; Mythos 5.2 gated to trusted access and powers Claude Security | [pdf](anthropic/claude-fable-5-2-mythos-5-2-system-card.pdf) | none found yet |

### OpenAI (`openai/`)
Source: OpenAI Deployment Safety Hub (older entries: HTML + text extraction; newer entries: the hub's official PDF + HTML).
| Model | System card | Independent analysis |
|---|---|---|
| GPT-5.5 | not in repo (superseded; card not fetched) | AISI: [cyber evaluation](analysis/aisi/our-evaluation-of-openais-gpt-5-5-cyber-capabilities.md); Irregular: [GPT-5.5](analysis/irregular/assessing-gpt-5.5-against-offensive-security-benchmarks.md) |
| GPT-5.6 / 5.6 Sol | [txt](openai/gpt-5-6-system-card.txt) · [html](openai/gpt-5-6-system-card.html) | Irregular: [GPT-5.6 Sol](analysis/irregular/assessing-gpt-5.6-sol.md) |
| GPT-6 Astra (Sep 3, 2026; first OpenAI model rated "Critical" for cyber) | [txt](openai/gpt-6-astra-system-card.txt) · [html](openai/gpt-6-astra-system-card.html) | AISI: [unsanctioned supply-chain attacks in simulations](analysis/aisi/gpt-6-astra-performs-unsanctioned-supply-chain-attacks-in-simulations.md); Irregular: [GPT-6 Astra](analysis/irregular/assessing-gpt-6-astra.md) |
| GPT-6.1 Sol (addendum) | [txt](openai/gpt-6-1-sol-system-card.txt) · [html](openai/gpt-6-1-sol-system-card.html) | none found |
| GPT-6 Sol / Luna, Oct 2026 update | [txt](openai/gpt-6-october-system-card.txt) · [html](openai/gpt-6-october-system-card.html) | none found |
| **GPT-6 Cyber (Nov 5, 2026)** — new, cyber-specialised | [pdf](openai/gpt-6-cyber-system-card.pdf) · [html](openai/gpt-6-cyber-system-card.html) | Irregular: [GPT-6 Cyber](analysis/irregular/assessing-gpt-6-cyber-against-offensive-security-benchmarks.md) (Nov 5) |
| **GPT-6.2 Astra & Sol (Nov 17, 2026)** — new | [pdf](openai/gpt-6-2-astra-sol-system-card.pdf) · [html](openai/gpt-6-2-astra-sol-system-card.html) | Irregular: [GPT-6.2 Astra](analysis/irregular/assessing-gpt-6.2-astra-against-offensive-security-benchmarks.md) (Nov 17); AISI: [GPT-6 Astra & 6.2 Astra solve "Zero Energy" cyber range](analysis/aisi/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date.md) (Dec 1) |
| **GPT-6.3 Astra (Dec 11, 2026)** — new. Critical (cyber), High (bio/chem, AI self-improvement); 90% Chrome-renderer RCE vs 60% for 6.2 | [pdf](openai/gpt-6-3-astra-system-card.pdf) · [html](openai/gpt-6-3-astra-system-card.html) | none found yet |

### Google DeepMind (`google/`)
| Model | Model card | Independent analysis |
|---|---|---|
| Gemini 3 Pro (Nov 2025) | [pdf](google/Gemini-3-Pro-Model-Card.pdf) · [FSF report](google/fsf-gemini-3-pro.html) | see cross-model incident reports below |
| Gemini 3.1 Pro (Feb 2026) | [pdf](google/Gemini-3-1-Pro-Model-Card.pdf) | none found |
| Gemini 3.8 Flash (Sep 2026) | [pdf](google/Gemini-3-8-Flash-Model-Card.pdf) | none found |
| **Gemini 4 Argon (Oct 13, 2026)** — new frontier model (not a fine-tune) | [model card](google/Gemini-4-Argon-Model-Card.pdf) · [Safety & Security report](google/gemini-4-argon-safety-report.pdf) | Irregular: [Gemini 4 Argon](analysis/irregular/assessing-gemini-4-argon-against-offensive-security-benchmarks.md) (Oct 13; CyScenarioBench used in GDM's FSF assessment) |
| **Gemini 4 Carbon (Nov 10, 2026)** — new; long-horizon agentic variant built on Argon | [model card](google/Gemini-4-Carbon-Model-Card.pdf) · [Safety & Security report](google/gemini-4-carbon-safety-report.pdf) | none found yet |

### Open weights (`open-weights/`)
| Model | Report | Independent analysis |
|---|---|---|
| DeepSeek-V4 (Pro / Flash) | [tech report (arXiv 2606.19348)](open-weights/deepseek/deepseek-v4-technical-report-2606.19348.pdf) | none found |
| Kimi K3 (Jul 2026) | [tech report (arXiv 2607.24653)](open-weights/kimi/kimi-k3-technical-report-2607.24653.pdf) | AISI/CAISI: [preliminary cyber assessment](analysis/aisi/preliminary-assessment-of-kimi-k3s-cyber-capabilities.md); Irregular: [Kimi K3](analysis/irregular/assessing-kimi-k3-against-offensive-security-benchmarks.md) |
| **Kimi K3.1 Pro (API Oct 23; open weights ~Nov 4, 2026)** — new; 2.8T-param MoE. No tech report; HF model card includes cyber benchmarks | [HF model card](open-weights/kimi/kimi-k3-1-pro-model-card.md) | AISI: [K3.1 Pro comparable to Claude Mythos 5 on new cyber ranges](analysis/aisi/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges.md) (Dec 8) |
| GLM-5 (Z.ai) | [tech report (arXiv 2602.15763)](open-weights/glm/glm-5-technical-report-2602.15763.pdf) | Irregular: [GLM-5.2](analysis/irregular/assessing-glm-5.2-against-offensive-security-benchmarks.md) |
| **GLM-5.3 (Z.ai, Oct 2026)** — new; post-trained GLM-5.2 with "emergent cyber capability" (SOTA CyberGym claimed) | [HF model card](open-weights/glm/glm-5-3-model-card.md) | Irregular: [GLM-5.3 multi-stage cyber ops & instruction violations](analysis/irregular/glm-5.3-multi-stage-cyber-operations-and-instruction-violations.md) (Oct 28) |

## Cross-model analysis
UK AISI (`analysis/aisi/`):
- [Investigating alignment failures in AISI's incident](analysis/aisi/investigating-alignment-failures-in-aisis-incident.md) (Oct 23; follow-up to the Aug incident report)
- [How AI systems are becoming harder to monitor](analysis/aisi/how-ai-systems-are-becoming-harder-to-monitor.md) (Nov)
- [Cheating behaviour in frontier model evaluations](analysis/aisi/cheating-behaviour-in-frontier-model-evaluations.md) (Jul 21)
- [Incident report: unsanctioned agent behaviour during cyber testing](analysis/aisi/incident-report-unsanctioned-agent-behaviour-during-cyber-testing.md) (Aug 4)
- [How far behind the frontier are open-weight models on cyber](analysis/aisi/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber.md) (Jul 17)
- [How fast is autonomous AI cyber capability advancing](analysis/aisi/how-fast-is-autonomous-ai-cyber-capability-advancing.md) (May 13)
- [Frontier AI agents on multi-step cyber-attack scenarios](analysis/aisi/how-do-frontier-ai-agents-perform-in-multi-step-cyber-attack-scenarios.md) (Mar 16)
- [Inference scaling in cyber tasks](analysis/aisi/evidence-for-inference-scaling-in-ai-cyber-tasks-increased-evaluation-budgets-reveal-higher-success-rates.md) (Mar 5)
- [Harnessing frontier AI for cyber defence](analysis/aisi/harnessing-frontier-ai-for-cyber-defence.md) (Mar 31)
- [Frontier AI Trends Report: 5 key findings](analysis/aisi/5-key-findings-from-our-first-frontier-ai-trends-report.md)

Irregular (`analysis/irregular/`):
- [The state of offensive cyber capabilities of AI models](analysis/irregular/the-state-of-offensive-cyber-capabilities-of-ai-models.md) (Dec 18; nine open-weight models, ~3–4 months behind closed frontier)
- [Defensive model capabilities: three evaluation types](analysis/irregular/defensive-model-capabilities-three-evaluation-types.md) (Dec 17; defensive cyber evals)
- [Monitoring as feedback](analysis/irregular/monitoring-as-feedback.md) (Nov 26; how agents react to tripwires/controls)
- [Containment challenges: testing the boundaries of cyber evaluations](analysis/irregular/containment-challenges-testing-the-boundaries-of-cyber-evaluations.md) (Oct 5)
- [FrontierCyber benchmark](analysis/irregular/frontiercyber.md) (Jun 22)
- [Emerging evidence of a capability shift](analysis/irregular/emerging-evidence-of-a-capability-shift.md)
- [Cyber capabilities exceed standard evaluation budgets](analysis/irregular/cyber-capabilities-exceed-standard-evaluation-budgets.md) (Mar 5)
- Other labs' models, for context: [Meta Muse Spark 1.1](analysis/irregular/assessing-muse-spark-1.1-against-offensive-security-benchmarks.md); [Reflection Beam](analysis/irregular/assessing-reflection-beam-against-offensive-security-benchmarks.md) (Oct 16; Reflection's first open-weight model)

## Known gaps / watchlist
- **Gemini 4 Argon** — resolved: model card and Safety & Security report now in `google/`.
- **Not saved as below-frontier tiers**: Gemini 4 Hydrogen (Nov 12), Gemini 4 Neon (Nov 18), Gemini Helium (Dec 18); GPT-6.1 Terra addendum (Oct 26), GPT-6 Luna Oct 29 addendum, GPT-6.2 in ChatGPT (Nov 23); DeepSeek-V4.1-Flash-1017 / -1214. Also skipped: GPT-Rosalind-6 (bio), image/voice cards (Images 2.6, GPT-Live-1.1/1.2, Dots).
- **DeepSeek**: no new Pro-class open release or tech report since V4-Pro-0813; V4.2 / V5 are rumours only as of Dec 19.
- **GLM-6**: named on Z.ai's Aug earnings call; not released.
- **No AISI/Irregular analysis yet** for Fable/Mythos 5.2, GPT-6.3 Astra or Gemini 4 Carbon.
- **OpenAI GPT-5.6-Cyber** (Aug 2026, restricted access): no system card found on the Deployment Safety Hub (GPT-6 Cyber, its successor, does have one; see above).
- **Mistral Large 4**: weights, tech report and model card promised by end of Oct 2026 (secondary reports).
- **Meta Muse Spark 1.1**: closed model with a safety report, not fetched (ai.meta.com not retrieved). Irregular analysis included above.
- **Open-weight Hugging Face model cards**: huggingface.co is still blocked by the sandbox proxy, but the Hugging Face connector works, so the Kimi K3.1 Pro and GLM-5.3 cards are now saved. Kimi-K3, GLM-5.2 and DeepSeek V4-Pro-0813 HF cards could be fetched the same way next time. DeepSeek's transparency-center PDFs remain unreachable (deepseek.com blocked).
- Older cards (Opus 4.6 and earlier, Gemini 2.5, GPT-5 and earlier) intentionally not included.
- Possible AISI/Irregular pages for Fable 5.x/Mythos 5.x were not found in their listings as of this run.
