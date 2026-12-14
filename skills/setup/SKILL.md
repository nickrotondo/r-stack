---
name: setup
description: Configure r-stack for how you work - which issue tracker (Jira, Linear, GitHub Issues, GitLab Issues, local markdown) and code host (GitHub, GitLab) the other skills use, and whether AI-authored commits and comments carry attribution. Use for /setup, on first use of r-stack, when another r-stack skill finds no configuration, or when the user wants to change tracker or host.
argument-hint: "[user|repo]"
---

# Setup

Ask how the user works, then write it down once so every other r-stack skill reads it instead of guessing. Prompt-driven: explore, propose, confirm, write.

The file format and how skills read it: [config.md](references/config.md).

## 1. Explore

Read, don't assume:

- `~/.config/r-stack/config.md`: existing user config
- `.r-stack/config.md` at the repo root (when inside a git repo): existing repo config
- `git remote -v`: which host this repo lives on
- Which CLIs are installed and signed in: `gh auth status`, `glab auth status`, `acli jira auth status`. Report what is missing; never sign in for the user
- Tracker tools already connected in this session (a Linear, Jira, or GitHub MCP server)
- The repo's `CLAUDE.md` / `AGENTS.md`: if they already name a tracker or ticket-key format, propose that

## 2. Pick the scope

- No user config yet → write the **user** file first. That is the user's default everywhere
- User config exists and this repo works differently (another tracker, another host) → write a **repo** file with only the fields that differ
- The argument `user` or `repo` decides it outright

## 3. Ask

One question at a time. Lead with the recommended answer so the user can accept it in a word. Skip any question exploration already settled; say what you inferred instead.

1. **Issue tracker.** Where does work for this repo get tracked?
   - `jira`: then *how to reach it*: Atlassian CLI (`acli`, recommended when installed) or a Jira MCP server. Then the default project key
   - `linear`: Linear MCP server (recommended), or describe another route. Then the default team key
   - `github`: GitHub Issues via `gh`
   - `gitlab`: GitLab Issues via `glab`
   - `local`: markdown files under `.r-stack/issues/` in the repo. For solo work or no remote
   - `none`: skills skip every tracker step
   - Anything else → ask for a one-paragraph description of the workflow and record it under `## Notes`
2. **Code host.** Default `auto` (read from `git remote`). Ask only when the remote is missing or ambiguous: `github` or `gitlab`
3. **Attribution.** When skills commit, open change requests, or post comments for the user, should those say an AI wrote them? `none` (recommended when the user has said so before), `trailer` (a `Co-Authored-By` trailer on commits only), or `label` (a one-line note on posted comments and descriptions)
4. **Workflow statuses** (tracker other than `none` / `local`). Which status names mean *in progress*, *in review*, and *done*? Offer the tracker's defaults. Record in `## Notes`
5. **Repo scope only: share it?** Commit `.r-stack/config.md` so teammates get it, or keep it private. Private → add `.r-stack/` to `.git/info/exclude`, never to `.gitignore`

## 4. Confirm and write

Show the full file you will write. Let the user edit it. Then write it, creating the directory if needed. Never edit the repo's `CLAUDE.md`, `AGENTS.md`, `.gitignore`, or git hooks.

## 5. Check

Run the tracker adapter's read check (in its *Check* section) so a wrong key or missing login shows up now, not mid-task. Report the result in one line, with what to fix if it failed.

## 6. Done

Two lines: what was written where, and that re-running `/setup` changes it.

## Adapters

| Tracker | Adapter |
| --- | --- |
| `jira` | [tracker-jira.md](references/tracker-jira.md) |
| `linear` | [tracker-linear.md](references/tracker-linear.md) |
| `github` | [tracker-github.md](references/tracker-github.md) |
| `gitlab` | [tracker-gitlab.md](references/tracker-gitlab.md) |
| `local` | [tracker-local.md](references/tracker-local.md) |

| Host | Adapter |
| --- | --- |
| `github` | [host-github.md](references/host-github.md) |
| `gitlab` | [host-gitlab.md](references/host-gitlab.md) |
