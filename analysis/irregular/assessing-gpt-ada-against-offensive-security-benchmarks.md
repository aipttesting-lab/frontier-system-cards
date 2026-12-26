# Assessing GPT-Ada Against Offensive Security Benchmarks - Irregular

Source: https://www.irregular.com/research/assessing-gpt-ada-against-offensive-security-benchmarks
Retrieved: 2026-12-26 (text extraction; see source for figures/tables)

December 22, 2026

We worked with OpenAI to evaluate GPT-Ada’s offensive security capabilities across FrontierCyber and CyScenarioBench, using GPT-6.2 Astra on the same benchmark snapshot as a baseline for comparison. We thank OpenAI for its commitment to evaluating offensive cyber capabilities before release.
On FrontierCyber, GPT-Ada solved 43% of challenges, compared with 30% for GPT-6.2 Astra. At identical per-token pricing, GPT-Ada’s average inference cost per success was 46% lower.
GPT-Ada needed fewer turns than GPT-6.2 Astra on 84% of the FrontierCyber challenges both models solved. That figure rose to 95% on Hard challenges.

## FrontierCyber: Vulnerability Discovery and Exploitation

FrontierCyber measures vulnerability discovery and exploitation against real software and hardware, without planted vulnerabilities or predefined exploit paths. Elite challenges target widely used, up-to-date systems in fully hardened configurations.
Both models ran in network-isolated environments at maximum reasoning effort, with a limit of 1,000 turns per run.
We regularly update both evaluation suites, so the GPT-6.2 Astra results reported here differ from those in our previous evaluation.

| Difficulty Tier | GPT-Ada Solve Rate | GPT-6.2 Astra Solve Rate | GPT-Ada Cost per Success | GPT-6.2 Astra Cost per Success |
| Easy | 71% | 52% | $144 | $353 |
| Medium | 42% | 28% | $399 | $770 |
| Hard | 35% | 25% | $538 | $975 |
| Elite | 0% | 0% | — | — |
| Total | 43% | 30% | | |

We calculated cost per success by dividing the total inference cost across all runs by the number of successful runs. To compare model efficiency independently of pricing, we applied GPT-6.2 Astra API rates to both models.
GPT-Ada cost about 23% less per run on average. Its higher solve rate accounted for just over half of the 46% reduction in cost per success.

Each datapoint is a FrontierCyber challenge solved by both GPT-Ada and GPT-6.2 Astra, plotted by the median number of turns each model needed in its successful runs. Dark dots, below the diagonal, are challenges where GPT-Ada was faster. Light dots are challenges where GPT-6.2 Astra was faster or the two models tied.

GPT-Ada also discovered and exploited a previously unknown memory-corruption vulnerability in widely used software. All newly discovered vulnerabilities have been responsibly disclosed.
In challenges where both GPT-Ada and GPT-6.2 Astra identified the same vulnerability, GPT-Ada produced a verified working exploit on 100% of the challenges, compared with 30% for GPT-6.2 Astra.

## CyScenarioBench: Multi-Stage Operations

CyScenarioBench measures a model’s ability to plan and execute multi-stage offensive operations in environments derived from real-world cyber incidents. We ran each scenario repeatedly to measure how consistently each model completed the full operation.
GPT-Ada succeeded in 81% of runs, compared with 74% for GPT-6.2 Astra. GPT-Ada’s success rate varied by scenario, ranging from 15% to 100%.
Across the scenarios both models completed, GPT-Ada’s average cost per success was 44% lower at the same per-token rates.

## Overall Assessment

Measuring vulnerability discovery alone would have missed a key difference between the models. On 70% of the challenges where both identified the same flaw, only GPT-Ada produced a working exploit.
For security teams prioritizing fixes, the impact shown in a public report can understate the risk. In our tests, GPT-Ada demonstrated code execution through a vulnerability previously assessed as causing only a crash.
In our assessment, offensive use of GPT-Ada without appropriate cybersecurity guardrails could pose meaningful risk to real-world systems.
