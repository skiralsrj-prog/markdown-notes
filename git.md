# Git Cheatsheet

## Basics

```bash
git init                  # initialize repo
git clone <url>           # clone remote
git status                # check status
git add .                 # stage all
git commit -m 'msg'       # commit
```

## Branching

```bash
git branch <name>         # create branch
git checkout <name>        # switch branch
git merge <name>           # merge branch
git branch -d <name>       # delete branch
```

## Undo

```bash
git reset HEAD~1           # undo last commit (keep changes)
git checkout -- <file>     # discard changes
git stash                  # stash changes
```
