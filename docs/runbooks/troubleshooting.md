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

## Governance workflow (governance-bot)

`.github/workflows/governance.yml` calls the public repository `manu-gt-hub/governance-bot`.

| Symptom | Cause → fix |
|---|---|
| `workflow was not found` / `not allowed` | a typo in the `uses:` line, or the organisation restricts external actions: an administrator allows `manu-gt-hub/governance-bot` |
| `profile is not valid` | read the errors in the report; fix `compliance.yml` / `architecture.yml`: `reviewed: YYYY-MM-DD`, lists in `[...]`, values from the comments, `unknown` when unsure |
| "Incomplete profile" in the report | there are `TODO` or `unknown` fields left: fill them in |
| Red in `vulnerabilities / review` | the comment says which package or image and the version that fixes it. To accept it for a while: `security-exceptions.toml` ([how](https://github.com/manu-gt-hub/governance-bot/blob/main/docs/use-in-a-repository.md#accept-a-vulnerability-for-a-while)) |
| Green but no comment / issue | the workflow lacks `permissions: {contents: read, pull-requests: write, issues: write}`; issues disabled in the repo; or it updated the existing one in place |

Validate the profiles without GitHub: step 5 of [the guide](https://github.com/manu-gt-hub/governance-bot/blob/main/docs/use-in-a-repository.md).

## The app

`TODO`: fill as you learn, one row per real incident.

| Symptom | Check | Fix |
|---|---|---|
| `TODO` e.g. does not start | `TODO` e.g. logs command | `TODO` |
| `TODO` e.g. port already in use | `TODO` | `TODO` |
| `TODO` e.g. external API errors | `TODO` e.g. key expired, quota | `TODO` |
