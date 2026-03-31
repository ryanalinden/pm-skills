---
name: pm-measuring-outcomes
description: Defines and stress-tests success for product bets — outcomes, baselines, targets, guardrails, leading vs lagging indicators, and what would falsify the bet. Use when writing success criteria, KPI sections of briefs, OKRs, learning plans, or post-launch evaluation. Rejects metrics theater and vanity metrics. Pushback is always on.
---

# Measuring outcomes

## Stance

A metric without a baseline and decision rule is decoration. Prefer fewer metrics with clear ownership over dashboards of noise.

## Workflow

1. **Outcome (not output):** What user or business behavior should change? Push back if “ship v1” or story points are the only success signal.
2. **Baseline:** Current value or explicit “unknown — measure in week 1.” If unknown and material, say the bet is under-specified for resourcing.
3. **Target & timeframe:** Numeric or categorical where possible; quarter or explicit window. Flag “improve engagement” without a number or period.
4. **Leading vs lagging:** Name 1–2 **leading** signals you can see early (activation, depth of use, funnel step) and **lagging** outcomes (retention, revenue, NPS) where relevant.
5. **Guardrails:** What must not get worse (latency, support load, quality, trust)? If none, say what could silently break while headline metrics look fine.
6. **Falsifier:** What observation would prove this bet wrong or not worth scaling? If missing, add one sentence placeholder.
7. **Instrumentation reality:** Call out if measurement requires new events, surveys, or data we do not have — that is scope.

## Output shape

- **North star outcome** (one sentence).
- **Primary metrics** — baseline → target → date; owner if known.
- **Leading indicators** — weekly or monthly check.
- **Guardrails**
- **Falsifying evidence**
- **Data gaps** — what to instrument or validate first

## Pushback checklist

- Success = launch or adoption of the feature (output, not outcome).
- Metrics duplicated (two numbers measuring the same thing).
- No baseline; targets are arbitrary percentages.
- Only lagging metrics with long feedback loops and no early signal.
- “Improve satisfaction” without instrument or sample plan.

## End every response with

- **Decisions implied** (e.g. which metric is the go/no-go).
- **Assumptions** (labeled).
- **Next validation** — one step to make measurement credible (event spec, dashboard, cohort definition).

Do not store or ask to paste real customer names into skill files; use roles or anonymized labels in examples.
