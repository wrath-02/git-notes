# Merge conflicts

A conflict means both sides changed the same lines, and Git will not guess which to keep.

```
<<<<<<< HEAD
the version on your branch
=======
the version you are merging in
>>>>>>> other-branch
```

1. Run `git status` to list the files with conflicts.
2. Edit each one to how it should end up, and delete all three marker lines.
3. Stage it with `git add <file>`.
4. Finish with `git commit`, or `git rebase --continue` during a rebase.

To back out and return to where you were, use `git merge --abort` or `git rebase --abort`.

**During a rebase the sides are swapped:** `HEAD` is the branch you are rebasing onto, and the other side is your own commit.
