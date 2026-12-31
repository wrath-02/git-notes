# Pull requests

## Start a branch

```
git switch main
git pull
git switch -c short-name
```

Commit your work, then push it:

```
git push -u origin short-name
```

## Add a co-author

Put this at the end of the commit message, after a blank line. The email must be one linked to their GitHub account.

```
Co-authored-by: Name <email@example.com>
```

## Which merge to pick

| Option | What `main` gets | Good for |
|---|---|---|
| Create a merge commit | Every commit, plus a merge commit | Commits worth keeping |
| Squash and merge | One commit for the whole PR | Lots of small "fix" commits |
| Rebase and merge | Every commit, with no merge commit | A straight history |

## Tidy up afterwards

```
git switch main
git pull
git branch -d short-name
```

After a squash or rebase merge, `-d` can refuse because Git does not see the branch as merged. Check that the PR really was merged, then use `-D`.
