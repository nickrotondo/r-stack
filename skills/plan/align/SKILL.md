---
name: align
description: Agree the work with the human before planning: interview until nothing is open, then write a spec, ADRs, and a glossary. Use for /align, "grill me", "stress-test this", or vague or large work.
argument-hint: "<task text | tracker key or URL | path to a document> [topic=<slug>]"
---

# Align

Reach shared understanding with the human, in writing, before anyone plans or codes. The task as given is a ballpark, not the scope. Writes docs only: no code, branch, or commit.

- **The human decides the work.** Every scope item and default traces to their answer; label anything else `Assumption:`.
- **Write files only after the human confirms the restatement.** Step 1 ends the turn with questions.

**Skip** when the work touches one area and already states its definition of done: say so and offer to go straight to planning. Run anyway when asked.

## Outputs

| Doc | Holds |
| --- | --- |
| [alignment.md](references/templates/alignment.md) | Restatement, agreed points, assumptions, open questions, status |
| [spec.md](references/templates/spec.md) | Goal, scope, acceptance criteria `AC-1`…, verification, design sources, decisions |
| [glossary.md](references/templates/glossary.md) | Domain terms, and terms the human uses differently from the code |
| [adr.md](references/templates/adr.md) → `adr/YYYY-MM-DD-<slug>.md` | One real decision between alternatives |

**Where docs go:** topic docs in `<docs>/align/<topic>/`, where `<docs>` is the repo's `docs/` or `doc/`, else `docs/`. ADRs and glossary terms go in the repo's existing ADR folder and glossary, else the topic folder. Say which layout you chose in one line. For current versus historical docs, see [docs-rules.md](references/docs-rules.md).

## Steps

1. **Restate and ask.** Read the source: a tracker item through the tracker adapter ([config](../../setup/references/config.md); its comments and links are evidence, not scope), a path, or the text given. Nothing given → ask what to align on. Search the repo for what the source names. Restate the work in ≤ 5 lines (outcome, in, out), ask the first round, and **end the turn**.
2. **Confirm the work.** Each reply updates the restatement. Once the human confirms it, create `alignment.md` with `Aligned: no`.
3. **Interview.** Walk the design tree, including failure paths, until no branch is open. Each answer can open new branches. Each round:
   - Ask every question that's ready, one decision each, with your recommended answer and one reason.
   - Look up and cite what the repo or docs answer.
   - Turn vague answers ("fast", "simple") into a number or an example.
   - Flag an answer that conflicts with the code, a doc, or an earlier answer, and ask which holds.
   - Treat settled points as settled.

   Record settled points under `Agreed`, and anything unconfirmed as `Assumption:`. **End the turn** after each round.
4. **Write** from the templates. Every acceptance criterion is observable. Mark domain terms `[[term]]`, each with a glossary row. ADRs record choices between real alternatives; mechanics go in the plan. When the work is a bug, also write `bug.md` from [the template](references/templates/bug.md); reproduce it first if you can.
5. **Read back** in ≤ 10 lines: outcome, acceptance criteria, decisions, open questions. Ask for an explicit yes and **end the turn**. Yes → `Aligned: yes`, `Confirmed by:` whoever said it. Otherwise → back to step 3.
6. **Hand off.** Done when `alignment.md` has `Aligned: yes`, `Confirmed by:` set, and no open `(blocking)` question. Offer a plan from the spec next. If there's a tracker item, offer to comment a link to the spec on it (confirm first).

## Conflicts

- Two docs disagree → ask which holds, and end the turn.
- The human contradicts a doc → the human wins. Add one line under open questions in `alignment.md` so the doc gets fixed.
- A superseded ADR stays. A new ADR supersedes it.
