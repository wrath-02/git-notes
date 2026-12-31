# Undoing things

**Before you start:** `git status` tells you where you are, and often suggests the command you need.

| I want to | Command |
|---|---|
| Unstage a file and keep the changes | `git restore --staged <file>` |
| Throw away changes to a file (cannot be undone) | `git restore <file>` |
| Change the last commit message | `git commit --amend -m "New message"` |
| Add a forgotten file to the last commit | `git add <file>`, then `git commit --amend --no-edit` |
| Undo the last commit and keep the changes staged | `git reset --soft HEAD~1` |
| Undo a commit that is already pushed | `git revert <commit>` |

`--amend` and `reset` rewrite history, so use them only on commits you have not pushed. `revert` adds a new commit instead, which is safe on a shared branch.

## Getting a lost commit back

Git remembers where `HEAD` has been, even after a bad reset:

```
git reflog
git switch -c rescue <commit>
```

Changes that were never staged or committed are not in the reflog.
