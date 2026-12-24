# Operations

## Set up a machine

Prerequisites: git and the stack's toolchain (`TODO`: e.g. Python 3.12 + uv, Node 22).

```bash
git clone <repository url> && cd <repository>
git config core.hooksPath .githooks       # once per clone: pre-commit and commit-msg hooks
# TODO: install dependencies (e.g. `uv sync`, `npm ci`)
# TODO: copy configuration (e.g. `cp .env.example .env` and fill it; never commit .env)
bash scripts/check.sh                     # must end with every step [ ok ]
```

Offline: install from a local cache if the stack allows it (`TODO`: e.g. `pip download` /
`uv cache`, `npm ci --offline`).

## Everyday flow

```bash
git switch main && git pull
git switch -c feat/<short-slug>           # never commit on main: the hook blocks it
# ... change code and tests ...
bash scripts/check.sh                     # the same checks the hook and CI run
git add <files> && git commit -m "feat(scope): what changed"   # Conventional Commits
git push -u origin feat/<short-slug>      # open the PR on github.com, wait for CI, merge
```

## Nobody merges without the owner

A template copies files, not settings. Once per repository, an administrator:

1. Writes the owner in `.github/CODEOWNERS`. CI warns while it is somebody else.
2. *Settings › Rules › Rulesets › New branch ruleset*, for the default branch: *Require a pull
   request before merging*, with 1 approval, *Require review from Code Owners* and *Dismiss stale
   approvals*.
3. If the owner works alone, adds *Repository admin* to its *Bypass list*, *For pull requests
   only*: GitHub does not let anyone approve their own pull request. Keep the required checks in
   another ruleset without exceptions, so they have to be green for everybody.

In private repositories, rulesets need a paid GitHub plan.

## Run the project

`TODO`: how to start it locally, the URL/port, how to stop it, where the logs are.

## Deploy

`TODO`: target, who can deploy, the exact steps or the automation that deploys, how to check
the deployment worked (a URL, a health endpoint), and where rollback is described
([recovery.md](recovery.md#roll-back-a-deployment)).

## Scheduled and automatic jobs

| Workflow | When | What |
|---|---|---|
| `.github/workflows/ci.yml` | push to `main`, every PR | `scripts/check.sh` |
| `.github/workflows/governance.yml` | every PR, weekly (Monday 06:17 UTC), on demand | legal, architecture and published vulnerabilities reports from governance-bot: PR comments, or one issue each updated in place |
| `TODO` | | other jobs of this project (deploys, backups, data loads) |

Every report is also attached to its run as an artifact (*Actions › the run › Artifacts*).

## Governance profiles

`compliance.yml` and `architecture.yml` (repository root) describe **facts** about the project.
Update them in the same PR that changes those facts (new personal data, AI feature, hosting,
component, test type…). Use `unknown` when unsure, never a guessed `false`. Confirm both every
six months and update `reviewed:`.

The evaluations are already enabled by `.github/workflows/governance.yml`. How to fill in the
profiles, and what each field means: [governance-bot's guide](https://github.com/manu-gt-hub/governance-bot/blob/main/docs/use-in-a-repository.md).

- Try it without a pull request: *Actions › Governance › Run workflow*.
- Switch it off for a while: *Actions › Governance › ··· › Disable workflow*.

## Routine (human)

| How often | Task |
|---|---|
| Each PR | read the governance-bot comments; act on "high" items or note why not |
| Weekly | read the "Architecture radar" and "Published vulnerabilities" issues; decide or close |
| Every 6 months | review `compliance.yml`, `architecture.yml` and these runbooks against reality |
| `TODO` | project-specific checks (backups restore test, certificate expiry, dependency updates) |
