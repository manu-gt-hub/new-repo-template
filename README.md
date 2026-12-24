# new-repo-template

Minimal starting point for AI-assisted projects: agent rules, a project context file, a progress log, a pre-commit hook and CI.

## Use it

1. Create a repo from this template (GitHub: *Use this template*) and clone it.
2. Install the git hooks: `git config core.hooksPath .githooks`
3. Put your user in [.github/CODEOWNERS](.github/CODEOWNERS) instead of the one of this template, and require its approval: [how](docs/runbooks/operations.md#nobody-merges-without-the-owner).
4. Fill [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md), or ask your agent to interview you and fill it.
5. Once the stack is chosen, set the lint/format/test commands in [scripts/check.sh](scripts/check.sh) and the toolchain setup in [.github/workflows/ci.yml](.github/workflows/ci.yml).
6. Connect [governance-bot](https://github.com/manu-gt-hub/governance-bot), which reviews every pull request (law, architecture, published vulnerabilities). The workflow is already here: only [compliance.yml](compliance.yml) and [architecture.yml](architecture.yml) are left to fill in. Give your agent the link to governance-bot and ask it to connect this repo, or follow [its guide](https://github.com/manu-gt-hub/governance-bot/blob/main/docs/use-in-a-repository.md).
7. Fill the `TODO` sections of [docs/runbooks/](docs/runbooks/README.md) (run, deploy, rollback, restore) once they exist.
8. Replace this README with your project's own.

## What's inside

| Path | Purpose |
|---|---|
| `AGENTS.md` | Rules and workflow for every AI agent (`CLAUDE.md` imports it) |
| `docs/PROJECT_CONTEXT.md` | What is being built, stack, constraints, decisions |
| `docs/architecture/` | Architecture as Markdown + Mermaid (source of truth); `slides/` for decks |
| `compliance.yml` | Compliance profile: facts about the project (data, AI, hosting…), read by `governance-bot` |
| `architecture.yml` | Architecture profile: how the project is built (style, data, AI, deployment, tests, security), read by `governance-bot` |
| `docs/runbooks/` | Step-by-step operations, troubleshooting and recovery for humans, usable without AI and offline |
| `docs/PROGRESS.md` | Session log; the top entry is the handoff for the next session |
| `scripts/check.sh` | Lint / format / test commands, shared by the hook and CI |
| `docs/security-rules.md` | What to review before every commit and deploy; Claude Code is shown it at each commit |
| `scripts/security_check.py` | Security gate: secrets, personal data, published vulnerabilities, insecure Python. Shared by the hooks and CI |
| `.githooks/` | `pre-commit` (blocks commits on main, security gate, failing checks), `pre-push` (security gate), `commit-msg` (Conventional Commits) |
| `.github/CODEOWNERS` | Who has to approve every change. Replace the user in each new repository |
| `.github/workflows/ci.yml` | Runs `scripts/check.sh` on pushes to main and on PRs |
| `.github/workflows/security.yml` | Security gate and git history on PRs, pushes to main and weekly |
| `.github/workflows/governance.yml` | Calls governance-bot on every PR and weekly: legal, architecture and published vulnerabilities reports, as PR comments |
| `.claude/settings.json` | Claude Code guardrails (no force-push, no `--no-verify`, no reading `.env`) |

## License

[MIT](LICENSE)
