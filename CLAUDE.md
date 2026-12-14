# r-stack — Claude instructions

A public Claude Code plugin of engineering skills that anyone can install. Many skills are adapted from the upstream reference clone of [Public-AI](https://github.com/CodyTVWeber/Public-AI), expected at `~/dev/Public-AI`.

## Principles

- **Generic.** No employer, team, product, service, or person names in skills or examples (author and license credits aside). Examples use placeholders (`<PROJECT>`, `ABC-123`, `example.com`).
- **Self-contained.** Assume no other skill pack is installed. Never reference, defer to, or require another plugin's skills. If a capability is needed, it lives here.
- **Tool-agnostic.** Never hardcode a tracker or code host. Read the configuration (`skills/setup/references/config.md`) and use the matching adapter under `skills/setup/references/`. Missing configuration → tell the user to run `/setup`.
- **Respect the repo.** A repo's own `CLAUDE.md` / `AGENTS.md`, test commands, and conventions win over anything in a skill. Skills never edit a repo's `CLAUDE.md`, `AGENTS.md`, `.gitignore`, or git hooks.
- **Concise.** Every line is loaded into an agent's context, so every line earns its place. State the target behavior, not what the model already does by default. Push branch-only material into `references/` behind a pointer. Prefer one precise word to a sentence. Benchmark: most skills fit in 30–80 lines.
- **Prose first.** Write instructions, not scripts. Port an upstream script only when the logic is deterministic, used often, and hard to state in prose; it then ships inside the skill's own folder with a test.

## Upstream reference

- `~/dev/Public-AI` is **read-only**. Never edit it, run its scripts or installers, or install its packages.
- Upstream skills link heavily to shared rules (`shared/`), scripts, and other skills. A skill here must work on its own: inline what it needs, link only to files inside this repo, never to a path in the upstream clone.

## Adding a skill

1. Decide keep / adapt / skip in [REVIEW.md](REVIEW.md) with the user.
2. Adapt it as a conversation. Summarize what the upstream skill does, then propose each keep / cut / change as a question with your recommendation. Write only what the user agreed to.
3. Write it at `skills/<group>/<name>/SKILL.md`, with supporting files in `references/` beside it.
4. Apply the principles above. Tracker and code-host steps name the *operation* ("create the issue", "open the change request") and point to the adapter.
5. Add `./skills/<group>/<name>` to `skills` in `.claude-plugin/plugin.json`.
6. Adapted from upstream → add a row to [PROVENANCE.md](PROVENANCE.md) with the upstream commit (`git -C ~/dev/Public-AI rev-parse --short HEAD`) and a one-line summary of changes.
7. Run `claude plugin validate .`.
