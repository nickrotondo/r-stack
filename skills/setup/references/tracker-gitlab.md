# Tracker adapter: GitLab Issues

Uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI from inside the repo. Identifiers are `#123`.

## Formatting

Markdown. `glab issue note` takes the text inline with `-m`; quote it carefully, or keep comments short.

## Operations

| Operation | Command |
| --- | --- |
| Check | `glab auth status`, then `glab issue list --per-page 1` |
| View | `glab issue view <n> --comments` (or `--output json`) |
| Search | `glab issue list --search "<query>"` |
| Create | `glab issue create --title "<title>" --description "<markdown>" [--label <l>] --yes` |
| Comment | `glab issue note <n> -m "<markdown>"` |
| Move status | *Done* → `glab issue close <n>`. *In progress* / *in review* → the scoped label in `## Notes` (`glab issue update <n> --label "<label>"`); none named → skip and say so |
| Link change request | Put `Closes #<n>` in the merge request description |

## Rules

- Closing issues and creating issues change shared state: confirm with the user first unless the running skill says the step is already approved
