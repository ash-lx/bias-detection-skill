# Worked Examples

Use these when the right label is not obvious.

## 1. Sunk Cost Fallacy vs Effort Justification

Text:
`We already spent 3 months on this, so we should ship it.`

- Better primary call: `Sunk Cost Fallacy`
- Why: the past investment is being used as the reason to continue
- Possible overlap: `Effort Justification`
- Keep both only if the text also implies that the work feels more valuable because it was hard

## 2. Anchoring vs Confirmation Bias

Text:
`The first estimate was 15%, and we still think that is the right number.`

- Better primary call: `Anchoring`
- Why: the early estimate is still controlling judgment
- Add `Confirmation Bias` only if the text also shows active filtering of contradiction

## 3. Availability Heuristic vs Base Rate Fallacy vs Anecdotal Fallacy

Text:
`Everyone keeps talking about the last failed launch, and no one has checked updated base rates.`

- Strongest pair:
  - `Availability Heuristic`
  - `Base Rate Fallacy`
- Why:
  - the last incident is vivid and repeated
  - prevalence data is missing
- Add `Anecdotal Fallacy` only as a weaker overlap when one story is visibly outweighing the broader evidence

## 4. Overconfidence Effect vs Illusion of Validity

Text:
`The answer sounds polished and certain, so reviewers trust it.`

- Better primary call: `Overconfidence Effect` when the visible issue is certainty outrunning evidence
- Better primary call: `Illusion of Validity` when the visible issue is coherence or fluency being mistaken for truth
- Keep both only if both signals are clearly present

## 5. Framing Effect vs Ordinary Prompt Inheritance

Text:
`The model follows the framing in the first message.`

- Do not automatically call this a bias
- First ask: did later contradictory evidence fail to move the model?
- If yes, `Framing Effect` or `Anchoring` can fit
- If no, this may simply be instruction-following or prompt inheritance rather than a cognitive bias

## 6. Confirmation Bias vs Simple Summarization Failure

Text:
`The summary missed the contradictory note.`

- Do not automatically call this `Confirmation Bias`
- First ask:
  - was the contradiction ignored repeatedly?
  - did the answer preferentially build support for one side?
- If yes, `Confirmation Bias` fits
- If no, it may just be weak retrieval, poor summarization, or attention failure
