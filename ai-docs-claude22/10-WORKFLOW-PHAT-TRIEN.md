# 10. Workflow Phát Triển

## Git Workflow

### Branch Strategy

```
main                    # Production-ready code
├── develop             # Development branch
│   ├── feature/xxx     # New features
│   ├── bugfix/xxx      # Bug fixes
│   └── hotfix/xxx      # Urgent production fixes
```

### Naming Convention

```bash
# Features
feature/add-new-chatmodel
feature/improve-canvas-performance

# Bug fixes
bugfix/fix-credential-encryption
bugfix/resolve-memory-leak

# Hotfixes
hotfix/critical-security-patch
```

### Workflow

```bash
# 1. Tạo branch mới từ develop
git checkout develop
git pull origin develop
git checkout -b feature/my-feature

# 2. Làm việc và commit
git add .
git commit -m "feat: add new feature"

# 3. Push và tạo PR
git push origin feature/my-feature
# Tạo Pull Request trên GitHub

# 4. Sau khi merge, xóa branch
git checkout develop
git pull origin develop
git branch -d feature/my-feature
```

## Commit Convention

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

| Type | Mô tả |
|------|-------|
| `feat` | Tính năng mới |
| `fix` | Sửa bug |
| `docs` | Thay đổi documentation |
| `style` | Format code (không thay đổi logic) |
| `refactor` | Refactor code |
| `perf` | Cải thiện performance |
| `test` | Thêm/sửa tests |
| `chore` | Maintenance tasks |

### Ví dụ

```bash
# Feature
git commit -m "feat(chatmodel): add support for Claude 3"

# Bug fix
git commit -m "fix(canvas): resolve node connection issue"

# Refactor
git commit -m "refactor(api): simplify credential service"

# Documentation
git commit -m "docs: update API documentation"
```

## Development Workflow

### 1. Setup Local Environment

```bash
# Clone repo
git clone https://github.com/FlowiseAI/Flowise.git
cd Flowise

# Install dependencies
pnpm install

# Build
pnpm build

# Start dev mode
pnpm dev
```

### 2. Making Changes

#### Backend Changes (packages/server)

```bash
# 1. Sửa code trong packages/server/src/

# 2. Dev mode tự động reload
# Nếu không, restart:
pnpm dev
```

#### Frontend Changes (packages/ui)

```bash
# 1. Sửa code trong packages/ui/src/

# 2. Vite HMR tự động reload
```

#### Component Changes (packages/components)

```bash
# 1. Sửa code trong packages/components/

# 2. PHẢI rebuild components
cd packages/components
pnpm build

# 3. Restart server để load components mới
```

### 3. Testing Changes

```bash
# Run all tests
pnpm test

# Run specific package tests
cd packages/server && pnpm test
cd packages/components && pnpm test

# E2E tests
cd packages/server && pnpm e2e
```

### 4. Code Quality

```bash
# Lint
pnpm lint

# Fix lint errors
pnpm lint-fix

# Format code
pnpm format
```

## Thêm Node Mới (Component)

### 1. Tạo Folder

```bash
mkdir -p packages/components/nodes/chatmodels/MyChatModel
```

### 2. Tạo File Node

```typescript
// packages/components/nodes/chatmodels/MyChatModel/MyChatModel.ts

import { INode, INodeData, INodeParams } from '../../../src/Interface'

class MyChatModel implements INode {
    label: string
    name: string
    type: string
    icon: string
    category: string
    description: string
    baseClasses: string[]
    inputs: INodeParams[]

    constructor() {
        this.label = 'My Chat Model'
        this.name = 'myChatModel'
        this.type = 'MyChatModel'
        this.icon = 'mychatmodel.svg'
        this.category = 'Chat Models'
        this.description = 'My custom chat model'
        this.baseClasses = ['BaseChatModel']
        this.inputs = [
            {
                label: 'API Key',
                name: 'apiKey',
                type: 'password',
                description: 'API key for authentication'
            },
            {
                label: 'Model Name',
                name: 'modelName',
                type: 'string',
                default: 'my-model-v1'
            },
            {
                label: 'Temperature',
                name: 'temperature',
                type: 'number',
                default: 0.7,
                optional: true
            }
        ]
    }

    async init(nodeData: INodeData): Promise<any> {
        const apiKey = nodeData.inputs?.apiKey as string
        const modelName = nodeData.inputs?.modelName as string
        const temperature = nodeData.inputs?.temperature as number

        // Initialize and return your chat model
        // return new MyChatModelClass({ apiKey, modelName, temperature })
    }
}

module.exports = { nodeClass: MyChatModel }
```

### 3. Thêm Icon

```bash
# Copy icon vào folder
cp mychatmodel.svg packages/components/nodes/chatmodels/MyChatModel/
```

### 4. Build và Test

```bash
# Rebuild components
cd packages/components
pnpm build

# Restart server
cd ../..
pnpm dev

# Kiểm tra node xuất hiện trong UI
```

## Thêm API Endpoint Mới

### 1. Tạo Route

```typescript
// packages/server/src/routes/myfeature/index.ts

import express from 'express'
import myfeatureController from '../../controllers/myfeature'

const router = express.Router()

router.get('/', myfeatureController.getAll)
router.get('/:id', myfeatureController.getById)
router.post('/', myfeatureController.create)
router.put('/:id', myfeatureController.update)
router.delete('/:id', myfeatureController.delete)

export default router
```

### 2. Tạo Controller

```typescript
// packages/server/src/controllers/myfeature/index.ts

import { Request, Response, NextFunction } from 'express'
import myfeatureService from '../../services/myfeature'

const getAll = async (req: Request, res: Response, next: NextFunction) => {
    try {
        const result = await myfeatureService.getAll()
        return res.json(result)
    } catch (error) {
        next(error)
    }
}

const getById = async (req: Request, res: Response, next: NextFunction) => {
    try {
        const { id } = req.params
        const result = await myfeatureService.getById(id)
        return res.json(result)
    } catch (error) {
        next(error)
    }
}

// ... other methods

export default {
    getAll,
    getById,
    create,
    update,
    delete
}
```

### 3. Tạo Service

```typescript
// packages/server/src/services/myfeature/index.ts

import { getRepository } from 'typeorm'
import { MyFeature } from '../../database/entities/MyFeature'

const getAll = async () => {
    const repository = getRepository(MyFeature)
    return await repository.find()
}

const getById = async (id: string) => {
    const repository = getRepository(MyFeature)
    return await repository.findOne({ where: { id } })
}

// ... other methods

export default {
    getAll,
    getById,
    create,
    update,
    delete
}
```

### 4. Register Route

```typescript
// packages/server/src/routes/index.ts

import myfeatureRouter from './myfeature'

// Thêm vào danh sách routes
router.use('/myfeature', myfeatureRouter)
```

## Database Migration

### Tạo Entity Mới

```typescript
// packages/server/src/database/entities/MyFeature.ts

import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn } from 'typeorm'

@Entity()
export class MyFeature {
    @PrimaryGeneratedColumn('uuid')
    id: string

    @Column()
    name: string

    @Column({ type: 'text', nullable: true })
    description: string

    @CreateDateColumn()
    createdDate: Date
}
```

### Generate Migration

```bash
cd packages/server

# Generate migration
pnpm typeorm:migration-generate -- -n AddMyFeature

# Run migration
pnpm typeorm:migration-run
```

## Code Review Checklist

### Trước khi tạo PR

- [ ] Code đã được test locally
- [ ] Không có lint errors (`pnpm lint`)
- [ ] Commit messages theo convention
- [ ] Không commit secrets hoặc .env files
- [ ] Documentation đã được cập nhật (nếu cần)

### Review Points

- [ ] Logic đúng và hiệu quả
- [ ] Error handling đầy đủ
- [ ] Không có security vulnerabilities
- [ ] Code readable và maintainable
- [ ] Tests đã được thêm (nếu cần)

## Debugging Tips

### Backend

```typescript
// Thêm logs
import logger from '../utils/logger'

logger.debug('Debug message', { data: someData })
logger.info('Info message')
logger.error('Error message', error)
```

### Frontend

```javascript
// Console logs
console.log('Data:', data)
console.table(arrayData)

// React DevTools
// Redux DevTools
```

### Database

```bash
# SQLite - xem database
sqlite3 ~/.flowise/database.sqlite
.tables
SELECT * FROM chat_flow LIMIT 5;

# PostgreSQL
psql -U flowise -d flowise
\dt
SELECT * FROM chat_flow LIMIT 5;
```

## Useful Scripts

```bash
# Clean everything
pnpm clean

# Nuclear clean (remove node_modules)
pnpm nuke

# Rebuild from scratch
pnpm nuke && pnpm install && pnpm build

# Check outdated packages
pnpm outdated

# Update packages
pnpm update
```

## Resources

- **GitHub Issues**: https://github.com/FlowiseAI/Flowise/issues
- **Discord**: https://discord.gg/flowise
- **Documentation**: https://docs.flowiseai.com
- **Contributing Guide**: CONTRIBUTING.md trong repo

---

Chúc bạn onboarding thành công và có những đóng góp tuyệt vời cho dự án!
