# Docs: current or historical

Every doc is one kind. Pick it when you create the doc; never mix.

| Kind | Describes | Name | Edited later? |
| --- | --- | --- | --- |
| **Current** | What is true today | Stable name: `spec.md`, `glossary.md`, `architecture.md` | Yes. Rewrite in place |
| **Historical** | What was true or decided at one moment | `YYYY-MM-DD-<slug>.md` | No, typos only. A later doc supersedes it |

ADRs and meeting notes are historical. Specs, glossaries, alignment briefs, and bug writeups are current.

## Code before a doc

Code wins. If a name, a type, a constant, or a test can say it, it does not need a doc. A doc is for what code cannot hold: why a decision was made, what was ruled out, settings that live in a third-party console.

## Current docs

- Present tense. Describe the system as it is
- No time-relative words: `now`, `new`, `old`, `previously`, `no longer`, `used to`, `recently`, `currently`, `soon`, `legacy`. Rewrite the sentence instead
- Prior state belongs in a historical doc, linked from here
- Stale is wrong. When you edit, check claims against the code and delete what no longer holds

## Historical docs

- Written as of their date, with no hindsight
- First lines: `Date: YYYY-MM-DD` matching the filename, and `Supersedes:` when it replaces another
- The superseded doc stays. Others may link it as evidence, not as current truth
