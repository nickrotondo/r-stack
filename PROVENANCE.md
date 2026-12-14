# Provenance

One row per skill copied from upstream. Use it to diff later upstream changes against what was copied:

```bash
git -C ~/dev/Public-AI fetch && git -C ~/dev/Public-AI diff <upstream_commit>..origin/main -- <upstream_path>
```

| Skill | Upstream path | Upstream commit | Status | Changes |
| --- | --- | --- | --- | --- |
| `align` | `development/plan/align` | `886a730` | adapted | Rewritten as prose (dropped 4 scripts and the request, discover, ui-design, recording and people-directory dependencies). Dropped the architecture delta. Added a design-tree interview loop, a skip rule, source read through the tracker adapter, and repo doc-layout detection; one completion rule replaces `check-align.sh`. Templates: `adr.md`, `glossary.md` as-is; `alignment.md`, `spec.md`, `bug.md` simplified; `docs-rules.md` condensed from `shared/docs-current-or-dated.md`, with bug writeups as current docs |
