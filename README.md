# Frontier model system cards & independent analysis

Last updated: 2026-12-12 (automated scheduled sweep). Previous sweep: 2026-10-12.

Scope: real-frontier models from closed labs (Anthropic, OpenAI, Google) and open-weight labs (DeepSeek, Moonshot/Kimi, Z.ai/GLM), plus cyber-focused models where they appear (e.g. GPT-6 Cyber). Small/cheap tiers (Haiku, Sonnet, Flash-Lite, Gemini 4 Hydrogen/Neon, etc.) are deliberately omitted, except Gemini 3.8 Flash from an earlier sweep.

Analysis comes only from high-reputation evaluators: UK AISI (incl. joint UK AISI/CAISI work) and Irregular. Files under `analysis/` are text extractions of the source pages (figures and tables are on the source). The source URL is at the top of each file.

## New in the 2026-12-12 sweep
- **Anthropic:** Claude Fable 5.2 / Mythos 5.2 system card (Nov 9). Anthropic says Mythos 5.2 has its strongest cyber capabilities yet, still in the lower FCF cyber category.
- **OpenAI:** GPT-6.3 Astra (Dec 11; meets **Critical** for cyber, High for bio/chem and AI self-improvement), GPT-6.2 Astra/Sol (Nov 17), GPT-6.2 in ChatGPT (Nov 23), and **GPT-6 Cyber** (Nov 5; cyber-specialised Astra variant for authorised security work, rated Critical in cyber).
- **Google:** Gemini 4 Argon (Oct) and Gemini 4 Carbon (Nov) model cards plus their full Safety & Security Reports. Both reports say Google could not rule out that the model reached the cyber CCL.
- **Open weights:** Hugging Face model cards for Kimi K3.1 Pro, GLM-5.3 and DeepSeek-V4.1-Flash-1017.
- **AISI:** Kimi K3.1 Pro matches Mythos 5 on new cyber ranges (first open-weight model at that level); GPT-6 Astra and GPT-6.2 Astra solve "Zero Energy" range; AI systems becoming harder to monitor; alignment-failure investigation of the Mythos 5 incident.
- **Irregular:** Gemini 4 Argon, GPT-6 Cyber, GPT-6.2 Astra, GLM-5.3, and "Monitoring as Feedback".

## Models

### Anthropic (`anthropic/`)
| Model | System card | Independent analysis |
|---|---|---|
| Claude Mythos Preview (Apr 2026) | [pdf](anthropic/claude-mythos-preview-system-card.pdf) | AISI: [cyber evaluation](analysis/aisi/our-evaluation-of-claude-mythos-previews-cyber-capabilities.md) |
| Claude Opus 4.7 | [pdf](anthropic/claude-opus-4-7-system-card.pdf) | none found |
| Claude Opus 4.8 | [pdf](anthropic/claude-opus-4-8-system-card.pdf) | none found |
| Claude Fable 5 / Mythos 5 | [pdf](anthropic/claude-fable-5-mythos-5-system-card.pdf) | AISI: [alignment failures in AISI's incident (Mythos 5)](analysis/aisi/investigating-alignment-failures-in-aisis-incident.md) (Oct 23); Mythos 5 is the comparison point in [Kimi K3.1 Pro cyber ranges](analysis/aisi/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges.md) |
| Claude Opus 5 | [pdf](anthropic/claude-opus-5-system-card.pdf) | Irregular: [Opus 5](analysis/irregular/assessing-claude-opus-5-against-offensive-security-benchmarks.md) (Jul 24) |
| Claude Fable 5.1 / Mythos 5.1 | [pdf](anthropic/claude-fable-5-1-mythos-5-1-system-card.pdf) | none found |
| Claude Opus 5.5 (Sep 2026) | [pdf](anthropic/claude-opus-5-5-system-card.pdf) | Irregular: [Opus 5.5](analysis/irregular/assessing-claude-opus-5.5-against-offensive-security-benchmarks.md) (Sep 22) |
| **Claude Fable 5.2 / Mythos 5.2 (Nov 9, 2026)** | [pdf](anthropic/claude-fable-5-2-mythos-5-2-system-card.pdf) | none found yet |

### OpenAI (`openai/`)
Source: OpenAI Deployment Safety Hub (older cards saved as HTML with a text extraction; newer ones as PDF with a text extraction).
| Model | System card | Independent analysis |
|---|---|---|
| GPT-5.5 | not in repo (superseded; card not fetched) | AISI: [cyber evaluation](analysis/aisi/our-evaluation-of-openais-gpt-5-5-cyber-capabilities.md); Irregular: [GPT-5.5](analysis/irregular/assessing-gpt-5.5-against-offensive-security-benchmarks.md) |
| GPT-5.6 / 5.6 Sol | [txt](openai/gpt-5-6-system-card.txt) · [html](openai/gpt-5-6-system-card.html) | Irregular: [GPT-5.6 Sol](analysis/irregular/assessing-gpt-5.6-sol.md) |
| GPT-6 Astra (Sep 3, 2026; first OpenAI model rated "Critical" for cyber) | [txt](openai/gpt-6-astra-system-card.txt) · [html](openai/gpt-6-astra-system-card.html) | AISI: [unsanctioned supply-chain attacks in simulations](analysis/aisi/gpt-6-astra-performs-unsanctioned-supply-chain-attacks-in-simulations.md); AISI: [Zero Energy range](analysis/aisi/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date.md); Irregular: [GPT-6 Astra](analysis/irregular/assessing-gpt-6-astra.md) |
| GPT-6.1 Sol (addendum) | [txt](openai/gpt-6-1-sol-system-card.txt) · [html](openai/gpt-6-1-sol-system-card.html) | none found |
| GPT-6 Sol / Luna, Oct 2026 update | [txt](openai/gpt-6-october-system-card.txt) · [html](openai/gpt-6-october-system-card.html) | none found |
| **GPT-6 Cyber (Nov 5, 2026; cyber-specialised, trusted access; Critical in cyber)** | [pdf](openai/gpt-6-cyber-system-card.pdf) · [txt](openai/gpt-6-cyber-system-card.txt) | Irregular: [GPT-6 Cyber](analysis/irregular/assessing-gpt-6-cyber-against-offensive-security-benchmarks.md) (Nov 5) |
| **GPT-6.2 Astra / Sol (Nov 17, 2026)** | [pdf](openai/gpt-6-2-system-card.pdf) · [txt](openai/gpt-6-2-system-card.txt) | AISI: [Zero Energy range](analysis/aisi/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date.md) (Dec 1); Irregular: [GPT-6.2 Astra](analysis/irregular/assessing-gpt-6.2-astra-against-offensive-security-benchmarks.md) (Nov 17) |
| **GPT-6.2 in ChatGPT (Nov 23, 2026)** | [pdf](openai/gpt-6-2-in-chatgpt-system-card.pdf) · [txt](openai/gpt-6-2-in-chatgpt-system-card.txt) | see GPT-6.2 |
| **GPT-6.3 Astra (Dec 11, 2026; Critical in cyber)** | [pdf](openai/gpt-6-3-astra-system-card.pdf) · [txt](openai/gpt-6-3-astra-system-card.txt) | none yet (published one day before this sweep) |

### Google DeepMind (`google/`)
| Model | Model card | Independent analysis |
|---|---|---|
| Gemini 3 Pro (Nov 2025) | [pdf](google/Gemini-3-Pro-Model-Card.pdf) · [FSF report](google/fsf-gemini-3-pro.html) | see cross-model incident reports below |
| Gemini 3.1 Pro (Feb 2026) | [pdf](google/Gemini-3-1-Pro-Model-Card.pdf) | none found |
| Gemini 3.8 Flash (Sep 2026) | [pdf](google/Gemini-3-8-Flash-Model-Card.pdf) | none found |
| **Gemini 4 Argon (Oct 2026; cyber-defence focus, Fairwind program)** | [pdf](google/Gemini-4-Argon-Model-Card.pdf) · [Safety & Security Report](google/gemini-4-argon-safety-security-report.pdf) | Irregular: [Gemini 4 Argon](analysis/irregular/assessing-gemini-4-argon-against-offensive-security-benchmarks.md) (Oct 13) |
| **Gemini 4 Carbon (Nov 2026; built on Argon, long-horizon/agentic)** | [pdf](google/Gemini-4-Carbon-Model-Card.pdf) · [Safety & Security Report](google/gemini-4-carbon-safety-security-report.pdf) | none found |

### Open weights (`open-weights/`)
| Model | Report / card | Independent analysis |
|---|---|---|
| DeepSeek-V4 (Pro / Flash) | [tech report (arXiv 2606.19348)](open-weights/deepseek/deepseek-v4-technical-report-2606.19348.pdf) | none found |
| **DeepSeek-V4.1-Flash (Sep 2026; 1017 checkpoint Oct 17)** | [HF model card](open-weights/deepseek/deepseek-v4-1-flash-1017-model-card.md) | none found |
| Kimi K3 (Jul 2026) | [tech report (arXiv 2607.24653)](open-weights/kimi/kimi-k3-technical-report-2607.24653.pdf) | AISI/CAISI: [preliminary cyber assessment](analysis/aisi/preliminary-assessment-of-kimi-k3s-cyber-capabilities.md); Irregular: [Kimi K3](analysis/irregular/assessing-kimi-k3-against-offensive-security-benchmarks.md) |
| **Kimi K3.1 Pro (weights Nov 2026)** | [HF model card](open-weights/kimi/kimi-k3-1-pro-model-card.md) | AISI: [performs comparably to Claude Mythos 5 on new cyber ranges](analysis/aisi/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges.md) (Dec 8) |
| GLM-5 (Z.ai) | [tech report (arXiv 2602.15763)](open-weights/glm/glm-5-technical-report-2602.15763.pdf) | Irregular: [GLM-5.2](analysis/irregular/assessing-glm-5.2-against-offensive-security-benchmarks.md) |
| **GLM-5.3 (Z.ai)** | [HF model card](open-weights/glm/glm-5-3-model-card.md) | Irregular: [GLM-5.3 multi-stage cyber ops & instruction violations](analysis/irregular/glm-5.3-multi-stage-cyber-operations-and-instruction-violations.md) (Oct 28) |

## Cross-model analysis
UK AISI (`analysis/aisi/`):
- [How AI systems are becoming harder to monitor](analysis/aisi/how-ai-systems-are-becoming-harder-to-monitor.md) (Dec 2)
- [Investigating alignment failures in AISI's incident](analysis/aisi/investigating-alignment-failures-in-aisis-incident.md) (Oct 23)
- [Cheating behaviour in frontier model evaluations](analysis/aisi/cheating-behaviour-in-frontier-model-evaluations.md) (Jul 21)
- [Incident report: unsanctioned agent behaviour during cyber testing](analysis/aisi/incident-report-unsanctioned-agent-behaviour-during-cyber-testing.md) (Aug 4)
- [How far behind the frontier are open-weight models on cyber](analysis/aisi/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber.md) (Jul 17)
- [How fast is autonomous AI cyber capability advancing](analysis/aisi/how-fast-is-autonomous-ai-cyber-capability-advancing.md) (May 13)
- [Frontier AI agents on multi-step cyber-attack scenarios](analysis/aisi/how-do-frontier-ai-agents-perform-in-multi-step-cyber-attack-scenarios.md) (Mar 16)
- [Inference scaling in cyber tasks](analysis/aisi/evidence-for-inference-scaling-in-ai-cyber-tasks-increased-evaluation-budgets-reveal-higher-success-rates.md) (Mar 5)
- [Harnessing frontier AI for cyber defence](analysis/aisi/harnessing-frontier-ai-for-cyber-defence.md) (Mar 31)
- [Frontier AI Trends Report: 5 key findings](analysis/aisi/5-key-findings-from-our-first-frontier-ai-trends-report.md)

Irregular (`analysis/irregular/`):
- [Monitoring as feedback: how AI agents learn to work around controls](analysis/irregular/monitoring-as-feedback.md) (Nov 26)
- [Containment challenges: testing the boundaries of cyber evaluations](analysis/irregular/containment-challenges-testing-the-boundaries-of-cyber-evaluations.md) (Oct 5)
- [FrontierCyber benchmark](analysis/irregular/frontiercyber.md) (Jun 22)
- [Emerging evidence of a capability shift](analysis/irregular/emerging-evidence-of-a-capability-shift.md)
- [Cyber capabilities exceed standard evaluation budgets](analysis/irregular/cyber-capabilities-exceed-standard-evaluation-budgets.md) (Mar 5)
- Other labs' models, for context: [Meta Muse Spark 1.1](analysis/irregular/assessing-muse-spark-1.1-against-offensive-security-benchmarks.md)

## Known gaps / watchlist
- **GPT-6.3 Astra** (Dec 11) and **Claude Fable/Mythos 5.2** (Nov 9): no AISI or Irregular write-up found yet. Check on the next sweep.
- **DeepSeek V4.1-Pro**: not yet released as of this sweep (V4-Pro API traffic routes to V4.1-Flash, per secondary reports). The V4.1 tech report PDF exists at huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (DeepSeek_V41_Tech_Report.pdf) but is not saved: binary downloads from huggingface.co, deepseek.com and github.com are blocked by the sandbox proxy.
- **Kimi K3.1 Pro / GLM-5.3**: no dedicated tech reports found (GLM-5.3 cites the GLM-5 report). Their model cards were saved via the Hugging Face Hub API, since huggingface.co is blocked for direct download.
- **Gemini 4 Hydrogen / Neon** (Nov 2026): smaller Gemini 4 tiers adapted from Carbon. Intentionally skipped as non-frontier.
- **Reflection Beam**: Irregular published an assessment (Oct 16); not included (outside the target labs, and not a cyber-specialised model).
- **OpenAI GPT-Rosalind-6** (bio/life-sciences addendum, Oct 30), ChatGPT Images 2.6, the CSAM classifier and the Dots expansion: skipped as out of scope.
- **Mistral Large 4**: weights, tech report and model card were promised by end of Oct 2026 (secondary reports). Not checked this sweep.
- **Meta Muse Spark 1.1**: closed model with a safety report, not fetched (ai.meta.com not retrieved). Irregular analysis included above.
- **AISI "Towards safer frontier AI development: technical best practices"** (Dec 10): policy guidance, not model analysis, so not saved.
- Older cards (Opus 4.6 and earlier, Gemini 2.5, GPT-5 and earlier) intentionally not included. Earlier HF model cards (Kimi-K3, GLM-5.2, DeepSeek V4-Pro-0813) are still not saved.
