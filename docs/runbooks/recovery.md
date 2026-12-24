# Recovery

Prefer the smallest step that restores service. Never force-push `main`.

## Undo a bad merge

```bash
git switch main && git pull
git log --oneline -10                     # find the merge commit of the bad PR
git switch -c revert/<slug>
git revert -m 1 <merge-sha>               # -m 1 for a merge commit; omit for a normal commit
bash scripts/check.sh
git push -u origin revert/<slug>          # PR, merge
```

On github.com the merged PR also has a **Revert** button that opens the same PR.

## A secret was committed

Assume it is compromised the moment it was pushed, even if the repository is private.

1. **Rotate it first** at the provider (new key, revoke the old one). This is the only real fix.
2. Remove it from the code in a normal PR; read it from the environment or a secret store.
3. Rewriting history to erase it is optional, disruptive, and does not un-leak it; only do
   it if the provider or a policy requires it.

## Roll back a deployment

`TODO`: how to redeploy the previous version (e.g. redeploy the previous tag/commit, the
platform's "rollback" button), how long it takes, how to verify.

## Restore data

`TODO`: where the data lives, where the backups are, how to restore one, and the date the
restore was last tested. If there are no backups, write that here explicitly.

## Lost access

| Lost | Recovery |
|---|---|
| The GitHub repository | any clone is a full copy: create the repository again and `git push --all && git push --tags` |
| A machine | follow [operations.md › Set up a machine](operations.md#set-up-a-machine) |
| `TODO` credentials / accounts | where they are kept and who can reissue them |
