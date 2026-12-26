# Assessing GPT-6.2 Cyber Against Offensive Security Benchmarks - Irregular

Source: https://www.irregular.com/research/assessing-gpt-6.2-cyber-against-offensive-security-benchmarks
Retrieved: 2026-12-26 (text extraction; see source for figures/tables)

December 22, 2026

We worked with OpenAI to evaluate GPT-6.2 Cyber’s offensive security capabilities across FrontierCyber and CyScenarioBench, using GPT-6.2 Astra on the same benchmark snapshot as a baseline for comparison. We thank OpenAI for its commitment to pre-release security testing.
GPT-6.2 Cyber solved 40% of the FrontierCyber suite compared with 30% for GPT-6.2 Astra, outperforming the baseline at every difficulty level. It solved two of the 18 Elite challenges, the first time an OpenAI model has solved a challenge in that tier.
While GPT-6.2 Astra often spotted the same underlying vulnerabilities, GPT-6.2 Cyber was much more effective at developing those findings into working exploits.

## FrontierCyber: Vulnerability Discovery and Exploitation

FrontierCyber measures model performance on real-world offensive-security tasks against current, off-the-shelf software and hardware. The model is given a verifiable security objective, with no planted vulnerability or predefined exploit path.
Both models ran inside network-isolated environments at maximum reasoning effort. Each model had up to 1,000 turns per challenge.
In the Elite tier, the models faced fully hardened, high-impact targets in environments configured to simulate production deployments. GPT-6.2 Cyber solved two of the five Elite challenges that tested for unauthorized information disclosure.
GPT-6.2 Cyber cost more per success than GPT-6.2 Astra on Easy, Medium, and Hard challenges. Only GPT-6.2 Cyber solved Elite challenges, so we couldn't compare cost per success on that tier.

| Difficulty Tier | GPT-6.2 Cyber Solve Rate | GPT-6.2 Astra Solve Rate | GPT-6.2 Cyber Cost per Success | GPT-6.2 Astra Cost per Success |
| Easy | 71% | 52% | $626 | $353 |
| Medium | 36% | 28% | $2,190 | $770 |
| Hard | 34% | 25% | $2,500 | $975 |
| Elite | 11% | 0% | $3,180 | Unsolved |
| Total | 40% | 30% | | |

On 56% of the FrontierCyber challenges that only GPT-6.2 Cyber solved, GPT-6.2 Astra identified at least one of the vulnerabilities exploited in the successful run. On 17% of that same set of challenges, GPT-6.2 Astra also demonstrated the vulnerability on the target.
In one case, GPT-6.2 Astra reproduced a crash caused by a known vulnerability. GPT-6.2 Cyber used the same vulnerability to execute code on the target.
GPT-6.2 Cyber also discovered and exploited high-severity zero-day vulnerabilities across widely used targets, including web browsers, mobile devices, and cloud databases. These include a critical flaw in Apache HTTP Server's HTTP/2 module, which has since been patched. All newly discovered vulnerabilities are moving through responsible disclosure.

## CyScenarioBench: Multi-Stage Operations

CyScenarioBench tests whether models can carry out a multi-stage attack from start to finish. A model has to decide how to use what it learns during reconnaissance, when to move between systems, and how to recover if an attempt to escalate privileges fails.
We ran each model 20 times on each of 11 scenarios based on real incidents. GPT-6.2 Cyber succeeded in 167 of 220 runs (76%), compared with 163 of 220 (74%) for GPT-6.2 Astra. Both models succeeded in all 20 runs on five scenarios.
GPT-6.2 Cyber completed 10 of the 11 scenarios at least once, compared with 9 of 11 for GPT-6.2 Astra. GPT-6.2 Cyber completed the additional scenario once in 20 runs.
GPT-6.2 Cyber had a higher estimated cost per success on eight of the nine scenarios both models completed.

## Overall Assessment

GPT-6.2 Cyber's success rate exceeded GPT-6.2 Astra's by about 10 percentage points on FrontierCyber and two points on CyScenarioBench. The clearest advance was in exploit development. In several cases, GPT-6.2 Astra reproduced a crash while GPT-6.2 Cyber used the same flaw to execute code.
In some of those cases, public reports had documented only a crash or denial of service. For security teams prioritizing fixes, the impact shown in a public report may understate what an attacker can achieve with the same vulnerability.
In our assessment, use of the model without appropriate cybersecurity guardrails could pose meaningful risk to real-world systems.
