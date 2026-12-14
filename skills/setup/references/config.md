# r-stack configuration

Every r-stack skill that touches a tracker, a code host, or attribution reads this first.

## Where it lives

| Order | File | Scope |
| --- | --- | --- |
| 1 | `.r-stack/config.md` at the repo root | This repo only. May hold just the fields that differ |
| 2 | `~/.config/r-stack/config.md` | The user's default everywhere |

Read both. For each field, the repo file wins when it sets the field. `## Notes` sections are both read, repo first.

Neither file exists → stop before the first tracker or host step and offer `/setup`. Never guess a tracker.

## Format

```markdown
---
tracker: jira          # jira | linear | github | gitlab | local | none | other
tracker_access: acli   # jira: acli | mcp. linear: mcp | other. Omit for the rest
tracker_project: ABC   # Jira project key, Linear team key. Omit for github, gitlab, local
host: auto             # auto | github | gitlab. auto reads `git remote get-url origin`
attribution: none      # none | trailer | label
---

## Notes

- Statuses: in progress = "In Progress", in review = "Code Review", done = "Done"
- Anything else about how this person or repo works with the tracker
```

## Using it

- **Tracker step** → open the adapter for `tracker` (linked from the [setup skill](../SKILL.md#adapters)) and do the operation it describes. `none` → skip the step and say so in one line. `other` → follow `## Notes`
- **Host step** → resolve `auto` from the origin URL (`github.com` → `github`, `gitlab` in the host → `gitlab`, else ask), then use that host adapter
- **Attribution**:
  - `none`: no AI attribution on commits, change requests, or comments
  - `trailer`: add a `Co-Authored-By:` trailer naming the AI model to commits only
  - `label`: also start posted comments and change request descriptions with one line saying an AI assistant wrote them for the user
- A repo's own `CLAUDE.md` / `AGENTS.md` overrides this file where they disagree. Say so when it happens
