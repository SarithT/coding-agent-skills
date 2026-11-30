# Consult mode

Use the lead consultant (see the role table in SKILL.md) to challenge a design
before you commit to it. A consult takes 2 to 10 minutes per round, so save it
for decisions that are expensive to reverse or that you're unsure about: a
schema, an API contract, a migration, a module boundary, a dependency choice,
the structure of a large change.

The consultant knows nothing about the project, and it is pulled toward
agreeing with you. The brief and the rounds below counter both.

## The brief

Write it in this order. Fixing constraints and evidence before the options
keeps the consultant from falling back on generic advice.

```markdown
## Decision
What is being decided, by when, and whether it is a one-way door (hard to
reverse) or a two-way door. Success criteria, in priority order.

## Constraints and non-goals
Hard constraints with their reasons (scale, latency, stack, team, infra).
What is explicitly out of scope.

## Evidence
E1: <sanitized excerpt: schema, interface, invariant, measurement, error>
E2: ...
Assumptions we're making. Facts we know we don't have.

## Options
Option A / Option B (/ C). Neutral labels, the same subfields for each
(mechanism, key invariant, reversibility or migration cost, biggest known
weakness), similar length, no evaluative adjectives. If a current design
exists, include "keep the current design" as an option.

## What I need from you
1. Assumptions and missing context that could change your answer (max 5).
2. For each option, the most likely failure in production, as a concrete
   sequence tied to an E-id.
3. Your recommendation and the strongest argument against it.
4. The cheapest test or measurement that would change your recommendation.
No praise. No generic advice (caching, retries, observability) unless it is
tied to a specific failure path above. Under 600 words.
```

- **Don't reveal which option you favor, or which one you wrote first,** in R1
  or R2. The consultant drifts toward it. R3 shows your revised plan by design;
  by then the critique of the options is on record.
- **Length:** aim for under 25k characters. Paste load-bearing contracts
  (schemas, types, state transitions) verbatim and compress the narrative
  around them. If it still doesn't fit, excerpt harder. Don't split one brief
  across several messages: high-thinking models answer early or waste minutes
  per chunk.
- **One design question per brief.** Two unrelated questions get two shallow
  answers.

## Rounds

| Round | You send | You get |
|---|---|---|
| **R1** | The brief | An independent assessment |
| **R2** | Corrections to wrong assumptions (from repo facts), missing facts as new labelled evidence (F1, F2…), pushback on critiques that violate a constraint or misread the evidence, and sub-questions about the same decision that R1 raised. Ask: "Given these facts, does your ranking change, and why?" | A grounded assessment |
| **R3** | The revised plan you now intend to build (changes, updated invariants). Ask: "What new failure modes or residual risks does this revision introduce? Only high or medium." | Residual risk |

- **Stop after R1** if the answer is decisive and its assumptions hold up.
- **Stop after R2** if the concrete build plan didn't change: same design,
  same details. A kept ranking with changed details still needs R3.
- **Otherwise run R3.** R3 often finds the issues that matter most: problems
  the revision itself introduced, and errors in your own plan.
- **Merge R2 into R3** when R1's answer already settles R2's question (for
  example, its "cheapest test" came back and decided the ranking). Send the
  new facts and the revised plan in one message.
- **Word limits:** R1 under 600 words, R2 under 400, R3 under 300.
- **Hard cap: 4 rounds.** If you're still going back and forth, the
  disagreement is a product or risk-tolerance call. Give it to the user.
- **Before R2, check every assumption the consultant listed against the
  repo.** Its confident gaps are where its advice is weakest.
- **Flip test.** If the consultant changes its recommendation, ask what new
  evidence caused the change. A flip with no new evidence is capitulation.
  Keep the earlier reasoning.

## Moving to a new chat

If a turn stalls (see the site file) or the chat hits a limit, stop it and
continue in a new chat with one standalone message:

- the R1 constraints and evidence, without the options' ranking;
- the facts settled in R2, as labelled evidence;
- the current round's request, for example R3's revised plan and question.

Don't paste the earlier answers. A fresh chat that sees only the facts gives
a less anchored critique.

## Second opinion

For a one-way door, or when the lead's R1 hedges, send the **identical R1
brief** to the second-opinion role in another tab, in parallel. Never show
either model the other's answer before it has formed its own. Where they
disagree, put the disagreement in your report. Don't pick the one that
matches your preference.

## Judging the critique

- **Push back** when a critique violates a stated constraint, assumes code
  behavior the repo contradicts, or trades concrete simplicity for
  hypothetical scale.
- **Take it seriously** when it names a concrete failure sequence through your
  evidence that you can't rule out. Check it in the code or with a quick test.
- It is advice. You decide, and you own the decision.

## Report to the user

1. **Consulted:** role, model, setting, channel, number of rounds, and every
   chat URL used (in the browser channel, read each from the tab once it has
   left the new-chat route; in the relay channel, the links the user sent).
2. **Adopted:** what changed in the plan, and why.
3. **Rejected:** critiques you dismissed, with the repo fact or constraint
   behind each, plus a short verbatim quote of the critique so you can't
   strawman it.
4. **Your call:** tradeoffs that need the user's judgment, including any
   disagreement between models.
