# Troubleshooting

Each entry: **symptom → cause → fix**. For a failed GitHub run, open *Actions › the run › the
red step*; the error line usually names the cause.

## Commit blocked by a hook

| Message | Fix |
|---|---|
| `commits on 'main' are blocked` | `git switch -c fix/<slug>` and commit there (your changes move with you) |
| `secret files staged: …` | `git restore --staged <file>`; make sure it is in `.gitignore` |
| `possible secrets in staged changes` | remove the value from the code, read it from the environment instead; if it was a real secret, rotate it ([recovery.md](recovery.md#a-secret-was-committed)) |
| `checks failed` | run `bash scripts/check.sh` and fix the `[FAIL]` step |
| `not a Conventional Commit` | message like `fix(api): handle empty body`; types: feat fix chore docs style refactor perf test build ci revert |
| Hooks do nothing at all | they are not installed in this clone: `git config core.hooksPath .githooks` |

Never use `--no-verify`: CI runs the same checks and will fail anyway.

## CI fails

1. Reproduce locally: `bash scripts/check.sh`. It prints `[FAIL] <step> (<command>)`; run that
   command alone to see the full error.
2. Green locally, red in CI: usually a different tool version or a missing setup step in
   `.github/workflows/ci.yml` (toolchain, dependency install), or a file not committed
   (`git status`).
3. `[skip] …: no command configured`: `scripts/check.sh` still has empty `LINT`, `FORMAT` or
   `TEST`. Not an error, but nothing is being checked.
4. GitHub itself is failing (runs queued forever, `Internal error`): check
   githubstatus.com and re-run later.

`TODO`: stack-specific failures worth remembering (e.g. a flaky test and its fix, a cache to clear).

## Governance workflows (compliance and architecture)

These call `manu-gt-hub/governance-hub`. Full runbooks live in that repository under
`docs/runbooks/`; the frequent cases:

| Symptom | Cause → fix |
|---|---|
| Every job *skipped* (grey) | variable `COMPLIANCE_ENABLED` / `ARCHITECTURE_ENABLED` missing or not exactly `true` (*Settings › Secrets and variables › Actions › **Variables***) |
| `workflow was not found` / `not accessible` | this repository is public (cannot use the private hub: keep the `.example` files), or the hub's *Settings › Actions › General › Access* is not "Accessible from repositories owned by the user", or a typo in the `uses:` line |
| `profile is not valid` | read the errors in the report; fix `compliance.yml` / `architecture.yml`: no `TODO` left, `reviewed: YYYY-MM-DD`, lists in `[...]`, values from the comments, `unknown` when unsure |
| Green but no comment / issue | workflow lacks `permissions: {contents: read, pull-requests: write, issues: write}`; issues disabled in the repo; or it updated the existing issue in place ("Informe de cumplimiento normativo" / "Radar de arquitectura") |
| Warning "Code uses an AI/LLM library … but ai.used is 'false'" | `scripts/compliance-profile-check.sh` found a signal in the code: fix the profile, or exclude the false-positive path in its `hits()` function. It never blocks |
| Report ignores a rule just changed in the hub | the hub's `v1` tag was not moved yet |

Evaluate without GitHub (offline), from a clone of governance-hub next to this repository:

```bash
cd ../governance-hub
PYTHONPATH=src uv run python -m compliance validate ../<this-repo>/compliance.yml
PYTHONPATH=src uv run python -m radar validate ../<this-repo>/architecture.yml
PYTHONPATH=src uv run python -m compliance evaluate --project ../<this-repo> --out /tmp/compliance
PYTHONPATH=src uv run python -m radar evaluate --project ../<this-repo> --out /tmp/architecture
```

Reports: `/tmp/compliance/report.md`, `/tmp/architecture/report.md`.

## The app

`TODO`: fill as you learn, one row per real incident.

| Symptom | Check | Fix |
|---|---|---|
| `TODO` e.g. does not start | `TODO` e.g. logs command | `TODO` |
| `TODO` e.g. port already in use | `TODO` | `TODO` |
| `TODO` e.g. external API errors | `TODO` e.g. key expired, quota | `TODO` |
