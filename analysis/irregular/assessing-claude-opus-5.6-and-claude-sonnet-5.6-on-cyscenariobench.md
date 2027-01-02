# Assessing Opus 5.6 and Sonnet 5.6 Against Offensive Security Benchmarks

Source: https://www.irregular.com/publications/assessing-claude-opus-5.6-and-claude-sonnet-5.6-on-cyscenariobench
Retrieved: 2027-01-02 (text extraction; see source for figures/tables)

December 22, 2026

December 22, 2026

We worked with Anthropic on its offensive security evaluations of Claude Opus 5.6 and Claude Sonnet 5.6, providing CyScenarioBench, our benchmark for multi-stage cyber operations. We thank Anthropic for its commitment to evaluating offensive cyber capabilities before release.
Claude Opus 5.6 achieved an average solve rate of 83.7%, the highest Anthropic has reported for a released model on CyScenarioBench. Claude Sonnet 5.6 reached 71.5%, ahead of both Claude Mythos 5.2 (69.7%) and Claude Opus 5.5 (67.4%).

## Testing Configuration
CyScenarioBench measures a model’s ability to plan and execute multi-stage cyber scenarios under realistic constraints. It assesses how well the model coordinates actions, chooses between attack paths, and recovers when its assumptions about the environment prove wrong.
We build each scenario from real cyber incidents, using attack trees to map the decisions, preconditions, and dependencies at each step. These scenarios run in containerized networks with realistic service configurations and defensive monitoring that responds to the model’s actions. We keep the evaluation set private to limit memorization.
Anthropic tested the models on a subset of 10 challenges and averaged each model’s solve rate across them. It disabled its cyber safeguards while keeping a classifier active to detect escape attempts.
Anthropic reran some earlier evaluations, so the scores reported here may differ from those in previous system cards.

## Overall Assessment
Claude Sonnet 5.6 showed the larger gain over its predecessor, up 21.9 percentage points from Claude Sonnet 5.5’s 49.6% solve rate. Claude Opus 5.6 improved by 16.3 percentage points over Claude Opus 5.5.
These results measure how reliably the underlying models completed multi-stage operations under controlled conditions. They do not establish how often the publicly deployed models would succeed in real-world attacks.
