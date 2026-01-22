# 06-FIRST-PULL-REQUEST - TẠO PULL REQUEST ĐẦU TIÊN

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ tạo được Pull Request đầu tiên cho Flowise.

**Thời gian ước tính: 30 phút**

---

## 📋 QUICK START CHECKLIST

- [ ] Chọn task phù hợp (good first issue)
- [ ] Fork repository
- [ ] Clone và setup môi trường
- [ ] Tạo feature branch
- [ ] Implement thay đổi
- [ ] Test và commit
- [ ] Push và tạo PR
- [ ] Code review và merge

---

## 🎯 BƯỚC 1: CHỌN TASK PHÙ HỢP

### Task cho người mới

**Good First Issues:**

- Fix typo trong documentation
- Thêm unit test đơn giản
- Cải thiện error message
- Refactor function nhỏ
- Thêm input validation

**Ví dụ tasks cụ thể:**

1. **Fix Documentation**
    - File: `README.md`
    - Issue: Sửa typo "awsome" → "awesome"
    - Difficulty: ⭐ (Very Easy)

2. **Add Unit Test**
    - File: `packages/components/src/validator.test.ts`
    - Issue: Thêm test case cho function `validateMimeTypeAndExtensionMatch`
    - Difficulty: ⭐⭐ (Easy)

3. **Improve Error Message**
    - File: `packages/server/src/services/chatflow/index.ts`
    - Issue: Cải thiện error message khi chatflow không tồn tại
    - Difficulty: ⭐⭐ (Easy)

### Tìm task trên GitHub

```bash
# 1. Truy cập https://github.com/FlowiseAI/Flowise
# 2. Click "Issues" tab
# 3. Filter by labels: "good first issue"
# 4. Chọn issue bạn quan tâm
# 5. Comment "I'd like to work on this" để assign
```

---

## 🎯 BƯỚC 2: FORK VÀ CLONE

### Fork repository

1. Truy cập https://github.com/FlowiseAI/Flowise
2. Click **"Fork"** button (góc trên bên phải)
3. Chọn account của bạn
4. Đợi fork hoàn tất

### Clone fork của bạn

```bash
# Clone về máy
cd ~/projects
git clone https://github.com/YOUR_USERNAME/Flowise.git
cd Flowise

# Add upstream remote
git remote add upstream https://github.com/FlowiseAI/Flowise.git

# Verify
git remote -v
```

### Sync với upstream

```bash
# Get latest changes
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

---

## 🎯 BƯỚC 3: TẠO FEATURE BRANCH

### Branch naming convention

```
feature/<description>     # New features
bugfix/<description>      # Bug fixes
docs/<description>        # Documentation
test/<description>        # Tests
refactor/<description>    # Code refactoring
```

### Tạo branch

```bash
# Tạo branch mới từ main
git checkout main
git pull origin main  # Đảm bảo latest
git checkout -b feature/fix-readme-typo

# Hoặc
git checkout -b bugfix/improve-error-message

# Verify
git branch
```

---

## 🎯 BƯỚC 4: IMPLEMENT THAY ĐỔI

### Ví dụ 1: Fix typo trong README

```bash
# Mở file
code README.md

# Tìm và sửa typo
# "Flowise is awsome" → "Flowise is awesome"

# Save file
```

### Ví dụ 2: Thêm unit test

```typescript
// File: packages/components/src/validator.test.ts

// Thêm test case mới
describe('validateMimeTypeAndExtensionMatch', () => {
    it('should pass validation for matching MIME type and extension', () => {
        expect(() => {
            validateMimeTypeAndExtensionMatch('document.txt', 'text/plain')
        }).not.toThrow()
    })

    it('should throw error for mismatched extension', () => {
        expect(() => {
            validateMimeTypeAndExtensionMatch('document.txt', 'application/pdf')
        }).toThrow('MIME type mismatch')
    })
})
```

### Ví dụ 3: Cải thiện error message

```typescript
// File: packages/server/src/services/chatflow/index.ts

const getChatflow = async (id: string) => {
    try {
        const chatflow = await repository.findOne({ where: { id } })
        if (!chatflow) {
            // Cải thiện error message
            throw new InternalFlowiseError(StatusCodes.NOT_FOUND, `Chatflow with ID '${id}' not found. Please check the ID and try again.`)
        }
        return chatflow
    } catch (error) {
        throw new InternalFlowiseError(StatusCodes.INTERNAL_SERVER_ERROR, `Failed to retrieve chatflow: ${getErrorMessage(error)}`)
    }
}
```

### Test thay đổi

```bash
# Build project
pnpm build

# Run tests
pnpm test

# Start development mode
pnpm dev

# Manual testing
curl http://localhost:3000/api/v1/ping
```

---

## 🎯 BƯỚC 5: COMMIT CHANGES

### Check changes

```bash
# Xem files đã thay đổi
git status

# Xem chi tiết thay đổi
git diff

# Preview commit
git diff --staged
```

### Stage files

```bash
# Stage tất cả changes
git add .

# Hoặc stage từng file
git add packages/components/src/validator.test.ts
git add README.md
```

### Write commit message

**Format:**

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Examples:**

```
fix(docs): correct typo in README

- Changed "awsome" to "awesome" in main description
- Updated line 42 in README.md

Closes #123
```

```
test(validator): add unit tests for MIME type validation

- Added test cases for valid/invalid MIME type combinations
- Improved test coverage for validator.ts
- Added edge case testing

Part of #456 - Increase test coverage
```

```
refactor(chatflow): improve error messages

- Enhanced error messages in chatflow service
- Added more descriptive error text
- Improved user experience when errors occur

Fixes #789
```

### Commit

```bash
# Commit với message
git commit -m "fix(docs): correct typo in README

- Changed 'awsome' to 'awesome' in main description
- Updated line 42 in README.md

Closes #123"
```

---

## 🎯 BƯỚC 6: PUSH VÀ TẠO PR

### Push branch

```bash
# Push branch lên fork của bạn
git push origin feature/fix-readme-typo

# Lần đầu push branch mới
git push -u origin feature/fix-readme-typo
```

### Tạo Pull Request

1. **Truy cập fork của bạn:** https://github.com/YOUR_USERNAME/Flowise
2. **Click "Compare & pull request"** button
3. **Verify:**
    - Base repository: `FlowiseAI/Flowise`
    - Base branch: `main`
    - Head repository: `YOUR_USERNAME/Flowise`
    - Compare branch: `feature/fix-readme-typo`

4. **Điền PR title:**

    ```
    fix: correct typo in README.md
    ```

5. **Điền PR description:**

```markdown
## Summary

Fixed typo in README.md where "awsome" was incorrectly spelled instead of "awesome".

## Changes Made

- Changed "awsome" to "awesome" on line 42 of README.md

## Related Issue

Closes #123

## Testing

- [x] Verified the change in the file
- [x] No tests needed for documentation fix

## Checklist

- [x] Code follows style guidelines
- [x] Self-review completed
- [x] No linting issues
- [x] Documentation updated
```

6. **Click "Create pull request"**

---

## 🎯 BƯỚC 7: CODE REVIEW

### Chờ reviewer feedback

Sau khi tạo PR, maintainer sẽ review và có thể:

- ✅ **Approve** - PR được chấp nhận
- 💬 **Request changes** - Cần sửa đổi
- ❓ **Ask questions** - Cần clarification

### Xử lý feedback

**Nếu được approve:**

- 🎉 Congratulate yourself!
- PR sẽ được merge

**Nếu request changes:**

```bash
# 1. Read feedback carefully
# 2. Make changes locally
# 3. Commit changes
git add .
git commit -m "fix: address PR feedback

- Renamed variable for clarity
- Added error handling as suggested"

# 4. Push changes
git push origin feature/fix-readme-typo

# 5. Notify reviewer
```

### Common feedback

1. **Code style issues**
    - Run `pnpm lint` và `pnpm format`
    - Fix any linting errors

2. **Missing tests**
    - Add unit tests cho new code
    - Run `pnpm test` to verify

3. **Documentation**
    - Update README hoặc docs nếu needed
    - Add comments cho complex logic

4. **Naming**
    - Use descriptive variable names
    - Follow naming conventions

---

## 🎯 BƯỚC 8: MERGE VÀ CLEANUP

### Sau khi PR được merge

```bash
# 1. Delete local branch
git checkout main
git branch -d feature/fix-readme-typo

# 2. Delete remote branch
git push origin --delete feature/fix-readme-typo

# 3. Sync fork với upstream
git fetch upstream
git merge upstream/main
git push origin main
```

### Update local repository

```bash
# Sync với latest upstream
git checkout main
git pull upstream main
git push origin main
```

---

## 📋 PR TEMPLATE CHI TIẾT

### Template đầy đủ

```markdown
## Summary

[Brief description of what this PR does]

## Changes Made

- [ ] Change 1 - Detailed description
- [ ] Change 2 - Detailed description
- [ ] Change 3 - Detailed description

## Related Issue

[Closes/Fixes #issue_number]

## Testing

- [ ] Unit tests pass (`pnpm test`)
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] Linting passes (`pnpm lint`)
- [ ] Build successful (`pnpm build`)

## Screenshots (if applicable)

[Add screenshots for UI changes]

## Additional Notes

[Any additional context or notes]

## Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] Breaking changes documented
- [ ] Tests added/updated
- [ ] Security considerations addressed
```

---

## 🎯 BEST PRACTICES

### PR Size

```
✅ Good: Small, focused PRs
- Fix one specific issue
- < 200 lines changed
- Easy to review

❌ Bad: Large, unfocused PRs
- Multiple unrelated changes
- > 500 lines changed
- Hard to review
```

### Commit Messages

```
✅ Good:
fix: resolve memory leak in chatflow execution

- Fixed unproper cleanup of chat history
- Added garbage collection hints
- Improved memory usage monitoring

❌ Bad:
fixed bug
update code
changes
```

### Branch Management

```
✅ Good:
feature/add-user-validation
bugfix/fix-api-endpoint
docs/update-readme

❌ Bad:
my-branch
fix
update
new-feature
```

---

## 🔧 TROUBLESHOOTING

### Issue 1: "There isn't anything to compare"

**Cause:** Branch not pushed to remote

**Solution:**

```bash
git push origin feature/your-branch-name
```

### Issue 2: "This branch is out-of-date"

**Cause:** Main branch has new commits

**Solution:**

```bash
# Merge latest main into your branch
git checkout main
git pull upstream main
git checkout feature/your-branch
git merge main

# Or rebase
git rebase main
```

### Issue 3: "Merge conflicts"

**Cause:** Same file changed in both branches

**Solution:**

```bash
# Resolve conflicts manually
git add <resolved-files>
git commit
git push origin feature/your-branch
```

### Issue 4: PR checks failing

**Cause:** Tests or linting failed

**Solution:**

```bash
# Run locally first
pnpm lint
pnpm test
pnpm build

# Fix issues
# Push again
git add .
git commit -m "fix: address CI failures"
git push origin feature/your-branch
```

---

## 📊 SUCCESS METRICS

### Your first PR should:

- [ ] Be approved within 1-2 days
- [ ] Have clear, descriptive title
- [ ] Include proper testing
- [ ] Follow code style guidelines
- [ ] Have good commit messages
- [ ] Close a real issue

### What to expect:

1. **First PR:** Might need some guidance
2. **Second PR:** More confident
3. **Third PR:** Expert level

---

## 🎯 NEXT STEPS

After your first PR:

1. **Celebrate!** 🎉
2. **Find next issue** - Look for "good first issue" labels
3. **Contribute regularly** - Build momentum
4. **Join discussions** - Help other contributors
5. **Review PRs** - Learn from others

---

## 📞 SUPPORT

### Stuck? Ask for help:

1. **Comment on your PR** - Ask reviewers
2. **Slack/Discord** - Ping team members
3. **GitHub Discussions** - Post questions
4. **Mentorship** - Ask for pair programming

### Resources:

- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://conventionalcommits.org/)
- [Writing Good PRs](https://github.com/blog/1943-how-to-write-the-perfect-pull-request)

---

## 🎉 CONGRATULATIONS!

You've completed your first contribution to Flowise!

**This is just the beginning.** Keep contributing, learning, and growing with the community.

**Welcome to the Flowise contributor family!** 👏

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
