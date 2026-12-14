# r-stack

A self-contained suite of AI engineering skills, packaged as a Claude Code plugin. It takes an idea from first conversation to a merged, verified change: align, plan, implement, review, watch.

The suite is built to be used on its own, not mixed with other skill packs, and to adapt to how you work. Run `/setup` once and it asks which issue tracker and code host you use (Jira, Linear, GitHub Issues, GitLab, or plain markdown files). Every other skill reads that answer instead of assuming a tool.

Many skills start from [Public-AI](https://github.com/CodyTVWeber/Public-AI) (MIT) and are rewritten to stand alone. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Install

```bash
claude plugin marketplace add nickrotondo/r-stack
```

```bash
claude plugin install r-stack@r-stack
```

Then, in Claude Code:

```text
/setup
```

## Configuration

`/setup` writes your answers to one of two places:

| Scope | File | Use for |
| --- | --- | --- |
| You, everywhere | `~/.config/r-stack/config.md` | Your default tracker and code host |
| One repo | `.r-stack/config.md` at the repo root | A repo that works differently from your default (say, Jira at work and Linear at home) |

A repo file overrides your user file, one field at a time. Both are plain markdown, so you can edit them by hand. Skills never write to a repo's `CLAUDE.md`, `AGENTS.md`, `.gitignore`, or git hooks.

## Layout

| Path | Holds |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin manifest. Every skill is listed in `skills` |
| `.claude-plugin/marketplace.json` | Lets this repo be added as a marketplace |
| `skills/<group>/<name>/SKILL.md` | One folder per skill, grouped by stage |
| [REVIEW.md](REVIEW.md) | Every upstream skill and the keep / adapt / skip decision |
| [PROVENANCE.md](PROVENANCE.md) | Which upstream commit each adapted skill came from |

## Contributing

See [CLAUDE.md](CLAUDE.md) for how skills are written and added.
