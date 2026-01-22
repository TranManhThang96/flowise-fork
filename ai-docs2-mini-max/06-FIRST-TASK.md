# 06-FIRST-TASK.md - Hướng Dẫn Hoàn Thành Task Đầu Tiên

## Mục lục

- [Giới thiệu](#giới-thiệu)
- [Chọn task](#chọn-task)
- [Bước 1: Fork và Clone](#bước-1-fork-và-clone)
- [Bước 2: Tạo branch](#bước-2-tạo-branch)
- [Bước 3: Phân tích task](#bước-3-phân-tích-task)
- [Bước 4: Implement](#bước-4-implement)
- [Bước 5: Testing](#bước-5-testing)
- [Bước 6: Commit và Push](#bước-6-commit-và-push)
- [Bước 7: Tạo Pull Request](#bước-7-tạo-pull-request)
- [Bước 8: Code Review](#bước-8-code-review)
- [Mẫu Pull Request](#mẫu-pull-request)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

---

## Giới thiệu

Tài liệu này hướng dẫn bạn hoàn thành **task đầu tiên** trong dự án Flowise. Chúng ta sẽ đi qua toàn bộ quy trình từ fork repository đến khi PR được merge.

### Task mẫu cho người mới

Các task phù hợp cho người mới:

- Fix typo trong documentation
- Thêm unit test cho feature nhỏ
- Refactor một function nhỏ
- Thêm validation cho input
- Cải thiện error message
- Thêm log message

---

## Chọn task

### Cách tìm task phù hợp

**1. GitHub Issues**

- Truy cập: https://github.com/FlowiseAI/Flowise/issues
- Filter labels:
    - `good first issue` - Task dễ cho người mới
    - `bug` - Fix bugs
    - `enhancement` - Cải tiến features
    - `documentation` - Cải thiện docs

**2. Trong dự án**

- Hỏi tech lead hoặc mentor
- Xem backlog của team
- Chọn task phù hợp với kỹ năng

**3. Task mẫu đề xuất**

```
┌─────────────────────────────────────────────────────────────────┐
│                   GỢI Ý TASK CHO NGƯỜI MỚI                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  📝 Documentation Task:                                         │
│     • Fix typo trong README                                     │
│     • Cải thiện error message                                   │
│     • Thêm comments vào code phức tạp                          │
│                                                                  │
│  🧪 Testing Task:                                               │
│     • Thêm unit test cho function đơn giản                     │
│     • Thêm integration test cho API endpoint                    │
│     • Tăng coverage cho module nhỏ                              │
│                                                                  │
│  🔧 Refactoring Task:                                           │
│     • Rename biến cho rõ ràng hơn                              │
│     • Extract function từ function lớn                          │
│     • Simplify conditional logic                                │
│                                                                  │
│  ✨ Enhancement Task:                                           │
│     • Thêm input validation                                     │
│     • Cải thiện error handling                                  │
│     • Thêm default values                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Bước 1: Fork và Clone

### Fork repository

1. Truy cập: https://github.com/FlowiseAI/Flowise
2. Click **Fork** button (góc trên bên phải)
3. Chọn account của bạn
4. Đợi fork hoàn tất

### Clone về máy

```bash
# Di chuyển đến thư mục làm việc
cd ~/projects

# Clone fork của bạn
git clone https://github.com/YOUR_USERNAME/Flowise.git

# Di chuyển vào thư mục dự án
cd Flowise

# Thêm upstream remote
git remote add upstream https://github.com/FlowiseAI/Flowise.git

# Verify remotes
git remote -v

# Output:
# origin    https://github.com/YOUR_USERNAME/Flowise.git (fetch)
# origin    https://github.com/YOUR_USERNAME/Flowise.git (push)
# upstream  https://github.com/FlowiseAI/Flowise.git (fetch)
# upstream  https://github.com/FlowiseAI/Flowise.git (push)
```

### Sync với upstream (nếu cần)

```bash
# Lấy latest code
git fetch upstream

# Checkout main và merge
git checkout main
git merge upstream/main

# Push về fork của bạn
git push origin main
```

---

## Bước 2: Tạo branch

### Tạo feature branch

```bash
# Checkout main
git checkout main

# Tạo branch mới
git checkout -b feature/your-feature-name

# Hoặc bugfix branch
git checkout -b bugfix/fix-typo-in-readme

# Hoặc task cụ thể
git checkout -b task/add-validation-to-chatflow
```

### Branch naming conventions

```
┌─────────────────────────────────────────────────────────────────┐
│                    BRANCH NAMING                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  feature/<description>       # New feature                      │
│  bugfix/<description>        # Bug fix                          │
│  chore/<description>         # Maintenance task                 │
│  docs/<description>          # Documentation update             │
│  test/<description>          # Test update                      │
│  refactor/<description>      # Code refactoring                 │
│                                                                  │
│  Examples:                                                      │
│  ├── feature/add-ollama-support                                 │
│  ├── bugfix/fix-memory-leak-in-chatflow                         │
│  ├── docs/update-readme-typo                                    │
│  ├── test/add-unit-test-for-validator                           │
│  └── refactor/improve-error-handling                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Bước 3: Phân tích task

### Hiểu yêu cầu

```markdown
## Ví dụ: Fix typo trong README

### Yêu cầu

- Tìm typo trong file README.md
- Sửa typo
- Test thay đổi

### Cách thực hiện

1. Mở README.md
2. Tìm kiếm typo
3. Sửa
4. Verify
```

### Tìm files liên quan

```bash
# Tìm files liên quan đến task
git log --oneline --all | grep -i "related-keyword"

# Tìm trong codebase
grep -r "keyword" --include="*.ts" --include="*.tsx" .

# Xem recent changes
git log --oneline -20
```

### Phân tích code hiện tại

```bash
# Xem code hiện tại
cat packages/server/src/services/nodes/index.ts

# Tìm hiểu structure
ls -la packages/server/src/services/

# Xem tests hiện tại
ls -la packages/server/test/
```

---

## Bước 4: Implement

### Setup môi trường

```bash
# Đảm bảo đang trên branch mới
git checkout feature/your-feature-name

# Sync với latest main
git fetch upstream
git merge upstream/main

# Install dependencies
pnpm install

# Build (nếu cần)
pnpm build
```

### Thực hiện thay đổi

**Ví dụ 1: Sửa typo trong README**

```bash
# Mở file
code README.md

# Tìm và sửa typo
# "Flowise is awsome" -> "Flowise is awesome"

# Save file
```

**Ví dụ 2: Thêm unit test**

```typescript
// File: packages/components/src/validator.test.ts

// Thêm test case mới
describe('validateMimeTypeAndExtensionMatch', () => {
    it('should pass validation for matching MIME type and extension', () => {
        expect(() => {
            validateMimeTypeAndExtensionMatch('document.txt', 'text/plain')
        }).not.toThrow()
    })
})
```

**Ví dụ 3: Thêm validation**

```typescript
// File: packages/server/src/services/chatflow/createChatflow.ts

// Thêm validation
const validateChatflowData = (data: any) => {
    if (!data.name) {
        throw new InternalFlowiseError(StatusCodes.BAD_REQUEST, 'Chatflow name is required')
    }

    if (data.name.length > 100) {
        throw new InternalFlowiseError(StatusCodes.BAD_REQUEST, 'Chatflow name must be less than 100 characters')
    }
}
```

### Chạy linter

```bash
# Check linting
pnpm lint

# Fix automatically
pnpm lint-fix

# Format code
pnpm format
```

---

## Bước 5: Testing

### Chạy tests

```bash
# Chạy tất cả tests
pnpm test

# Chạy tests cho package cụ thể
cd packages/server && pnpm test
cd packages/components && pnpm test

# Chạy một test file
cd packages/server && npx jest test/index.test.ts --no-coverage

# Chạy test với verbose
cd packages/components && npx jest src/validator.test.ts --verbose
```

### Manual testing

```bash
# Build project
pnpm build

# Start backend
pnpm start

# Test API endpoint
curl http://localhost:3000/api/v1/ping

# Hoặc test trong browser
# http://localhost:8080
```

### Verify thay đổi

```bash
# Xem thay đổi
git diff

# Xem status
git status

# Xem files đã thay đổi
git diff --name-only
```

---

## Bước 6: Commit và Push

### Tạo commit

```bash
# Xem thay đổi
git diff

# Stage files
git add .

# Viết commit message
git commit -m "fix: correct typo in README.md

- Changed 'awsome' to 'awesome' in the main description
- Updated README.md line 42

Closes #123"
```

### Commit message format

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**

- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes
- `refactor` - Code refactoring
- `test` - Test additions/modifications
- `chore` - Maintenance tasks

**Ví dụ:**

```
fix(chatflow): validate chatflow name length

- Add validation to ensure chatflow name is less than 100 characters
- Return 400 Bad Request if validation fails

Fixes #456
```

### Push lên remote

```bash
# Push branch lên fork của bạn
git push origin feature/your-feature-name
```

---

## Bước 7: Tạo Pull Request

### Tạo PR trên GitHub

1. Truy cập fork của bạn: https://github.com/YOUR_USERNAME/Flowise
2. Click **Compare & pull request** button
3. Điền thông tin PR

### Mẫu PR title

```
<type>: <short description>

Examples:
fix: correct typo in README.md
feat: add validation for chatflow name
docs: update installation guide
test: add unit test for validator
```

### PR Description template

```markdown
## Summary

Mô tả ngắn gọn thay đổi

## Changes Made

- Change 1
- Change 2
- Change 3

## Related Issue

Closes #123

## Testing

- [ ] Unit tests pass
- [ ] Manual testing completed
- [ ] Linting passed

## Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
```

---

## Bước 8: Code Review

### Sau khi tạo PR

1. Đợi reviewer feedback
2. Nhận xét constructive
3. Thực hiện changes nếu cần
4. Reply comments

### Xử lý feedback

```markdown
## Reviewer Comment

> Consider using a more descriptive variable name

## Your Response

Thanks for the feedback! I've updated the variable name to be more descriptive.
```

### Thực hiện changes sau review

```bash
# Thực hiện changes
code packages/server/src/file.ts

# Commit changes
git add .
git commit -m "fix: address PR feedback

- Renamed variable to be more descriptive
- Added error handling for edge case

Ref: PR #123 comments"

# Push
git push origin feature/your-feature-name
```

### Merge PR

Sau khi PR được approved:

1. Merge vào main branch
2. Xóa feature branch (local và remote)
3. Sync fork với upstream

```bash
# Xóa local branch
git checkout main
git branch -d feature/your-feature-name

# Xóa remote branch
git push origin --delete feature/your-feature-name

# Sync fork với upstream
git fetch upstream
git merge upstream/main
git push origin main
```

---

## Mẫu Pull Request

### Ví dụ 1: Bug Fix

```markdown
## Summary

Fix typo in the README.md file that incorrectly states "Flowise is awsome" instead of "Flowise is awesome".

## Changes Made

- Changed "awsome" to "awesome" on line 42 of README.md

## Related Issue

None (found during code review)

## Testing

- [x] Verified the change in the file
- [x] No tests needed for documentation fix

## Checklist

- [x] Code follows style guidelines
- [x] Self-review completed
- [x] No linting issues
- [x] Documentation updated
```

### Ví dụ 2: Feature Enhancement

```markdown
## Summary

Add validation for chatflow name to ensure it doesn't exceed 100 characters.

## Changes Made

- Added `validateChatflowName` function in `packages/server/src/services/chatflow/validate.ts`
- Updated `createChatflow` and `updateChatflow` services to use validation
- Added unit tests for the validation function
- Updated error messages to be more descriptive

## Related Issue

Closes #456

## Testing

- [x] Unit tests pass
- [x] Manual testing completed
- [x] Tested with long names (>100 chars)
- [x] Tested with empty names
- [x] Linting passed

## Checklist

- [x] Code follows style guidelines
- [x] Self-review completed
- [x] Comments added for complex logic
- [x] Documentation updated
- [x] Tests added/updated

## Screenshots (nếu có)

N/A
```

### Ví dụ 3: Test Addition

```markdown
## Summary

Add unit tests for the `validateMimeTypeAndExtensionMatch` function in the components package.

## Changes Made

- Added test cases for valid filename/MIME type combinations
- Added test cases for invalid filename/MIME type combinations
- Added test cases for path traversal detection
- Added test cases for unsupported MIME types

## Related Issue

Part of #789 - Increase test coverage

## Testing

- [x] All tests pass
- [x] Test coverage increased from 60% to 85%
- [x] Linting passed

## Checklist

- [x] Code follows style guidelines
- [x] Self-review completed
- [x] Comments added for complex tests
- [x] Documentation updated

## Test Results
```

Test Suites: 1 passed, 1 total
Tests: 15 passed, 15 total
Time: 2.345s

```

```

---

## Checklist hoàn thành task

```
┌─────────────────────────────────────────────────────────────────┐
│                 TASK COMPLETION CHECKLIST                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  📋 Preparation                                                  │
│  ├── [ ] Fork repository                                        │
│  ├── [ ] Clone về máy                                           │
│  ├── [ ] Tạo feature branch                                     │
│  └── [ ] Sync với upstream                                      │
│                                                                  │
│  🔍 Analysis                                                     │
│  ├── [ ] Hiểu yêu cầu task                                      │
│  ├── [ ] Tìm files liên quan                                    │
│  └── [ ] Phân tích code hiện tại                                │
│                                                                  │
│  💻 Implementation                                               │
│  ├── [ ] Thực hiện thay đổi                                     │
│  ├── [ ] Chạy linter                                            │
│  └── [ ] Format code                                            │
│                                                                  │
│  🧪 Testing                                                      │
│  ├── [ ] Chạy unit tests                                        │
│  ├── [ ] Manual testing (nếu cần)                               │
│  └── [ ] Verify thay đổi                                        │
│                                                                  │
│  📤 Submission                                                   │
│  ├── [ ] Commit changes                                         │
│  ├── [ ] Push lên remote                                        │
│  ├── [ ] Tạo Pull Request                                       │
│  └── [ ] Mô tả PR đầy đủ                                        │
│                                                                  │
│  ✅ Review                                                       │
│  ├── [ ] Phản hồi reviewer                                      │
│  ├── [ ] Thực hiện changes (nếu cần)                            │
│  └── [ ] PR merged!                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tài liệu liên quan

### Tài liệu trong ai-docs2s

| File                                               | Mô tả                    |
| -------------------------------------------------- | ------------------------ |
| [08-GIT-WORKFLOW.md](./08-GIT-WORKFLOW.md)         | Chi tiết về Git workflow |
| [09-CODING-STANDARDS.md](./09-CODING-STANDARDS.md) | Coding standards         |
| [07-DEBUGGING.md](./07-DEBUGGING.md)               | Debugging guide          |

### Tài liệu bên ngoài

- [Git Handbook](https://guides.github.com/introduction/git-handbook/)
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)
- [Writing Good Commit Messages](https://chris.beams.io/posts/git-commit/)

---

## 🎉 Chúc mừng!

Bạn đã hoàn thành task đầu tiên!

Đây là bước đầu tiên trong hành trình đóng góp cho Flowise. Hãy tiếp tục với các task tiếp theo và phát triển kỹ năng của bạn.

---

## 🔜 Bước tiếp theo

Tiếp tục với tài liệu tiếp theo:

**[07-DEBUGGING.md](./07-DEBUGGING.md)** → Cách debug ứng dụng

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
