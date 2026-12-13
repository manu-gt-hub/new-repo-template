# new-repo-template

Minimal starting point for AI-assisted projects: agent rules, a project context file, a progress log, a pre-commit hook and CI.

## Use it

1. Create a repo from this template (GitHub: *Use this template*) and clone it.
2. Install the git hooks: `git config core.hooksPath .githooks`
3. Fill [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md), or ask your agent to interview you and fill it.
4. Once the stack is chosen, set the lint/format/test commands in [scripts/check.sh](scripts/check.sh) and the toolchain setup in [.github/workflows/ci.yml](.github/workflows/ci.yml).
5. Fill [compliance.yml](compliance.yml) and [architecture.yml](architecture.yml). To run the evaluations, rename `.github/workflows/compliance.yml.example` and `.github/workflows/architecture.yml.example` (drop `.example`) and set the repository variables `COMPLIANCE_ENABLED=true` and `ARCHITECTURE_ENABLED=true`. The repository must be able to use `manu-gt-hub/governance-hub` workflows: while governance-hub is private, only private repositories can.
6. Fill the `TODO` sections of [docs/runbooks/](docs/runbooks/README.md) (run, deploy, rollback, restore) once they exist.
7. Replace this README with your project's own.

## What's inside

| Path | Purpose |
|---|---|
| `AGENTS.md` | Rules and workflow for every AI agent (`CLAUDE.md` imports it) |
| `docs/PROJECT_CONTEXT.md` | What is being built, stack, constraints, decisions |
| `docs/architecture/` | Architecture as Markdown + Mermaid (source of truth); `slides/` for decks |
| `compliance.yml` | Compliance profile: facts about the project (data, AI, hosting…), read by `governance-hub` (module compliance) |
| `architecture.yml` | Architecture profile: how the project is built (style, data, AI, deployment, tests, security), read by `governance-hub` (module architecture) |
| `docs/runbooks/` | Step-by-step operations, troubleshooting and recovery for humans, usable without AI and offline |
| `docs/PROGRESS.md` | Session log; the top entry is the handoff for the next session |
| `scripts/check.sh` | Lint / format / test commands, shared by the hook and CI |
| `.githooks/` | `pre-commit` (blocks commits on main, secrets, failing checks), `commit-msg` (Conventional Commits) |
| `.github/workflows/ci.yml` | Runs `scripts/check.sh` on pushes to main and on PRs |
| `.github/workflows/compliance.yml.example` | Opt-in compliance evaluation on PRs, weekly and when the rules change; rename to `.yml` to enable |
| `.github/workflows/architecture.yml.example` | Opt-in architecture radar monthly, on demand and when the catalog changes; rename to `.yml` to enable |
| `scripts/compliance-profile-check.sh` | Warns if `compliance.yml` is unfilled, stale or contradicts the code |
| `.claude/settings.json` | Claude Code guardrails (no force-push, no `--no-verify`, no reading `.env`) |

## License

[MIT](LICENSE)
