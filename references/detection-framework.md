# Detection Framework

## Goal

Map a piece of text to the smallest set of biases that best explains the reasoning failure.

## Ranking Order

1. Mechanism fit
2. Direct evidence in the text
3. Countermeasure usefulness
4. Taxonomy precision

## Reject Rules

- Reject hits that survive only on shared vocabulary.
- Reject a bias if you cannot point to a real evidence phrase in the text.
- Reject a bias if its countermeasure feels unrelated to the situation.
- Prefer 2 strong calls over 6 weak ones.

## Common Product And LLM Patterns

- Prior investment becomes the reason to continue:
  - `Sunk Cost Fallacy`
  - `Effort Justification`

- First number, first estimate, or first frame keeps steering the decision:
  - `Anchoring`
  - `Framing Effect`

- Confident tone is doing more work than actual evidence:
  - `Overconfidence Effect`
  - `Illusion of Validity`

- Contradictory evidence is ignored while supporting evidence is amplified:
  - `Confirmation Bias`

- One vivid incident or anecdote stands in for real prevalence:
  - `Availability Heuristic`
  - `Base Rate Fallacy`
  - `Anecdotal Fallacy`

## Confidence Guide

- `High`: clear mechanism match plus a direct evidence quote
- `Medium`: strong fit but one nearby bias also overlaps
- `Low`: weak signal, partial fit, or very short text

## PM-Friendly Default

When in doubt, answer like this:

- `Likely bias`: one line
- `Why it fits`: one line
- `Evidence`: quote or paraphrase the triggering phrase
- `Countermeasure`: one practical next step
