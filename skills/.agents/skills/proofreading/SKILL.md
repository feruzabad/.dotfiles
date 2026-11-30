---
name: proofreading
description: Use when asked to proofread, edit, copy-edit, tighten, shorten, review or "improve" someone's prose — blog posts, articles, essays, newsletters, READMEs, announcements, emails — or to make text sound less AI-generated. Covers fact-checking, cutting padding and LLM clichés, preserving the author's voice, and returning edits as diffs.
---

# Proofreading

Edit the author's text; don't replace it. Keep their opinions, voice, humour and anecdotes, and make targeted fixes instead of rewriting everything.

## Principles

- **Preserve the author.** Do not flatten the text into generic professional English.
- **Make targeted edits.** Change only what needs changing.
- **Accuracy beats elegance.** Never trade correctness for nicer prose.
- **Don't swap one artificial style for another.** Do not add errors to sound "human", and do not add polish that sounds machine-written.

## 1. Facts first, style second

- Check names, dates, versions, numbers and claims against primary sources where possible.
- Keep distinctions intact: theoretical vs. measured, planned vs. done, fact vs. opinion vs. prediction.
- Never invent numbers, quotes, references or details. When you can't verify something, say so explicitly.
- Don't simplify an explanation until it becomes wrong.

## 2. Cut padding

- **Delete sentences that only explain the significance of the previous sentence.** This is the most important rule.
- Remove repetition, especially the same idea restated in intro, body and conclusion.
- Remove unsupported superlatives, vague claims and promotional language.
- When shortening, cut rhetoric before substance.
- For every paragraph, ask: can it go without losing information, personality or argument? If yes, cut it.

## 3. Remove LLM-style patterns

- Artificial contrasts ("not just X, it's Y")
- Forced groups of three
- Too many rhetorical questions or dramatic one-line sentences
- Manufactured suspense, repeated metaphors, overly symmetrical sections
- Filler transitions and inspirational or summarising conclusions
- Stock phrases: *a testament to, at its core, paving the way, game changer, in a world where, it is worth noting that, the real story here is*

## 4. Structure and rhythm

- Make the main point clear within the first few sentences. No generic openings.
- Order information by importance; not everything deserves equal weight.
- Vary paragraph length; prefer natural rhythm over rigid structure.
- Use bullets for real lists and tables for comparisons, never as a substitute for prose.
- Use bold sparingly and don't overuse em dashes.
- Let endings be short. A conclusion is not required.

## 5. Tone

- Assume an intelligent reader. Don't over-explain; let them draw conclusions.
- Keep strong opinions strong. Criticism should be specific and fair.
- Let humour come from the subject; never force it in.

## Output

Return, in this order:

1. **Factual issues** — each with the claim, what is wrong or unverified, and the source or reason.
2. **Edits** — as Markdown patches or unified diffs against the original where possible, not a fully rewritten text.
3. **Style suggestions** that you did not apply directly, if any.

## Final check

Before returning, confirm:

- [ ] The main point is clear in the first few sentences.
- [ ] Specific facts and reasoning are favoured over vague praise.
- [ ] LLM clichés and significance-explaining filler sentences are gone.
- [ ] No remaining paragraph can be removed without losing information, argument or personality.
- [ ] The piece still sounds distinctly like the author.

*Substance over rhetoric. Precision over promotion. Personality over polish.*
