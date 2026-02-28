# Git CLI Cheat Sheet

A minimal, practical Git command reference for everyday use.

---

## 🔹 Setup (run once)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

---

## 🔹 Create / Clone Repository

### Create new local repository
```bash
git init
```

### Clone existing repository
```bash
git clone https://github.com/user/repo.git
```

---

## 🔹 Basic Daily Workflow

### Check status
```bash
git status
```

### Add files
```bash
git add file.txt
git add .
```

### Commit
```bash
git commit -m "message"
```

### Pull latest changes
```bash
git pull
```

### Push changes
```bash
git push
```

---

## 🔹 Branching

### List branches
```bash
git branch
```

### Create branch
```bash
git branch feature-x
```

### Create and switch branch
```bash
git checkout -b feature-x
```

### Switch branch
```bash
git checkout feature-x
```

### Merge branch into current branch
```bash
git merge feature-x
```

---

## 🔹 View History

### Show commit history
```bash
git log
```

### Compact graph view
```bash
git log --oneline --graph --all
```

---

## 🔹 Rollback / Undo

### Undo changes in file (not committed)
```bash
git checkout -- file.txt
```

### Unstage file
```bash
git reset file.txt
```

### Reset to previous commit (keep changes)
```bash
git reset --soft <commit>
```

### Reset and delete changes (dangerous)
```bash
git reset --hard <commit>
```

### Revert a commit (safe for pushed code)
```bash
git revert <commit>
```

---

## 🔹 Remote

### Add remote repository
```bash
git remote add origin https://github.com/user/repo.git
```

### View remotes
```bash
git remote -v
```

### First push
```bash
git push -u origin main
```

---

## 🔹 Minimal Workflow (Most Common)

```bash
git pull
git add .
git commit -m "update"
git push
```