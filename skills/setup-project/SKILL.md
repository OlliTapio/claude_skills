---
name: setup-project
description: Scaffold a new project end-to-end, or bring an existing one up to the same standard — pick an LLM-friendly language, lay out a layered architecture (controllers/services/repos/views), write a short CLAUDE.md, install .claude rules, and wire quality gates locally and in CI. Use when starting a new repo, bootstrapping a project, or standardizing an existing one's structure and guardrails.
---

# setup-project

**Existing project:** inventory its layout, commands, rules, hooks, and CI first. Keep what works and fill only the gaps below. Ask before moving existing code between layers.

## 1. Choose the language

If the platform dictates the language (plugin, addon, embedded script), use it. Otherwise recommend the one the model codes most reliably for the domain (favor static typing plus mature formatter/linter/test tooling) and confirm with the user before scaffolding.

## 2. Scaffold the layered architecture

Default layers, dependencies pointing one way: **controllers → services → repos**, with **views** for output.

```
src/
  controllers/   entry points (HTTP/CLI/queue/platform events): validate input, call one service, map through a view
  services/      business logic & orchestration; storage/transport-agnostic
  repos/         data access (DB, external APIs, saved state); returns domain types
  views/         output shaping (DTOs, serializers, templates, UI)
  domain/        shared types/entities
tests/
```

Create only the layers the project uses, in the layout its platform requires. Always keep business logic free of platform and I/O calls so it can be unit tested. Build one working slice through the layers with tests, matching the language's idioms.

## 3. Install Claude configuration

- **Rules:** copy `../../templates/rules/layered-architecture.md` (relative to this skill's base directory) into `.claude/rules/`, then edit its layers and `paths` to match step 2. Add project-specific rules with the `rule-authoring` skill.
- **Secrets:** if the project has secret files, gitignore them and add `Read` deny rules for them to `permissions.deny` in `.claude/settings.json`, e.g. `Read(.env)`, `Read(secrets/**)`. Merge into existing settings.

## 4. Wire quality gates

- Run the `quality-gates` skill: per-language checks, then git **pre-commit** (fast) + **pre-push** (slow) hooks. The hook templates only check TS/JS and Python; add a block to both hooks for every other language in the repo.
- Run the same checks in CI on every pull request, since a fresh clone doesn't have the git hooks enabled.

## 5. Write CLAUDE.md

Include only what can't be worked out from the code:

- Commands: install, enable the git hooks, run all checks, run a single test file.
- Decisions and constraints not visible in the repo.
- Gotchas.

Leave out the file layout and anything a linter or rule already covers. If the repo has an `AGENTS.md`, import it with `@AGENTS.md` instead of repeating it.

## 6. Verify

Run each check and show the command with its output:

- The sample slice builds and its tests pass.
- For each language, the hooks pass on a clean tree and fail on an injected smell; remove the smell afterwards.
- The CI workflow runs the same commands as the hooks. Report it as untested until it has run.
- Editing a file under a path the rule covers loads the rule.
