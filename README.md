# Git Commands Cheat Sheet with Short Definitions

---

# 1. Git Basics

| Command | Definition |
|---|---|
| `git --version` | Check Git version |
| `git config --global user.name "Akhilesh"` | Set username |
| `git config --global user.email "email@example.com"` | Set email |
| `git config --list` | View Git config |

---

# 2. Repository Initialization

| Command | Definition |
|---|---|
| `git init` | Initialize new repository |
| `git clone URL` | Clone remote repository |

Example:

```bash
git clone https://github.com/user/project.git
```

---

# 3. File Status & Tracking

| Command | Definition |
|---|---|
| `git status` | Check repository status |
| `git add file.txt` | Stage single file |
| `git add .` | Stage all changes |
| `git rm file.txt` | Remove tracked file |
| `git mv old.txt new.txt` | Rename/move file |

---

# 4. Commit Commands

| Command | Definition |
|---|---|
| `git commit -m "message"` | Commit staged changes |
| `git commit -am "message"` | Add & commit tracked files |
| `git commit --amend` | Modify last commit |

---

# 5. Branch Commands

| Command | Definition |
|---|---|
| `git branch` | List branches |
| `git branch dev` | Create branch |
| `git checkout dev` | Switch branch |
| `git checkout -b dev` | Create & switch branch |
| `git switch dev` | Switch branch (modern way) |
| `git branch -d dev` | Delete branch |
| `git branch -D dev` | Force delete branch |

---

# 6. Merge & Rebase

| Command | Definition |
|---|---|
| `git merge dev` | Merge branch |
| `git rebase main` | Reapply commits on another branch |
| `git cherry-pick COMMIT_ID` | Pick specific commit |

---

# 7. Remote Repository Commands

| Command | Definition |
|---|---|
| `git remote -v` | View remotes |
| `git remote add origin URL` | Add remote repository |
| `git fetch` | Download remote changes |
| `git pull` | Fetch + merge changes |
| `git push` | Push commits |
| `git push origin main` | Push specific branch |
| `git push -u origin main` | Set upstream branch |

---

# 8. Log & History Commands

| Command | Definition |
|---|---|
| `git log` | View commit history |
| `git log --oneline` | Short commit history |
| `git log --graph` | Visual branch graph |
| `git show COMMIT_ID` | Show commit details |

---

# 9. Undo Changes

| Command | Definition |
|---|---|
| `git restore file.txt` | Restore file changes |
| `git checkout -- file.txt` | Discard changes (old way) |
| `git reset HEAD file.txt` | Unstage file |
| `git reset --soft HEAD~1` | Undo commit keep changes |
| `git reset --hard HEAD~1` | Remove commit completely |
| `git revert COMMIT_ID` | Revert commit safely |

---

# 10. Stash Commands

| Command | Definition |
|---|---|
| `git stash` | Save temporary changes |
| `git stash list` | View stashes |
| `git stash apply` | Apply stash |
| `git stash pop` | Apply & remove stash |
| `git stash drop` | Delete stash |

---

# 11. Diff Commands

| Command | Definition |
|---|---|
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git diff branch1 branch2` | Compare branches |

---

# 12. Tag Commands

| Command | Definition |
|---|---|
| `git tag` | List tags |
| `git tag v1.0` | Create tag |
| `git push origin v1.0` | Push tag |

---

# 13. Git Ignore

| Command | Definition |
|---|---|
| `.gitignore` | Ignore files/folders |

Example:

```bash
node_modules/
.env
dist/
```

---

# 14. Git Cleanup

| Command | Definition |
|---|---|
| `git clean -fd` | Remove untracked files |
| `git gc` | Optimize repository |

---

# 15. Git Inspection Commands

| Command | Definition |
|---|---|
| `git ls-files` | List tracked files |
| `git blame file.txt` | Show file author history |
| `git reflog` | View reference logs |

---

# 16. Git Conflict Handling

| Command | Definition |
|---|---|
| `git merge --abort` | Cancel merge |
| `git rebase --abort` | Cancel rebase |
| `git mergetool` | Open merge tool |

---

# 17. Git Aliases

| Command | Definition |
|---|---|
| `git config --global alias.st status` | Create shortcut |
| `git st` | Use alias |

---

# 18. Git Workflow Commands

# Feature Branch Workflow

```bash
git checkout -b feature/login
git add .
git commit -m "Added login feature"
git push origin feature/login
```

---

# Sync Latest Changes

```bash
git checkout main
git pull origin main
```

---

# Merge Feature Branch

```bash
git checkout main
git merge feature/login
```

---

# 19. Git Advanced Commands

| Command | Definition |
|---|---|
| `git bisect` | Find buggy commit |
| `git squash` | Combine commits |
| `git archive` | Export repository |
| `git submodule` | Manage nested repos |

---

# 20. Git SSH Commands

## Generate SSH Key

```bash
ssh-keygen -t rsa -b 4096
```

---

## Test GitHub SSH

```bash
ssh -T git@github.com
```

---

# 21. GitHub Push Example

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin REPOSITORY_URL
git push -u origin main
```

---

# 22. Most Used Git Commands Daily

| Command | Purpose |
|---|---|
| `git status` | Check changes |
| `git add .` | Stage changes |
| `git commit -m` | Save changes |
| `git pull` | Get latest code |
| `git push` | Upload code |
| `git checkout -b` | Create branch |
| `git merge` | Merge branch |
| `git log --oneline` | View commits |

---

# 23. Common Git Errors

# Permission Denied (SSH)

Fix:

```bash
ssh-add ~/.ssh/id_rsa
```

---

# Merge Conflict

Fix:

```bash
git status
```

Edit conflicted files then:

```bash
git add .
git commit
```

---

# Remote Already Exists

Fix:

```bash
git remote remove origin
```

---

# 24. Git Branch Strategy

```text
main
 ├── dev
 │    ├── feature/login
 │    ├── feature/payment
 │
 └── hotfix/bugfix
```

---

# 25. Recommended Git Workflow

```text
Clone Repo
→ Create Branch
→ Code Changes
→ Commit Changes
→ Push Branch
→ Create Pull Request
→ Merge to Main
```

---

# 26. Official Documentation

- [Git Official Documentation](https://git-scm.com/doc?utm_source=chatgpt.com)
- [GitHub Documentation](https://docs.github.com/?utm_source=chatgpt.com)
- [GitLab Documentation](https://docs.gitlab.com/?utm_source=chatgpt.com)
