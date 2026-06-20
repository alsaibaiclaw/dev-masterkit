# Git Tips That Actually Matter

## The Essentials

### Fix the last commit (without changing message)
```bash
git commit --amend --no-edit
```

### Unstage everything
```bash
git reset HEAD
```

### See what changed since yesterday
```bash
git log --since="yesterday" --oneline
```

### Find who broke it
```bash
git log -S "broken_function_name" --oneline
```

### Undo a pushed commit (carefully)
```bash
git revert HEAD --no-edit && git push
```

## Power User

### Interactive rebase: squash last 3 commits
```bash
git rebase -i HEAD~3
# In editor: change "pick" to "squash" for commits you want to merge
```

### Cherry-pick a range
```bash
git cherry-pick A^..B
```

### Stash with a message
```bash
git stash push -m "half-done feature X"
```

### Show file at specific commit
```bash
git show commit_hash:path/to/file
```

### Bisect to find the bad commit
```bash
git bisect start
git bisect bad HEAD
git bisect good known_good_commit
# Test each commit, mark good/bad
```

## Safety

### Never `git push --force` on shared branches
Use `--force-with-lease` instead:
```bash
git push --force-with-lease origin main
```

### Recover deleted branch
```bash
git reflog | grep "checkout: moving from"
git checkout -b recovered_branch commit_hash
```

### See what's about to be pushed
```bash
git log @{u}..HEAD --oneline
```

## Aliases (add to `~/.gitconfig`)
```ini
[alias]
    st = status -sb
    ci = commit
    co = checkout
    br = branch
    lg = log --oneline --graph --decorate --all
    unstage = reset HEAD --
    last = log -1 HEAD --stat
    visual = !gitk
```

## Workflow

### Feature branch workflow
```bash
# Start feature
git checkout -b feature/amazing-thing
# Work, commit, work, commit
git push -u origin feature/amazing-thing
# Open PR, review, merge
git checkout main && git pull
# Clean up
git branch -d feature/amazing-thing && git push origin --delete feature/amazing-thing
```

**Last updated:** 2026-06-20
