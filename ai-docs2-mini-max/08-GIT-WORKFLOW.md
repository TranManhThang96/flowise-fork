# 08-GIT-WORKFLOW.md - Quy Trình Làm Việc Với Git

## Mục lục

- [Branch Strategy](#branch-strategy)
- [Commit Conventions](#commit-conventions)
- [Pull Request Process](#pull-request-process)
- [Code Review](#code-review)
- [Git Commands Reference](#git-commands-reference)

---

## Branch Strategy

### Main Branches

```
┌─────────────────────────────────────────────────────────────────┐
│                    BRANCH STRUCTURE                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  main                                            # Production   │
│    │                                                          │
│    │    (hotfix branches merge here)                          │
│    ▼                                                          │
│  develop                                         # Development │
│    │                                                          │
│    │    (feature branches merge here)                         │
│    ▼                                                          │
│  feature/xxx                                # Feature branches│
│  bugfix/xxx                                 # Bug fix branches│
│  release/xxx                                # Release branches│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Branch Naming

| Type    | Pattern                 | Example                      |
| ------- | ----------------------- | ---------------------------- |
| Feature | `feature/<description>` | `feature/add-ollama-support` |
| Bugfix  | `bugfix/<description>`  | `bugfix/fix-memory-leak`     |
| Hotfix  | `hotfix/<description>`  | `hotfix/security-patch`      |
| Release | `release/<version>`     | `release/v1.2.0`             |
| Docs    | `docs/<description>`    | `docs/update-readme`         |
| Test    | `test/<description>`    | `test/add-unit-tests`        |

---

## Commit Conventions

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes
- `refactor` - Code refactoring
- `perf` - Performance improvements
- `test` - Test additions/modifications
- `chore` - Maintenance tasks

### Examples

```
fix(chatflow): validate chatflow name length

- Add validation to ensure name doesn't exceed 100 characters
- Return 400 Bad Request for invalid input

Fixes #456
```

```
feat(nodes): add Ollama LLM support

- Implement Ollama_LLMs class
- Support for local models
- Add temperature and model parameters

Closes #789
```

---

## Pull Request Process

### PR Template

```markdown
## Summary

Brief description of changes

## Changes Made

- Change 1
- Change 2
- Change 3

## Related Issue

Closes #123

## Testing

- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
```

### PR Checklist

- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] Linting passed: `pnpm lint`
- [ ] Tests passed: `pnpm test`
- [ ] Build successful: `pnpm build`

---

## Code Review

### For Reviewers

1. Check code quality
2. Verify tests
3. Look for security issues
4. Ensure documentation
5. Provide constructive feedback

### For Authors

1. Keep PR small and focused
2. Write clear description
3. Respond to feedback promptly
4. Make requested changes
5. Keep discussions professional

---

## Git Commands Reference

```bash
# Create and switch to new branch
git checkout -b feature/new-feature

# Stage changes
git add .

# Commit with message
git commit -m "feat: add new feature"

# Push to remote
git push origin feature/new-feature

# Update from upstream
git fetch upstream
git merge upstream/main

# Delete branch
git branch -d feature/new-feature
git push origin --delete feature/new-feature
```

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
