# Claude Skills

My personal Claude Code skills. For sharing between computers and colleagues.

## The skills I rely on most

- **`pr`** — pre-PR checklist (tests, lint, types, staged files) and opens the PR
- **`pr-review`** — reviews PRs against project rules; sharp on duplicated code and rule violations
- **`finalize`** — small batch-testable changes end-to-end: PR, self-review, squash merge

## Other skills

- **`plan`** — TDD-flavored planning
- **`test-on-main`** — switch from worktree to main, merge, run tests
- **`frontend-design`** — production-grade frontend output

## Hooks

`global-hooks/` — registered in `~/.claude/settings.json`, so they apply to every repo on the machine.

- **`fetch-default-branch.sh`** — fetches `origin/<default-branch>` before Claude Code cuts a worktree, so `baseRef: fresh` actually means fresh. Claude Code skips its own fetch when the branch already exists locally, so a months-old ref is used as-is.

## Templates

`templates/hooks/` — drop-in *project-level* Claude Code hooks (`precommit.sh`, `lint-fix.sh`) that enforce quality gates at the harness level. Copied into a single repo, unlike `global-hooks/` above.

## Install

As a plugin, in Claude Code:

```text
/plugin install olli-skills --marketplace OlliTapio/claude_skills
```

For cloud sessions, add the marketplace `OlliTapio/claude_skills` to your account at [claude.ai/customize/plugins](https://claude.ai/customize/plugins) instead, then add the plugin.

Or symlink a skill into your Claude Code skills directory:

```bash
ln -s "$PWD/skills/pr" ~/.claude/skills/pr
```

Global hooks are symlinked the same way, plus a `~/.claude/settings.json` entry — see [`global-hooks/README.md`](global-hooks/README.md):

```bash
mkdir -p ~/.claude/hooks
ln -s "$PWD/global-hooks/fetch-default-branch.sh" ~/.claude/hooks/fetch-default-branch.sh
```

## License

MIT (see `LICENSE`), except `skills/frontend-design/`, which is Apache 2.0 (see its `LICENSE.txt`).
