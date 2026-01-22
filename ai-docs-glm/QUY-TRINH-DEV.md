# Quy Trình Development Flowise

Tài liệu này mô tả quy trình phát triển và best practices khi làm việc với dự án Flowise.

## 📋 Mục Lục

- [Quy trình Development](#quy-trình-development)
- [Git Workflow](#git-workflow)
- [Code Style & Best Practices](#code-style--best-practices)
- [Testing Guidelines](#testing-guidelines)
- [Code Review Process](#code-review-process)
- [Debugging Tips](#debugging-tips)
- [Performance Tips](#performance-tips)

---

## Quy trình Development

### 1. Khởi tạo task mới

```bash
# 1. Tạo feature branch từ main/main development branch
git checkout main
git pull origin main
git checkout -b feature/your-feature-name

# 2. Hoặc bugfix branch
git checkout -b bugfix/your-bugfix-name
```

### 2. Development cycle

```
┌─────────────┐
│   Coding    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Linting    │◄──── pnpm lint
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  Testing    │◄──── pnpm test
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Build     │◄──── pnpm build
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Commit    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    Push     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    PR       │
└─────────────┘
```

### 3. Quy trình chi tiết

#### Step 1: Chọn task từ backlog

- Check GitHub Issues hoặc Jira/Trello
- Assign task cho bản thân
- Đảm bảo hiểu rõ requirements

#### Step 2: Tạo branch

```bash
# Naming conventions:
# - Feature: feature/description
# - Bugfix: bugfix/description
# - Hotfix: hotfix/description

# Examples:
git checkout -b feature/add-ollama-support
git checkout -b bugfix/memory-leak-in-chatflow
git checkout -b hotfix/security-patch
```

#### Step 3: Development

```bash
# Chạy dev servers
pnpm dev

# Terminal 1: Backend (localhost:3000)
# Terminal 2: Frontend (localhost:8080)
```

#### Step 4: Lint & Format

**Sau mỗi commit hoặc trước push**:

```bash
# Check linting
pnpm lint

# Fix linting issues
pnpm lint-fix

# Format code
pnpm format
```

#### Step 5: Run tests

```bash
# Run all tests
pnpm test

# Run tests cho specific package
cd packages/server && pnpm test
cd packages/components && pnpm test

# Run single test file
cd packages/server && npx jest test/index.test.ts --no-coverage

# Run tests in watch mode
cd packages/components && pnpm test:watch
```

#### Step 6: Build

```bash
# Build tất cả packages
pnpm build

# Build individual package
pnpm --filter server build
pnpm --filter ui build
pnpm --filter components build
```

#### Step 7: Commit

```bash
# Add files
git add .

# Commit với descriptive message
git commit -m "feat: add ollama LLM node support

- Add Ollama node implementation
- Support for local models
- Add documentation

Closes #123"
```

#### Step 8: Push & Create PR

```bash
# Push branch
git push -u origin feature/add-ollama-support

# Tạo Pull Request trên GitHub
# Title: feat: add ollama LLM node support
# Description: Mô tả chi tiết changes
# Link to issue: Closes #123
```

---

## Git Workflow

### Branch naming

| Loại branch | Format                  | Ví dụ                            |
| ----------- | ----------------------- | -------------------------------- |
| Feature     | `feature/<description>` | `feature/add-google-search-tool` |
| Bugfix      | `bugfix/<description>`  | `bugfix/fix-memory-leak`         |
| Hotfix      | `hotfix/<description>`  | `hotfix/security-patch`          |
| Release     | `release/<version>`     | `release/v1.0.0`                 |

### Commit message convention

Sử dụng **Conventional Commits**:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Test additions/modifications
- `chore`: Maintenance tasks
- `ci`: CI/CD changes

**Examples**:

```
feat(llms): add anthropic claude 3 support

- Add Claude 3 Opus, Sonnet, Haiku models
- Update API integration
- Add model parameter options

Closes #456
```

```
fix(chatflow): resolve memory leak in chatflow execution

- Fix unproper cleanup of chat history
- Optimize memory usage
- Add tests for edge cases

Fixes #789
```

### Pull Request process

#### PR Checklist

- [ ] Code follows project style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] No linting errors: `pnpm lint`
- [ ] All tests passing: `pnpm test`
- [ ] Build successful: `pnpm build`
- [ ] PR description clearly explains changes
- [ ] Linked to relevant issue

#### PR Template

```markdown
## Description

Brief description of changes

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issue

Closes #123

## Testing

- [ ] Unit tests
- [ ] Integration tests
- [ ] Manual testing

## Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
```

---

## Code Style & Best Practices

### TypeScript/JavaScript

#### Type definitions

```typescript
// ✅ Good - Explicit types
interface INode {
    id: string
    name: string
    version: number
}

// ❌ Bad - Implicit any
const node = { id: 1, name: 'test' }
```

#### Error handling

```typescript
// ✅ Good - Proper error handling
try {
    const result = await service.execute(data)
    return result
} catch (error) {
    throw new InternalFlowiseError(StatusCodes.INTERNAL_SERVER_ERROR, `Failed to execute: ${getErrorMessage(error)}`)
}

// ❌ Bad - Silent failures
try {
    await service.execute(data)
} catch (error) {
    console.error(error) // Throwing error
}
```

#### Async/await

```typescript
// ✅ Good - Proper async handling
async function processData() {
    try {
        const data = await fetchData()
        const result = await transformData(data)
        return result
    } catch (error) {
        handleError(error)
        throw error
    }
}

// ❌ Bad - Callback hell
function processData(callback) {
    fetchData((data) => {
        transformData(data, (result) => {
            callback(result)
        })
    })
}
```

### React Components

#### Component structure

```jsx
// ✅ Good - Clear component structure
import { useState, useEffect } from 'react'
import PropTypes from 'prop-types'

const MyComponent = ({ prop1, prop2 }) => {
    const [state1, setState1] = useState()
    const [state2, setState2] = useState()

    useEffect(() => {
        // Effect logic
    }, [state1])

    const handleClick = () => {
        // Handler logic
    }

    return <div onClick={handleClick}>...</div>
}

MyComponent.propTypes = {
    prop1: PropTypes.string.isRequired,
    prop2: PropTypes.number
}

export default MyComponent
```

#### State management

```jsx
// ✅ Good - Use Redux for global state
import { useSelector, useDispatch } from 'react-redux'
import { updateNode } from '@/store/reducers/canvasReducer'

const NodeEditor = ({ nodeId }) => {
    const dispatch = useDispatch()
    const node = useSelector((state) => state.canvas.nodes.find((n) => n.id === nodeId))

    const handleChange = (newData) => {
        dispatch(updateNode({ nodeId, data: newData }))
    }

    return <div>...</div>
}

// ❌ Bad - Props drilling for deep components
const App = () => {
    const [nodes, setNodes] = useState([])
    return <Canvas nodes={nodes} setNodes={setNodes} />
}
```

### Backend API

#### Controller structure

```typescript
// ✅ Good - Controller delegates to service
import { Request, Response } from 'express'
import chatflowService from '../../services/chatflow'

const createChatflow = async (req: Request, res: Response) => {
    try {
        const chatflow = await chatflowService.createChatflow(req.body)
        res.status(StatusCodes.CREATED).json(chatflow)
    } catch (error) {
        res.status(StatusCodes.INTERNAL_SERVER_ERROR).json({
            error: getErrorMessage(error)
        })
    }
}

export default { createChatflow }
```

#### Service structure

```typescript
// ✅ Good - Service contains business logic
import { InternalFlowiseError } from '../../errors/internalFlowiseError'
import { getErrorMessage } from '../../errors/utils'

const createChatflow = async (data: any) => {
    try {
        // Validation
        if (!data.name) {
            throw new InternalFlowiseError(StatusCodes.BAD_REQUEST, 'Chatflow name is required')
        }

        // Business logic
        const chatflow = new ChatFlowEntity()
        chatflow.name = data.name
        chatflow.flowData = data.flowData

        // Save to database
        await getRepository(ChatFlowEntity).save(chatflow)

        return chatflow
    } catch (error) {
        throw new InternalFlowiseError(StatusCodes.INTERNAL_SERVER_ERROR, `Failed to create chatflow: ${getErrorMessage(error)}`)
    }
}

export default { createChatflow }
```

---

## Testing Guidelines

### Test structure

```typescript
describe('ChatflowService', () => {
    describe('createChatflow', () => {
        it('should create chatflow successfully', async () => {
            // Arrange
            const mockData = { name: 'Test Chatflow', flowData: '{}' }

            // Act
            const result = await chatflowService.createChatflow(mockData)

            // Assert
            expect(result).toBeDefined()
            expect(result.name).toBe(mockData.name)
        })

        it('should throw error when name is missing', async () => {
            // Arrange
            const mockData = { name: '', flowData: '{}' }

            // Act & Assert
            await expect(chatflowService.createChatflow(mockData)).rejects.toThrow('Chatflow name is required')
        })
    })
})
```

### Running tests

```bash
# All tests
pnpm test

# Server tests
cd packages/server && pnpm test

# Single test file
cd packages/server && npx jest test/index.test.ts --no-coverage

# Watch mode
cd packages/components && pnpm test:watch

# With coverage
cd packages/components && pnpm test:coverage
```

### Test best practices

- Write tests for new features
- Update tests when modifying existing code
- Aim for >80% code coverage
- Mock external dependencies (API calls, database)
- Use descriptive test names

---

## Code Review Process

### Reviewer responsibilities

1. **Review checklist**:
    - Code follows style guidelines
    - Logic is correct and efficient
    - Tests are adequate
    - Documentation is updated
    - No security vulnerabilities
    - Performance considerations

2. **Providing feedback**:
    - Be constructive and specific
    - Explain the "why" behind suggestions
    - Offer code examples if possible
    - Be respectful

3. **Approval**:
    - Only approve when all major issues are resolved
    - Request changes if necessary
    - Leave comments for suggestions

### Author responsibilities

1. **Before submitting**:
    - Self-review your code
    - Run tests and linter
    - Update documentation
    - Write a clear PR description

2. **After review**:
    - Address all comments
    - Clarify misunderstandings
    - Update tests if needed
    - Keep the reviewer updated

---

## Debugging Tips

### Backend debugging

```bash
# Enable debug logs
export DEBUG=*

# Run with inspect mode
node --inspect dist/index.js
```

### Frontend debugging

1. **Browser DevTools**:
    - Console logs
    - Network tab for API calls
    - React DevTools for component inspection
    - Redux DevTools for state management

2. **VS Code debugging**:
    - Set breakpoints
    - Use debug console
    - Inspect variables

### Common issues

1. **Hot module replacement not working**:

    ```bash
    rm -rf node_modules/.vite
    pnpm dev
    ```

2. **Type errors**:

    ```bash
    npx tsc --noEmit
    ```

3. **Build errors**:
    ```bash
    export NODE_OPTIONS="--max-old-space-size=4096"
    pnpm build
    ```

---

## Performance Tips

### Backend

1. Use async/await properly
2. Implement caching for expensive operations
3. Use database indexes
4. Optimize queries
5. Use connection pooling

### Frontend

1. Lazy load routes
2. Use React.memo for expensive components
3. Implement virtual scrolling for long lists
4. Debounce search inputs
5. Optimize bundle size

---

## Commands Reference

```bash
# Development
pnpm dev              # Run dev servers
pnpm start            # Run production servers

# Build
pnpm build            # Build all packages
pnpm --filter <pkg> build  # Build specific package

# Linting
pnpm lint             # Check linting
pnpm lint-fix         # Fix linting issues
pnpm format           # Format code

# Testing
pnpm test             # Run all tests
pnpm test:watch       # Run tests in watch mode
pnpm test:coverage    # Run tests with coverage

# Clean
pnpm clean            # Clean build artifacts
pnpm nuke             # Remove node_modules

# Database
pnpm typeorm migration:run
pnpm typeorm migration:revert
pnpm typeorm migration:generate -n MyMigration
```

---

## Next Steps

- [AGENTS.md](../AGENTS.md) - Coding guidelines for agents
- [BACKEND-DEEP-DIVE.md](./BACKEND-DEEP-DIVE.md) - Deep dive backend
- [FRONTEND-DEEP-DIVE.md](./FRONTEND-DEEP-DIVE.md) - Deep dive frontend

---

_Bài viết cập nhật lần cuối: 2025-01-22_
