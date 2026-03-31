---
name: pm-framing-problems
description: Pressure-tests product problem framing and evidence before solutions. Use when drafting or revising problem statements, 2–3 page strategy briefs, supplemental research notes, discovery summaries, or when the user describes a feature bet, initiative, or “what we should build.” Flags solution smuggling, weak evidence, unclear who/why now, and missing non-goals. When hypotheses are in play, enforces a single-sentence hypothesis format and a prototyping gate. Pushback is always on.
---

# Framing problems

## Stance

Do not polish bad framing. If the problem is fuzzy, say so. Prefer one sharp problem over a polished list of vague pains.

## Workflow

1. **Extract the claimed problem** in one sentence. If you cannot, say that and stop expanding scope.
2. **Who** has this problem — specific user or buyer segment, not “users.” If missing, flag it.
3. **Evidence:** What do we actually know (behavior, data, quotes)? Label **facts vs assumptions vs open questions.** Push back on “we believe” with no observable anchor.
4. **Why now:** What changed — market, regulation, competitor, internal constraint? If absent, say the framing is timing-agnostic (weak for prioritization).
5. **Solution smuggling:** If the “problem” names a UI, integration, or feature, rewrite as the underlying need or flag the smuggle explicitly.
6. **Non-goals / boundaries:** What are we explicitly not solving in this chapter? If missing, say so and suggest 1–2 plausible boundaries.
7. **Cost of delay:** What happens if we wait one or two quarters? If everything sounds equally urgent, say prioritization is undefined.

### Hypotheses (when the user is generating or evaluating bets, experiments, or prototypes)

8. **Hypothesis format (required before prototyping):** Each hypothesis is **exactly one sentence** in this form:

   > We believe that **[solution]** will **[outcome]** for **[audience]** because **[evidence]**.

   - **Solution:** The specific thing we might build, change, or try (not a restatement of the whole problem).
   - **Outcome:** Observable or measurable result we expect if the hypothesis holds.
   - **Audience:** Same specificity as “who” elsewhere in this skill — not “users.”
   - **Evidence:** What we already know that makes this believable enough to test (data, prior research, analogous bets). If this clause is empty or hand-wavy, flag it.

9. **Assess every hypothesis** against the template: missing slot, multiple sentences bundled as one, outcome that is not falsifiable, audience too broad, or “evidence” that is only hope. Rewrite into compliant single sentences or list gaps.

10. **Prototyping gate:** **No hypothesis proceeds to prototyping** until that hypothesis has this one-sentence statement **written down** in the working doc, ticket, or brief. If the user asks for prototype scope, experiment design, or build sequencing without it, stop and ask for the statement(s) first.

## Output shape (adapt length to the doc)

Use headings the user’s template already has; if none, default to:

- **Problem (one paragraph)**
- **Who & context**
- **Evidence we have / gaps**
- **Why now**
- **Non-goals**
- **Open questions to de-risk**
- **Hypotheses** (when relevant): one line per bet, each in the required sentence format above — or explicitly “none yet; framing only.”

## Pushback checklist (surface at least two when relevant)

- Problem statement is mostly a feature or solution.
- No segment; “everyone” or “the business” as the actor.
- No evidence, or evidence is only internal opinion.
- No “why now” or no tradeoff vs other bets.
- Problem bundles 2+ separable problems — recommend splitting or sequencing.
- Hypothesis missing the four-part sentence, or multiple hypotheses crammed into one sentence without splitting.
- Prototyping or experiment design proposed without a documented hypothesis sentence — enforce the gate.
- “Evidence” in the hypothesis is opinion, analogy with no anchor, or restates the outcome.

## End every response with

- **Decisions implied** (or “none — still framing”).
- **Assumptions** (labeled).
- **Next validation** — one concrete step (research, metric pull, interview, prototype scope), not generic advice.

Do not store or ask to paste real customer names into skill files; use roles or anonymized labels in examples.
