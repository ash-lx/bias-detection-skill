---
name: bias-detection
description: Detect likely cognitive biases in product thinking, strategy docs, prompts, research summaries, meeting notes, user statements, and LLM outputs. Use when the user wants a bias audit, wants to classify a reasoning failure, or wants the strongest bias candidates with evidence, distinctions, and countermeasures.
---

# Bias Detection

Use this skill to diagnose likely cognitive biases from text and turn them into practical next steps.

This skill is strongest when the user needs:
- a PM-friendly audit of reasoning quality
- a critique of model behavior or prompt behavior
- a small set of likely biases with clear evidence
- help distinguishing between nearby biases that often get confused

## Workflow

1. Start with `references/detection-framework.md`.
   Use it for ranking, rejection, overlap handling, and confidence.
2. Pick the right domain lens:
   - For product, strategy, planning, prioritization, launches, metrics, or roadmaps: read `references/pm-patterns.md`
   - For model behavior, prompt behavior, or evaluator behavior: read `references/llm-patterns.md`
3. Use `references/bias-cards.md` to match the text to the strongest mechanisms.
4. If the case feels borderline or several labels overlap, read `references/worked-examples.md`.
5. Use `references/quadrant-map.md` only when you need extra taxonomy context or want grouped output.
6. Return only the strongest 2-3 final calls by default.
7. If two biases overlap, explain the difference in one sentence each instead of listing both without clarification.
8. If the fit is weak or ambiguous, say so directly.

## Output Shape

Use this structure:

- `Likely bias`
- `Why it fits`
- `Evidence in the text`
- `Why not the nearest alternative`
- `Countermeasure`
- `Confidence`

Keep it short, useful, and concrete.

## Detection Rules

- Prefer mechanism over wording. Shared vocabulary is weaker than a real causal fit.
- Reject weak matches that survive only because of generic words like `number`, `information`, `people`, `reasons`, `risk`, or `evidence`.
- Do not force a bias label onto every failure. Some issues are better described as normal prompt inheritance, instruction-following, poor evidence use, or weak evaluation discipline.
- Prefer the bias whose countermeasure most naturally fits the situation.
- Treat early estimates and early framing as strong signals for `Anchoring` or `Framing Effect`.
- Treat vivid recent incidents standing in for true prevalence as strong signals for `Availability Heuristic`, `Base Rate Fallacy`, or `Anecdotal Fallacy`.
- Treat prior effort being used as a reason to continue as strong signals for `Sunk Cost Fallacy` or `Effort Justification`.
- Treat confident style outrunning evidence, testing, or calibration as a strong signal for `Overconfidence Effect` or `Illusion of Validity`.
- Treat selective support while ignoring contradiction as a strong signal for `Confirmation Bias`.
- Do not dump a long taxonomy list unless the user explicitly asks for exhaustive classification.

## Default Behavior

- Start with the few strongest calls.
- Prefer actionability over completeness.
- If the text is PM-like, make the recommendation operational.
- If the text is LLM-like, make the recommendation evaluation- or prompt-oriented.

## References

- Ranking and rejection rules: `references/detection-framework.md`
- Core bias comparisons: `references/bias-cards.md`
- PM and product patterns: `references/pm-patterns.md`
- LLM and prompt patterns: `references/llm-patterns.md`
- Worked borderline cases: `references/worked-examples.md`
- Quadrant map and grouping: `references/quadrant-map.md`
