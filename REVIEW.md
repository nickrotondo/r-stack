# Upstream skill review

Every skill in [Public-AI](https://github.com/CodyTVWeber/Public-AI) at `886a730`, grouped by its catalog class. Decide each one: **keep** (copy as-is), **adapt** (copy and change), or **skip**. When a skill lands in `skills/`, record it in [PROVENANCE.md](PROVENANCE.md).

Suggested order: core → design → support → aliases (these only chain the core skills) → other → experimental.

## core

| Skill | Does | Upstream path | Decision | Notes |
| --- | --- | --- | --- | --- |
| `align` | Two-way context conversation before planning | `development/plan/align` | adapted | Keep the conversation, spec with numbered ACs, ADRs, glossary. Drop scripts. Also absorbs grilling / domain-modeling: the suite's only alignment skill |
| `apirvwdm` | Align through monitor. Default when a request already exists | `development/chains/apirvwdm` | keep (last) | One chain skill; add after verify, deploy, monitor exist |
| `implement` | Build the plan and open the PR | `development/build/implement` | adapt | Keep fresh-branch start, test-first loop, check-before-create. Drop parallel worktree slicing for now |
| `plan-implement-review-watch` | Intended flow: plan, implement, review, watch | `development/chains/plan-implement-review-watch` | skip | Covered by the single chain |
| `review` | Read-only multi-stage review of a branch | `development/review/review` | adapt | Stage router + regression gate using the repo's own documented command. Needs the review-* stage skills (support group) |
| `watch` | Watch a PR before merge until the pipeline is green | `development/ship/watch` | adapt (later) | Value is in watch-loop.sh / mr-watch.sh; needs rewriting for both hosts. Attribution via config |
| `write-plan` | Write the plan, then open the PR | `development/plan/write-plan` | adapt | Plan doc from fresh default branch + draft change request via host adapter; tracker via adapter. Drop Kanban WIP and monitoring plan for now |

## design

| Skill | Does | Upstream path | Decision | Notes |
| --- | --- | --- | --- | --- |
| `codebase-design` | Depth, seam, and interface | `engineering/codebase-design` | | |
| `diagnosing-bugs` | A gated loop for a bug that will not stay reproduced | `engineering/diagnosing-bugs` | | |
| `easy-to-change` | One reason to change, one place | `engineering/easy-to-change` | | |
| `start-here` | Route a task to one skill | `start-here` | | |
| `tdd` | Failing test first, at a named seam | `engineering/tdd` | | |

## support

| Skill | Does | Upstream path | Decision | Notes |
| --- | --- | --- | --- | --- |
| `dead-code` | Audit unreachable code, unused symbols, dangling refs, test-only prod, unused deps | `engineering/dead-code` | | |
| `deploy` | Watch a merged change reach PROD, read-only | `development/ship/deploy` | | |
| `intern-train` | Train the AI like an intern in four steps | `engineering/intern-train` | | |
| `monitor` | Watch a deployed change for a set window | `development/ship/monitor` | | |
| `monitor-database` | Post-deploy database signals as read-only checks, via the shared success predicate | `development/ship/monitor-database` | | |
| `monitor-ui` | Post-deploy UI signals from logs and a live look at PROD screens, via the shared success predicate | `development/ship/monitor-ui` | | |
| `plan-implement-review` | Intended flow: plan, implement, review | `development/chains/plan-implement-review` | | |
| `request` | Clean messy intake into one request before align | `development/request` | | |
| `review-code-quality` | Clean-code floor and docs rules | `development/review/review-code-quality` | | |
| `review-concurrency` | Races, retries, caches, unbounded work | `development/review/review-concurrency` | | |
| `review-data` | Schema, migrations, queries | `development/review/review-data` | | |
| `review-dependencies` | Added or bumped packages | `development/review/review-dependencies` | | |
| `review-infra` | CI, containers, IaC, env, flags | `development/review/review-infra` | | |
| `review-logic` | Main-path logic against acceptance criteria | `development/review/review-logic` | | |
| `review-non-happy-logic` | Errors, boundaries, timeouts, external failure | `development/review/review-non-happy-logic` | | |
| `review-plan` | Scope against the plan | `development/review/review-plan` | | |
| `review-proof` | The PR description proves the change | `development/review/review-proof` | | |
| `review-security` | Auth, injection, secrets, crypto | `development/review/review-security` | | |
| `review-tests` | Coverage and quality of tests | `development/review/review-tests` | | |
| `review-ui` | Design fidelity, accessibility, states, era and slop critics | `development/review/review-ui` | | |
| `speed-up` | Measure, classify, fix the long pole, lock the gain | `engineering/speed-up` | | |
| `success` | Whether a UI or database change succeeded | `development/shared/success` | | |
| `ui` | A screen with one job | `development/shared/ui` | | |
| `ui-craft` | How a screen looks and moves | `development/shared/ui-craft` | | |
| `ui-design` | Design system, prototypes, and fidelity before a build | `development/plan/ui-design` | | |
| `ui-interaction` | How a person moves through a screen | `development/shared/ui-interaction` | | |
| `verify-change` | Proof in the PR body | `development/build/verify-change` | | |
| `verify-database` | PR proof for a database change, via the shared success predicate | `development/build/verify-database` | | |
| `verify-ui` | PR proof for a UI change plus a UI issue pass on rendered screens, via the shared success predicate | `development/build/verify-ui` | | |

## aliases

| Skill | Does | Upstream path | Decision | Notes |
| --- | --- | --- | --- | --- |
| `align-to-monitor` | Same chain as apirvwdm: align through monitor | `development/chains/align-to-monitor` | | |
| `apir` | Align through review | `development/chains/apir` | | |
| `apirvw` | Align through watch | `development/chains/apirvw` | | |
| `apirw` | Align, plan, implement, review, watch | `development/chains/apirw` | | |
| `code-review` | Strict maintainability review | `development/review/code-review` | | |
| `implement-review` | Implement, then review | `development/chains/implement-review` | | |
| `implement-review-watch` | Implement, review, then watch the PR | `development/chains/implement-review-watch` | | |
| `ir` | Implement, then review | `development/chains/ir` | | |
| `irw` | Implement, review, then watch the PR | `development/chains/irw` | | |
| `pi` | Plan, then implement | `development/chains/pi` | | |
| `pir` | Plan, implement, review | `development/chains/pir` | | |
| `pirvw` | Plan, implement, review, verify, watch | `development/chains/pirvw` | | |
| `pirvwdm` | Plan through monitor. A named shorter chain | `development/chains/pirvwdm` | | |
| `pirw` | Plan, implement, review, watch | `development/chains/pirw` | | |
| `plan` | write-plan | `development/plan/plan` | | |
| `plan-implement` | Plan, then implement | `development/chains/plan-implement` | | |
| `rapir` | Request, then align, plan, implement, review | `development/chains/rapir` | | |
| `rapirvw` | Request, then align, through watch | `development/chains/rapirvw` | | |
| `rapirvwdm` | Request, then align, through monitor. Default when no request exists | `development/chains/rapirvwdm` | | |
| `rapirw` | Request, then align, plan, implement, review, watch | `development/chains/rapirw` | | |
| `rapirwdm` | Request, then align, plan, implement, review, watch, deploy, monitor | `development/chains/rapirwdm` | | |
| `review-watch` | Review, then watch the PR | `development/chains/review-watch` | | |
| `rw` | Review, then watch the PR | `development/chains/rw` | | |
| `verify` | Prove the change on the pull request | `development/build/verify` | | |
| `vw` | Verify, then watch the PR | `development/chains/vw` | | |

## other

| Skill | Does | Upstream path | Decision | Notes |
| --- | --- | --- | --- | --- |
| `ai-risk` | Risk tier and merge policy before a ship | `repo/ai-risk` | | |
| `calendar-facts` | Calendar events that carry their own facts | `life/calendar-facts` | | |
| `check-work` | A verification pass over a diff | `development/build/check-work` | | |
| `clean-code` | Scan one area for clean-code misses; scheduled or triggered agent automation rules | `engineering/clean-code` | | |
| `contract-build` | One codebase builds the contract site, companion Letter PDFs, skins, and cross-references | `development/contract-pipeline` | | |
| `contract-clarify` | Record contract decisions and validate them | `development/contract-pipeline/skills/contract-clarify` | | |
| `contract-dissect` | Parse a request into atomic requirement ids | `development/contract-pipeline/skills/contract-dissect` | | |
| `contract-generate` | Build contract documents from variables and templates | `development/contract-pipeline/skills/contract-generate` | | |
| `contract-implement` | Link each requirement to contract addresses | `development/contract-pipeline/skills/contract-implement` | | |
| `contract-plan` | Map every requirement id into exactly one chunk | `development/contract-pipeline/skills/contract-plan` | | |
| `contract-review` | A 10-lens review of a fixed-fee packet, plus standing client and AI-disclosure obligations | `development/review/contract-review` | | |
| `contract-verify` | Gate contract coverage: zero orphans, zero dangling references | `development/contract-pipeline/skills/contract-verify` | | |
| `discover` | Continuous discovery: outcome, opportunity tree, tests, one bet | `development/plan/discover` | | |
| `email-style` | Plain, scannable outbound email | `writing/email-style` | | |
| `estimate-calibrate` | Calibrate a quote from core overlap, anchors, and a low / mid / high band | `development/estimate-calibrate` | | |
| `event-prep` | Work backward from an event start | `life/event-prep` | | |
| `explain-code` | Animated HTML for a hard bug or path | `understand/explain-code` | | |
| `explain-steps` | Illustrated step-by-step explainer PDF for a non-technical person | `understand/explain-steps` | | |
| `feedback` | Peer-feedback review plus anonymous reply draft | `writing/feedback` | | |
| `inbox-triage` | Triage flagged email, check sources, build a todo page | `life/inbox-triage` | | |
| `insights-dash` | A growth dashboard at a path the user names | `understand/insights-dash` | | |
| `learn` | Opportunity records from harvest and lookback into public AI file edits | `repo/learn` | | |
| `morning-brief` | A printable daily sheet from to-dos, weather, and calendar | `life/morning-brief` | | |
| `outcome-assemble` | Write `fixed_bill_usd` and the two cost lines into the contract. The only cost assembly | `engineering/outcome-billing/outcome-assemble` | | |
| `outcome-deliver` | Post-contract delivery through rapirvwdm. No re-estimate and no price assembly | `engineering/outcome-billing/outcome-deliver` | | |
| `outcome-discover` | Discovery AIs for a priced engagement. Domains and gap labels. No price | `engineering/outcome-billing/outcome-discover` | | |
| `outcome-estimate` | Aggregate grades and calibrated hours into `fixed_bill_usd` (`estimated`) | `engineering/outcome-billing/outcome-estimate` | | |
| `outcome-form` | Form the contract from the assembled price through the contract pipeline | `engineering/outcome-billing/outcome-form` | | |
| `outcome-gate` | Open `request` only after the contract is formed and the bill is agreed | `engineering/outcome-billing/outcome-gate` | | |
| `outcome-grade` | Deterministic per-domain gap grades from a fixed rubric | `engineering/outcome-billing/outcome-grade` | | |
| `outcome-invoice` | Invoice the agreed bill as AI infrastructure and human judgment, kept apart | `engineering/outcome-billing/outcome-invoice` | | |
| `outcome-packet` | Review the formed packet before the delivery gate | `engineering/outcome-billing/outcome-packet` | | |
| `outcome-settle` | Match estimated, agreed, and receipted amounts without reopening the estimate | `engineering/outcome-billing/outcome-settle` | | |
| `outline-output` | Dense outline form for agent output | `writing/outline-output` | | |
| `payments` | Estimated, agreed, and receipted amounts | `life/payments` | | |
| `presentation` | Polished HTML decks: problem, proof, solution | `writing/presentation` | | |
| `process-recording` | Transcribe a recording and extract actions | `writing/process-recording` | | |
| `scout` | Parallel search, then one answer | `understand/scout` | | |
| `setup-repo` | Bootstrap guardrails shaped to the repo | `repo/setup-repo` | | |
| `update-dependencies` | Bump outdated packages on a cadence; scheduled or triggered agent automation rules | `development/ship/update-dependencies` | | |
| `watch-mr-pipeline` | Watch a PR pipeline on a schedule | `development/ship/watch-mr-pipeline` | | |
| `weekend-list` | A printable weekend checklist | `life/weekend-list` | | |

## experimental

| Skill | Does | Upstream path | Decision | Notes |
| --- | --- | --- | --- | --- |
| `context-reuse` | Opt-in session memory | `experimental/context-reuse` | | |
| `intake` | Triage any source into ranked cards, yes, then request; or a signal into a dated issue with a bug writeup, routed to plan or align | `development/intake` | | |
| `intake-bugs` | Turn a bug form into an intake signal; intake writes the bug writeup | `development/intake/intake-bugs` | | |
| `intake-ci` | Turn a failed check into an intake signal | `development/intake/intake-ci` | | |
| `intake-logs` | Turn a matching error log into an intake signal | `development/intake/intake-logs` | | |
