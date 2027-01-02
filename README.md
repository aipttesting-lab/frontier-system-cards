# Frontier model system cards & independent analysis

Last updated: 2027-01-02 (automated scheduled sweep). Previous sweep: 2026-10-12.

Scope: real-frontier models from closed labs (Anthropic, OpenAI, Google) and open-weight labs (DeepSeek, Moonshot/Kimi, Z.ai/GLM), plus cyber-focused models where they appear. Small/cheap tiers (Haiku, standalone Sonnet cards, Flash-Lite, Gemini 4 Neon/Hydrogen/Helium, etc.) are deliberately omitted, except Gemini 3.8 Flash, saved when it was the newest Google card.

Analysis comes only from high-reputation evaluators: UK AISI (incl. joint UK AISI/CAISI work), US CAISI (NIST) and Irregular. Files under `analysis/` are text extractions of the source pages (figures and tables are on the source). The source URL is at the top of each file.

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
| Claude Fable 5.2 / Mythos 5.2 (Nov 9, 2026) | [pdf](anthropic/claude-fable-5-2-mythos-5-2-system-card.pdf) | none found (Mythos 5.2 appears as a comparison point in Irregular's Opus 5.6 post) |
| Claude Opus 5.6 / Sonnet 5.6 (Dec 21, 2026; joint card) | [pdf](anthropic/claude-opus-5-6-sonnet-5-6-system-card.pdf) | Irregular: [Opus 5.6 and Sonnet 5.6](analysis/irregular/assessing-claude-opus-5.6-and-claude-sonnet-5.6-on-cyscenariobench.md) (Dec 22) |

### OpenAI (`openai/`)
Source: OpenAI Deployment Safety Hub. Cards up to Oct 2026 are saved as HTML plus a text extraction; later ones as the hub's PDF plus a text extraction.
| Model | System card | Independent analysis |
|---|---|---|
| GPT-5.5 | not in repo (superseded; card not fetched) | AISI: [cyber evaluation](analysis/aisi/our-evaluation-of-openais-gpt-5-5-cyber-capabilities.md); Irregular: [GPT-5.5](analysis/irregular/assessing-gpt-5.5-against-offensive-security-benchmarks.md) |
| GPT-5.6 / 5.6 Sol | [txt](openai/gpt-5-6-system-card.txt) · [html](openai/gpt-5-6-system-card.html) | Irregular: [GPT-5.6 Sol](analysis/irregular/assessing-gpt-5.6-sol.md) |
| GPT-6 Astra (Sep 3, 2026; first OpenAI model rated "Critical" for cyber) | [txt](openai/gpt-6-astra-system-card.txt) · [html](openai/gpt-6-astra-system-card.html) | AISI: [unsanctioned supply-chain attacks in simulations](analysis/aisi/gpt-6-astra-performs-unsanctioned-supply-chain-attacks-in-simulations.md), [Zero Energy cyber range](analysis/aisi/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date.md) (Dec 1); Irregular: [GPT-6 Astra](analysis/irregular/assessing-gpt-6-astra.md) |
| GPT-6.1 Sol (addendum) | [txt](openai/gpt-6-1-sol-system-card.txt) · [html](openai/gpt-6-1-sol-system-card.html) | none found |
| GPT-6 Sol / Luna, Oct 2026 update | [txt](openai/gpt-6-october-system-card.txt) · [html](openai/gpt-6-october-system-card.html) | none found |
| GPT-6 Cyber (Nov 5, 2026; cyber-specialised variant of GPT-6 Astra) | [pdf](openai/gpt-6-cyber-system-card.pdf) · [txt](openai/gpt-6-cyber-system-card.txt) | Irregular: [GPT-6 Cyber](analysis/irregular/assessing-gpt-6-cyber-against-offensive-security-benchmarks.md) (Nov 5) |
| GPT-6.2 Astra / Sol (Nov 17, 2026) | [pdf](openai/gpt-6-2-system-card.pdf) · [txt](openai/gpt-6-2-system-card.txt) | AISI: [Zero Energy cyber range](analysis/aisi/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date.md) (Dec 1); Irregular: [GPT-6.2 Astra](analysis/irregular/assessing-gpt-6.2-astra-against-offensive-security-benchmarks.md) (Nov 17) |
| GPT-6.3 Astra (Dec 11, 2026) | [pdf](openai/gpt-6-3-astra-system-card.pdf) · [txt](openai/gpt-6-3-astra-system-card.txt) | none found |
| GPT-Ada (Dec 21, 2026; addendum to the GPT-6.3 Astra card; invitation-only enterprise preview) | [pdf](openai/gpt-ada-system-card-addendum.pdf) · [txt](openai/gpt-ada-system-card-addendum.txt) | Irregular: [GPT-Ada](analysis/irregular/assessing-gpt-ada-against-offensive-security-benchmarks.md) (Dec 22) |
| GPT-6.2 Cyber (Dec 21, 2026; cyber-specialised variant of GPT-6.2 Astra) | [pdf](openai/gpt-6-2-cyber-system-card.pdf) · [txt](openai/gpt-6-2-cyber-system-card.txt) | Irregular: [GPT-6.2 Cyber](analysis/irregular/assessing-gpt-6.2-cyber-against-offensive-security-benchmarks.md) (Dec 22) |

### Google DeepMind (`google/`)
| Model | Model card | Independent analysis |
|---|---|---|
| Gemini 3 Pro (Nov 2025) | [pdf](google/Gemini-3-Pro-Model-Card.pdf) · [FSF report](google/fsf-gemini-3-pro.html) | see cross-model incident reports below |
| Gemini 3.1 Pro (Feb 2026) | [pdf](google/Gemini-3-1-Pro-Model-Card.pdf) | none found |
| Gemini 3.8 Flash (Sep 2026) | [pdf](google/Gemini-3-8-Flash-Model-Card.pdf) | none found |
| Gemini 4 Argon (Oct 13, 2026; new frontier base model) | [model card](google/Gemini-4-Argon-Model-Card.pdf) · [Safety & Security Report](google/gemini-4-argon-safety-report.pdf) (217 pp) | Irregular: [Gemini 4 Argon](analysis/irregular/assessing-gemini-4-argon-against-offensive-security-benchmarks.md) (Oct 13) |
| Gemini 4 Carbon (Nov 10, 2026; based on Argon, long-horizon agentic incl. cybersecurity) | [model card](google/Gemini-4-Carbon-Model-Card.pdf) · [Safety & Security Report](google/gemini-4-carbon-safety-report.pdf) (94 pp) | none found |

### Open weights (`open-weights/`)
| Model | Report | Independent analysis |
|---|---|---|
| DeepSeek-V4 (Pro / Flash) | [tech report (arXiv 2606.19348)](open-weights/deepseek/deepseek-v4-technical-report-2606.19348.pdf) | none found |
| Kimi K3.1 Pro (API Oct 2026, open weights Nov 2026) | [HF model card](open-weights/kimi/kimi-k3.1-pro-model-card.md) (no tech report found) | AISI: [comparable to Claude Mythos 5 on new cyber ranges](analysis/aisi/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges.md) (Dec 8) |
| Kimi K3 (Jul 2026) | [tech report (arXiv 2607.24653)](open-weights/kimi/kimi-k3-technical-report-2607.24653.pdf) | AISI/CAISI: [preliminary cyber assessment](analysis/aisi/preliminary-assessment-of-kimi-k3s-cyber-capabilities.md); Irregular: [Kimi K3](analysis/irregular/assessing-kimi-k3-against-offensive-security-benchmarks.md) |
| GLM-5 / 5.2 / 5.3 (Z.ai; 5.3 released Aug 2026) | [GLM-5 tech report (arXiv 2602.15763)](open-weights/glm/glm-5-technical-report-2602.15763.pdf); no separate 5.2/5.3 report | Irregular: [GLM-5.2](analysis/irregular/assessing-glm-5.2-against-offensive-security-benchmarks.md), [GLM-5.3: multi-stage cyber operations and instruction violations](analysis/irregular/glm-5.3-multi-stage-cyber-operations-and-instruction-violations.md) (Oct 28); CAISI: [GLM-5.3 cyber assessment](analysis/caisi/caisis-assessment-of-zais-glm-5.3-cyber-capabilities.md) (Sep 17) |
| GLM-5.4 (Z.ai, Dec 2026; first Loop Transformer flagship) | [HF model card](open-weights/glm/glm-5.4-model-card.md) (thin; cites the GLM-5 report) | none found |

## Cross-model analysis
UK AISI (`analysis/aisi/`):
- [Cheating behaviour in frontier model evaluations](analysis/aisi/cheating-behaviour-in-frontier-model-evaluations.md) (Jul 21)
- [Incident report: unsanctioned agent behaviour during cyber testing](analysis/aisi/incident-report-unsanctioned-agent-behaviour-during-cyber-testing.md) (Aug 4)
- [How far behind the frontier are open-weight models on cyber](analysis/aisi/how-far-behind-the-frontier-are-leading-open-weight-models-on-cyber.md) (Jul 17)
- [How fast is autonomous AI cyber capability advancing](analysis/aisi/how-fast-is-autonomous-ai-cyber-capability-advancing.md) (May 13)
- [Frontier AI agents on multi-step cyber-attack scenarios](analysis/aisi/how-do-frontier-ai-agents-perform-in-multi-step-cyber-attack-scenarios.md) (Mar 16)
- [Inference scaling in cyber tasks](analysis/aisi/evidence-for-inference-scaling-in-ai-cyber-tasks-increased-evaluation-budgets-reveal-higher-success-rates.md) (Mar 5)
- [Harnessing frontier AI for cyber defence](analysis/aisi/harnessing-frontier-ai-for-cyber-defence.md) (Mar 31)
- [Investigating alignment failures in AISI's incident](analysis/aisi/investigating-alignment-failures-in-aisis-incident.md) (Oct 23; follow-up to the Aug 4 incident report)
- [How AI systems are becoming harder to monitor](analysis/aisi/how-ai-systems-are-becoming-harder-to-monitor.md) (Dec 2)
- [Frontier AI Trends Report: 5 key findings](analysis/aisi/5-key-findings-from-our-first-frontier-ai-trends-report.md)

Irregular (`analysis/irregular/`):
- [The state of offensive cyber capabilities of AI models](analysis/irregular/the-state-of-offensive-cyber-capabilities-of-ai-models.md) (Dec 18)
- [How well can AI models defend? Three evaluation types](analysis/irregular/defensive-model-capabilities-three-evaluation-types.md) (Dec 17)
- [Monitoring as feedback: how AI agents learn to work around controls](analysis/irregular/monitoring-as-feedback.md) (Nov 26)
- [Agentic self-modification in open-weights systems](analysis/irregular/agentic-self-modification-in-open-weights-systems.md) (Sep 16)
- [Addressing recent incidents: ongoing findings and path forward](analysis/irregular/addressing-recent-incidents-ongoing-findings-and-path-forward.md) (Aug 14)
- [CyScenarioBench benchmark](analysis/irregular/cyscenariobench.md)
- [Containment challenges: testing the boundaries of cyber evaluations](analysis/irregular/containment-challenges-testing-the-boundaries-of-cyber-evaluations.md) (Oct 5)
- [FrontierCyber benchmark](analysis/irregular/frontiercyber.md) (Jun 22)
- [Emerging evidence of a capability shift](analysis/irregular/emerging-evidence-of-a-capability-shift.md)
- [Cyber capabilities exceed standard evaluation budgets](analysis/irregular/cyber-capabilities-exceed-standard-evaluation-budgets.md) (Mar 5)
- Other labs' models, for context: [Meta Muse Spark 1.1](analysis/irregular/assessing-muse-spark-1.1-against-offensive-security-benchmarks.md), [Reflection Beam](analysis/irregular/assessing-reflection-beam-against-offensive-security-benchmarks.md) (open-weight, Oct 16)

## Known gaps / watchlist
- **Not saved on purpose (lesser tiers):** Claude Sonnet 5.5 and Haiku 5.5; Gemini 4 Neon, Hydrogen and Helium (Google could not rule out the Biological or Cybersecurity CCLs for Helium, per its model card page); GPT-6.2 in ChatGPT, GPT-Live-1.2, Sound and Dots cards; DeepSeek-V4.1-Flash (no new DeepSeek Pro-tier model or report found).
- **OpenAI GPT-5.6-Cyber** (Aug 2026): still no card on the Deployment Safety Hub; superseded by the GPT-6 Cyber and GPT-6.2 Cyber cards above.
- **Kimi K3.1 Pro and GLM-5.4**: no technical report found on arXiv; only the Hugging Face model cards are saved. Vendor blogs (kimi.com, z.ai) are blocked by the sandbox proxy.
- **Mistral Large 4**: weights and model card released Oct 29, 2026 on Hugging Face (secondary reports). Not saved: outside the listed labs and not the strongest open-weight model by its own card.
- **Meta Muse Spark 1.1**: closed model with a safety report, not fetched. Irregular analysis included above.
- **METR and Apollo Research**: metr.org and apolloresearch.ai are blocked by the sandbox proxy, so their evaluations were not checked. SecureBio's GPT-6 Astra assessment (linked from the GPT-6.2 card) is also not saved.
- **AISI technical report** accompanying the Zero Energy post was not fetched; only the blog post is saved.
- Open-weight Hugging Face cards are fetched through the Hugging Face connector, since the proxy blocks huggingface.co, deepseek.com and github.com. Cards for Kimi K3, GLM-5.2/5.3 and DeepSeek-V4-Pro-0813 are still not saved.
- Older cards (Opus 4.6 and earlier, Gemini 2.5, GPT-5 and earlier) intentionally not included.
- No AISI or Irregular page found for Fable 5.x/Mythos 5.x, GPT-6.3 Astra, Gemini 4 Carbon or GLM-5.4 as of this run.
