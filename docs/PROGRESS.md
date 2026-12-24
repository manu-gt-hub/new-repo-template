# Progress

Session log, **newest entry first**. Never delete past entries. The top entry is the handoff for the next session.

Entry format:

```markdown
## YYYY-MM-DD — <topic or issue #N>
**Done:** what changed
**Verified:** commands run and their real result
**Next / open questions:** what the next session should do or ask
```

---

## 2026-12-24 — Owner of the changes
**Done:** `.github/CODEOWNERS`, with the step to replace its user in each new repository (README, AGENTS.md, operations.md) and a warning in CI.
**Verified:** the warning, with the right owner and with another one.
**Next / open questions:** none.

## 2026-12-24 — Security gate and governance-bot
**Done:** `docs/security-rules.md` (shown to Claude Code at each commit), `scripts/security_check.py` (secrets, personal data, published vulnerabilities, insecure Python) in pre-commit, pre-push and `security.yml`. `governance.yml` calls the public governance-bot on every PR.
**Verified:** the gate and the three governance reviews pass on this repo.
**Next / open questions:** fill in `compliance.yml` and `architecture.yml` in each new project.
