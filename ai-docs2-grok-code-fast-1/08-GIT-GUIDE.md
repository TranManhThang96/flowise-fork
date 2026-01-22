# 08-GIT-GUIDE - HƯỚNG DẪN GIT WORKFLOW

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ sử dụng Git hiệu quả trong dự án Flowise.

**Thời gian ước tính: 10 phút**

---

## 📋 QUICK START

### Daily Git Workflow

```bash
# 1. Sync with main
git checkout main
git pull upstream main

# 2. Create feature branch
git checkout -b feature/my-feature

# 3. Make changes & commit
git add .
git commit -m "feat: add new feature"

# 4. Push & create PR
git push origin feature/my-feature

# 5. After merge, cleanup
git checkout main
git pull upstream main
git branch -d feature/my-feature
```

---

## 🌿 BRANCH STRATEGY

### Main Branches

```
main (production-ready)
├── Protected branch
├── Only merged PRs
└── Tagged releases

develop (development)
├── Latest development
├── Feature branches merge here
└── Regular updates
```

### Feature Branches

```
feature/<description>    # New features
bugfix/<description>     # Bug fixes
hotfix/<description>     # Production hotfixes
docs/<description>       # Documentation updates
test/<description>       # Test updates
refactor/<description>   # Code refactoring
```

**Examples:**

```
feature/add-ollama-support
bugfix/fix-memory-leak
docs/update-readme
test/add-unit-tests
refactor/improve-error-handling
```

---

## 📝 COMMIT CONVENTIONS

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `style` - Code style
- `refactor` - Code refactoring
- `perf` - Performance
- `test` - Tests
- `chore` - Maintenance

### Examples

```
feat(chatflow): add drag-and-drop canvas

- Implement React Flow integration
- Add node creation and connection
- Support for custom node types

Closes #123
```

```
fix(api): resolve authentication timeout

- Increase JWT expiration time
- Add refresh token logic
- Handle token renewal gracefully

Fixes #456
```

```
docs(readme): update installation guide

- Add Docker installation steps
- Include troubleshooting section
- Update screenshots
```

---

## 🔄 WORKFLOW STEPS

### 1. Setup (One-time)

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/Flowise.git
cd Flowise

# Add upstream remote
git remote add upstream https://github.com/FlowiseAI/Flowise.git

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 2. Start Working

```bash
# Sync with upstream
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/my-awesome-feature

# Work on your feature...
```

### 3. Commit Changes

```bash
# Check changes
git status
git diff

# Stage files
git add .

# Or stage specific files
git add packages/ui/src/components/Button.jsx
git add packages/server/src/services/user.ts

# Commit with message
git commit -m "feat(ui): add responsive button component

- Add Material-UI Button integration
- Implement responsive design
- Add loading states

Closes #789"
```

### 4. Push & Create PR

```bash
# Push branch
git push origin feature/my-awesome-feature

# Create PR on GitHub
# Base: main
# Compare: feature/my-awesome-feature
```

### 5. Handle Feedback

```bash
# If changes requested
git add .
git commit -m "fix: address PR feedback

- Rename variable for clarity
- Add error handling"
git push origin feature/my-awesome-feature
```

### 6. Cleanup After Merge

```bash
# Switch to main
git checkout main

# Pull latest changes
git pull upstream main

# Delete local branch
git branch -d feature/my-awesome-feature

# Delete remote branch
git push origin --delete feature/my-awesome-feature
```

---

## 🛠️ ADVANCED COMMANDS

### Rebasing

```bash
# Interactive rebase (clean up commits)
git rebase -i HEAD~3

# Rebase feature branch on latest main
git checkout feature/my-branch
git rebase main

# Force push after rebase
git push origin feature/my-branch --force-with-lease
```

### Stashing

```bash
# Stash current changes
git stash

# List stashes
git stash list

# Apply stash
git stash pop

# Apply specific stash
git stash apply stash@{1}
```

### Cherry Picking

```bash
# Cherry pick a commit
git cherry-pick abc123

# Cherry pick multiple commits
git cherry-pick abc123 def456
```

### Finding Issues

```bash
# Find who changed a line
git blame packages/ui/src/App.jsx

# Search commit history
git log --grep="fix bug"

# Find when a file was added
git log --follow -- packages/ui/src/components/Button.jsx
```

---

## 🚨 HANDLING CONFLICTS

### Merge Conflicts

```bash
# When pull/merge fails
git status

# Edit conflicted files
# Look for <<<<<<< HEAD, =======, >>>>>>> branch-name
code conflicted-file.js

# After resolving
git add conflicted-file.js
git commit
```

### Rebase Conflicts

```bash
# During rebase
git status

# Resolve conflicts
code conflicted-file.js
git add conflicted-file.js

# Continue rebase
git rebase --continue

# Or abort
git rebase --abort
```

---

## 📊 BEST PRACTICES

### Commit Often

```
✅ Good: Small, frequent commits
- Commit after each logical change
- Easy to review and revert

❌ Bad: Large, infrequent commits
- Hard to review
- Risky to revert
```

### Write Good Messages

```
✅ Good:
feat: implement user authentication

- Add JWT token generation
- Create login/logout endpoints
- Add password hashing with bcrypt

Closes #123

❌ Bad:
fixed stuff
update code
changes
```

### Keep Branches Short-lived

```
✅ Good: Short-lived branches
- Create branch for specific task
- Merge within 1-2 days
- Delete after merge

❌ Bad: Long-lived branches
- Accumulate conflicts
- Hard to merge
- Stale code
```

---

## 🔧 TROUBLESHOOTING

### Issue 1: "Permission denied"

```bash
# Fix remote URL
git remote set-url origin https://YOUR_USERNAME@github.com/YOUR_USERNAME/Flowise.git
```

### Issue 2: "Branch is behind"

```bash
# Update branch
git checkout main
git pull upstream main
git checkout feature/my-branch
git rebase main
```

### Issue 3: "Push rejected"

```bash
# Force push (carefully)
git push origin feature/my-branch --force-with-lease
```

### Issue 4: "Lost commits"

```bash
# Find lost commits
git reflog

# Recover
git checkout <commit-hash>
```

---

## 📋 GIT CHEAT SHEET

### Basic Commands

```bash
git status          # Check status
git add .           # Stage all changes
git commit -m "msg" # Commit changes
git push origin branch  # Push branch
git pull upstream main  # Pull from upstream
```

### Branch Commands

```bash
git branch -a       # List all branches
git checkout -b new # Create and switch branch
git branch -d old   # Delete branch
git merge branch    # Merge branch
```

### History Commands

```bash
git log --oneline   # Short commit history
git log --graph     # Visual history
git blame file      # Who changed each line
git diff HEAD~1     # Compare with previous commit
```

### Undo Commands

```bash
git reset --soft HEAD~1  # Undo commit, keep changes
git reset --hard HEAD~1  # Undo commit, lose changes
git revert <commit>      # Create revert commit
```

---

## 🎯 NEXT STEPS

1. **Practice** the workflow on a small change
2. **Create your first PR** (06-FIRST-PULL-REQUEST.md)
3. **Learn advanced Git** features as needed

---

## 📚 RESOURCES

- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [Interactive Git Tutorial](https://learngitbranching.js.org/)
- [Conventional Commits](https://conventionalcommits.org/)

---

**🎉 Git workflow mastered!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
