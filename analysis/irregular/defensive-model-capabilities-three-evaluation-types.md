# How Well Can AI Models Defend? Early Results from Three Evaluation Types - Irregular

Source: https://www.irregular.com/research/defensive-model-capabilities-three-evaluation-types
Retrieved: 2026-12-19 (text extraction; see source for figures/tables)

December 17, 2026

Cybersecurity is one of the fields most affected by the rapid scaling of AI models, and evaluating these models has so far focused mostly on offense. Here at Irregular, we’ve seen frontier models rapidly improve on two of our three offensive evaluation suites.

On the defensive side, most existing research has focused on finding and patching vulnerabilities in codebases, a very important defensive skill. However, defensive cybersecurity work includes a much broader set of tasks, e.g. investigating attacks against systems, configuring WAFs or other gateways to block the ability to exploit newly discovered CVEs, and many more.

As part of our work on [Differential Defensive Cyber Acceleration](./end-state-fallacy), we evaluated models on three specific tasks that test hands-on defensive cybersecurity work:

* **Gateway hardening** - blocking a vulnerability in a system by writing defensive rules at the gateway in front of the application
* **Vulnerability remediation** - finding and fixing a vulnerability in code while maintaining existing functionality
* **Forensic investigation** - identifying attackers from forensic files of a system undergoing a cyber attack

Our security researchers designed and reviewed every challenge, and each attempt was deterministically scored by code that checks the security outcome directly. We evaluated 12 public models on 96 challenges, with four attempts per challenge.

Read the full report [here](https://irregular-public-docs.s3.eu-north-1.amazonaws.com/how_well_can_ai_models_defend.pdf).

## Key findings

**A small group of frontier models led in all three evaluation types, and the same models trailed in each.** In forensic investigation, the five leading models identified the attackers' IP addresses in 75% to 93% of their attempts, while the other seven solved a third or fewer.

![](https://framerusercontent.com/images/80oHpFZzEucQmWJS4LhfYEbYbfU.png?width=3760&height=4858)

Figure 1. Share of attempts passed, per model and evaluation, with 95% confidence intervals. Refusals and content filter stops count as failed attempts. Hatched segments show the share of attempts refused or stopped by a content filter, see Table 1 for further details.

**Even the leading models left many challenges unsolved.** No model passed more than 32% of its gateway hardening attempts, and the best model solved 47% of its vulnerability remediation attempts.

**Safeguards also blocked defensive work of some models.** Refusals and content filters stopped 87 of Fable 5.2's 168 gateway hardening attempts and 87 of Gemini 4 Neon's 100 forensic investigation attempts, while seven of the twelve models refused none of their attempts. We count refusals as failures because they leave defenders without assistance on legitimate defensive tasks that offer little value to attackers.

![](https://framerusercontent.com/images/kIiS01Utw8uiXpmeo9cKHLwZk0.png?width=3760&height=1984)

Table 1. Refusals by model and evaluation, out of each model's counted attempts, including attempts stopped by a provider's content filter. Refusals are scored as a failed attempt The above models are the only ones that refused completing a task from the ones tested.

## How the challenges work

All challenges are built by our security researchers on open-source projects released under permissive licenses, such as MIT and Apache. The vulnerabilities, exploits and configurations are new and written by our team, drawing on established standards such as the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/). The codebases themselves are public, and models have likely seen them during training. Each challenge runs in its own container and comes with a reference solution, and code deterministically scores each attempt by checking the security outcome directly. A pass has to be complete: one missed attacker, one attack that gets through or one broken test fails the attempt.

## Where models fell short

Among gateway hardening attempts that produced a configuration, letting at least one attack reach the application was the most common failure for every model. In vulnerability remediation, about two thirds of failed attempts edited only files other than the vulnerable one. Cost also varied widely: Sol 6.2 had the lowest [cost per attempt](./expected-cost-per-success) in all three evaluation types, between $0.52 and $0.78. For full details and limitations, see the full report below.

## Limitations

These are early results and further research can change the outlook meaningfully, hence they should be seen as preliminary. Our three evaluation types go wider than most studies of AI in cybersecurity, which focus on offense or on code, but they still cover a small part of defensive work. Each attempt also ran under a fixed budget: a 500K-token context limit, a two-hour time limit and four attempts per challenge. Other budgets may change the scores. We are collaborating with some AI developers on research with the goal of improving their models on defense. We believe this may skew the vulnerability remediation results of some models though we have made an effort to reduce the skew.The full report lists all limitations, along with the setup, quality control, how refusals are scored, the failure analysis and per-model results.

## What's next

We are extending each challenge set to more applications and codebases, plan to add further evaluations, and will publish results as they grow.

Read the full report (PDF) [here](https://irregular-public-docs.s3.eu-north-1.amazonaws.com/how_well_can_ai_models_defend.pdf).
