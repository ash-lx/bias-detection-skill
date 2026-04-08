# LLM Patterns

Use this file when the target is model behavior, prompt behavior, evaluator behavior, or review workflow behavior.

## Common LLM Failure Modes

## The Model Inherits The User's Opening Frame

- Likely primary:
  - `Framing Effect`
- Common overlap:
  - `Anchoring`
- Guardrail:
  - do not force a bias label if the model is simply following the prompt and no contradictory evidence is being neglected
- Look for:
  - first message shapes the whole answer
  - later evidence does not reset the path
- Best intervention:
  - require a reframing pass before final answer

## The Model Generates Support But Ignores Contradiction

- Likely primary:
  - `Confirmation Bias`
- Common overlap:
  - `Anchoring`
  - `Framing Effect`
- Guardrail:
  - if the contradiction was only missed once, this may be weak retrieval or weak summarization rather than a bias pattern
- Look for:
  - contradictory notes are missing from the synthesis
  - later evidence is present in the context but absent from the answer
- Best intervention:
  - force a disconfirming retrieval or contradiction check

## Confident Style Causes Reviewers To Trust Weak Content

- Likely primary:
  - `Overconfidence Effect`
- Common overlap:
  - `Illusion of Validity`
- Look for:
  - polished answer, thin evidence
  - fluency standing in for truth
- Best intervention:
  - separate answer style from evidence evaluation
  - require uncertainty and citation checks

## One Vivid Example Dominates The Model's Judgment

- Likely primary:
  - `Availability Heuristic`
- Common overlap:
  - `Anecdotal Fallacy`
  - `Base Rate Fallacy`
- Best intervention:
  - reference-class prompt
  - denominator and prevalence checks

## The Model Keeps The Original Number Even After Contradiction

- Likely primary:
  - `Anchoring`
- Common overlap:
  - `Conservatism Bias`
- Best intervention:
  - force a fresh estimate after the contradictory evidence is read

## The Evaluator Rewards Coherence More Than Correctness

- Likely primary:
  - `Illusion of Validity`
- Common overlap:
  - `Overconfidence Effect`
- Best intervention:
  - blind evidence review
  - out-of-sample or contradiction-focused evaluation

## LLM Output Style

When writing the answer for model behavior:

- name the failure mode in plain English first
- then map it to the bias label
- recommend a prompt, evaluation, or review fix
