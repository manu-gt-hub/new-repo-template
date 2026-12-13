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
| `.github/workflows/compliance.yml` (if enabled) | every PR, weekly (Monday 06:17 UTC), on demand | compliance report from governance-hub: PR comment or one issue updated in place |
| `.github/workflows/architecture.yml` (if enabled) | monthly (1st, 06:29 UTC), on demand | architecture radar from governance-hub: one issue updated in place |
| `TODO` | | other jobs of this project (deploys, backups, data loads) |

Every report is also attached to its run as an artifact (*Actions › the run › Artifacts*).

## Governance profiles

`compliance.yml` and `architecture.yml` (repository root) describe **facts** about the project.
Update them in the same PR that changes those facts (new personal data, AI feature, hosting,
component, test type…). Use `unknown` when unsure, never a guessed `false`. Confirm both every
six months and update `reviewed:`.

Enable the evaluations (private repositories only, while governance-hub is private):

1. Rename `.github/workflows/compliance.yml.example` → `compliance.yml` and
   `architecture.yml.example` → `architecture.yml`.
2. *Settings › Secrets and variables › Actions › Variables*: `COMPLIANCE_ENABLED=true`,
   `ARCHITECTURE_ENABLED=true`. Optional: `DEFAULT_LANGUAGE=english` (default Spanish).
3. *Actions › Compliance › Run workflow* to try it.

Disable temporarily: set the variable to `false`.

## Routine (human)

| How often | Task |
|---|---|
| Each PR | read the compliance comment if there is one; act on "high" items or note why not |
| Monthly | read the "Radar de arquitectura" issue; decide or close |
| Every 6 months | review `compliance.yml`, `architecture.yml` and these runbooks against reality |
| `TODO` | project-specific checks (backups restore test, certificate expiry, dependency updates) |
