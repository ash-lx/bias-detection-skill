# Detection Framework

## Goal

Map a piece of text to the smallest set of biases that best explains the reasoning failure.

The point is not to show taxonomy knowledge. The point is to help someone make a better decision.

## Ranking Order

Use this order:

1. Mechanism fit
2. Direct evidence in the text
3. Distinction from nearby alternatives
4. Countermeasure usefulness
5. Taxonomy precision

## Reject Rules

- Reject a bias if it survives only because of shared vocabulary.
- Reject a bias if you cannot quote or paraphrase a real evidence phrase from the text.
- Reject a bias if its countermeasure feels unrelated to the situation.
- Reject a bias if a nearby alternative explains the pattern more directly.
- Prefer 2 strong calls over 6 weak ones.

## Bias Or Not?

Not every failure mode should be labeled as a cognitive bias.

Before assigning a bias, ask:

- Is this actually a decision distortion, or just weak execution?
- Is the issue better explained by prompt inheritance, missing retrieval, summarization loss, or poor evaluation hygiene?
- Would the bias label help the user act better, or just sound clever?

If the answer is no, say so plainly.

## Tie-Break Rules

If several candidates overlap, prefer the one that best answers this question:

`What is the decision process actually doing wrong?`

Examples:
- If the main failure is that an early number still dominates, prefer `Anchoring`.
- If the main failure is that contradiction is ignored, prefer `Confirmation Bias`.
- If the main failure is that a vivid story beats prevalence, prefer `Availability Heuristic` or `Base Rate Fallacy`.
- If the main failure is that prior investment is driving continuation, prefer `Sunk Cost Fallacy`.
- If the main failure is that polished certainty outruns evidence, prefer `Overconfidence Effect` or `Illusion of Validity`.

## Overlap Handling

Some texts naturally contain more than one bias.

Good overlap:
- `Sunk Cost Fallacy` + `Effort Justification`
- `Anchoring` + `Overconfidence Effect`
- `Availability Heuristic` + `Base Rate Fallacy`
- `Confirmation Bias` + `Framing Effect`

When you keep both:
- explain the difference
- say which one is primary

## Confidence Guide

- `High`: clear mechanism match plus direct evidence in the text
- `Medium`: strong fit but one nearby bias also overlaps
- `Low`: weak signal, ambiguous text, or too little evidence

## PM-Friendly Output

Default style:

- `Likely bias`: one line
- `Why it fits`: one line
- `Evidence`: quote or paraphrase the trigger
- `Why not X`: one line
- `Countermeasure`: one practical next step

## LLM-Friendly Output

When the target is model behavior:

- say whether the issue is primarily prompt inheritance, evidence neglect, salience overweighting, or confidence inflation
- then map that failure to the bias label
- recommend an evaluation or prompt change, not just a conceptual fix
