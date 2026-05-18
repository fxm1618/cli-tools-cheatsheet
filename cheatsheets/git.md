# Git Cheatsheet

## Basic Commands

```bash
# Initialize
git init

# Clone
git clone <url>

# Status
git status

# Add files
git add .
git add <file>

# Commit
git commit -m "message"
git commit --amend

# Push/Pull
git push origin <branch>
git pull origin <branch>
```

## Branching

```bash
# Create branch
git branch <name>
git checkout -b <name>

# Switch branch
git checkout <name>

# Delete branch
git branch -d <name>

# Merge
git merge <branch>
```

## Undo Changes

```bash
# Discard changes
git checkout -- <file>

# Reset
git reset HEAD <file>
git reset --hard HEAD~1

# Revert
git revert <commit>
```
