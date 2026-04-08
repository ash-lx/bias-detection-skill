---
name: bias-detection
description: Detect likely cognitive biases in product thinking, prompts, research summaries, planning docs, meeting notes, user statements, and LLM outputs. Use when the user wants a bias audit, wants to classify reasoning failures, or wants likely bias candidates with evidence and countermeasures.
---

# Bias Detection

Use this skill to diagnose likely cognitive biases from text and turn them into practical next steps.

## Workflow

1. Read `references/detection-framework.md` for the ranking and reject rules.
2. Use `references/bias-cards.md` to match the text to the strongest mechanisms.
3. Return only the strongest 2-3 biases by default.
4. Collapse overlaps when two labels describe the same underlying failure.
5. If the fit is ambiguous, say that directly instead of forcing a confident classification.

## Output Shape

- `Likely bias`
- `Why it fits`
- `Evidence in the text`
- `Countermeasure`
- `Confidence`

Keep it short, decision-focused, and useful to a PM or operator.

## Detection Rules

- Prefer mechanism over wording. The causal pattern matters more than shared vocabulary.
- Reject weak matches that only survive because of generic words like `number`, `information`, `people`, `reasons`, or `risk`.
- Treat early framing and first estimates as strong signals for `Anchoring` or `Framing Effect`.
- Treat vivid recent incidents standing in for actual prevalence as strong signals for `Availability Heuristic`.
- Treat prior effort being used as a reason to continue as strong signals for `Sunk Cost Fallacy` or `Effort Justification`.
- Treat confidence outrunning evidence, testing, or calibration as a strong signal for `Overconfidence Effect`.
- Treat selective support while ignoring contradiction as a strong signal for `Confirmation Bias`.
- Do not dump a long list unless the user explicitly asks for exhaustive classification.

## Default Behavior

- Start with the few strongest calls.
- If two biases overlap, explain the difference in one sentence each.
- Prefer actionability over taxonomy completeness.

## References

- Ranking and reject rules: `references/detection-framework.md`
- Bias patterns and countermeasures: `references/bias-cards.md`
