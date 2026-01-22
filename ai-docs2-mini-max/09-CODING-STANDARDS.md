# 09-CODING-STANDARDS.md - Tiêu Chuẩn Code Của Dự Án

## Mục lục

- [TypeScript Guidelines](#typescript-guidelines)
- [React Guidelines](#react-guidelines)
- [Backend Guidelines](#backend-guidelines)
- [Styling](#styling)
- [Comments](#comments)
- [Naming Conventions](#naming-conventions)

---

## TypeScript Guidelines

### Type Definitions

```typescript
// ✅ Good - Explicit types
interface User {
    id: string
    name: string
    email: string
}

const getUser = (id: string): Promise<User> => {
    return db.getUser(id)
}

// ❌ Bad - Implicit any
const getUser = (id) => {
    return db.getUser(id)
}
```

### Avoid `any`

```typescript
// ✅ Good - Specific type
interface ChatMessage {
    id: string
    content: string
    role: 'user' | 'assistant'
}

// ❌ Bad - Using any
interface ChatMessage {
    id: any
    content: any
}
```

### Use Type Guards

```typescript
// ✅ Good - Type guard
const isUser = (obj: unknown): obj is User => {
    return typeof obj === 'object' && obj !== null && 'id' in obj
}

// Usage
if (isUser(data)) {
    console.log(data.id) // TypeScript knows it's User
}
```

---

## React Guidelines

### Functional Components

```typescript
// ✅ Good - Functional component
import { useState, useEffect } from 'react'
import PropTypes from 'prop-types'

interface Props {
  title: string
  onSave: (data: any) => void
}

const MyComponent: React.FC<Props> = ({ title, onSave }) => {
  const [state, setState] = useState('')

  useEffect(() => {
    // Effect logic
  }, [state])

  return <div>{title}</div>
}

MyComponent.propTypes = {
  title: PropTypes.string.isRequired,
  onSave: PropTypes.func.isRequired
}

export default MyComponent
```

### Use Hooks Properly

```typescript
// ✅ Good - Proper hooks usage
const useData = (id: string) => {
    const [data, setData] = useState<Data | null>(null)
    const [loading, setLoading] = useState(true)

    useEffect(() => {
        const fetchData = async () => {
            const result = await api.getData(id)
            setData(result)
            setLoading(false)
        }
        fetchData()
    }, [id])

    return { data, loading }
}
```

---

## Backend Guidelines

### Error Handling

```typescript
// ✅ Good - Proper error handling
import { StatusCodes } from 'http-status-codes'
import { InternalFlowiseError } from '../errors/internalFlowiseError'
import { getErrorMessage } from '../errors/utils'

const getChatflow = async (id: string) => {
    try {
        const chatflow = await repository.findOne({ where: { id } })
        if (!chatflow) {
            throw new InternalFlowiseError(StatusCodes.NOT_FOUND, `Chatflow with id ${id} not found`)
        }
        return chatflow
    } catch (error) {
        throw new InternalFlowiseError(StatusCodes.INTERNAL_SERVER_ERROR, `Failed to get chatflow: ${getErrorMessage(error)}`)
    }
}
```

### Async/Await

```typescript
// ✅ Good - Proper async/await
const processChatflow = async (data: any) => {
    try {
        const validated = await validateInput(data)
        const result = await saveToDatabase(validated)
        return result
    } catch (error) {
        logger.error('Processing failed', { error })
        throw error
    }
}

// ❌ Bad - Not handling errors
const processChatflow = async (data: any) => {
    const validated = await validateInput(data) // Could throw
    const result = await saveToDatabase(validated) // Could throw
    return result
}
```

---

## Styling

### Prettier Configuration

```json
{
    "printWidth": 140,
    "singleQuote": true,
    "jsxSingleQuote": true,
    "trailingComma": "none",
    "tabWidth": 4,
    "semi": false,
    "endOfLine": "auto"
}
```

### CSS-in-JS (MUI)

```typescript
// ✅ Good - Using MUI sx prop
<Box
  sx={{
    p: 2,
    bgcolor: 'background.paper',
    '&:hover': {
      bgcolor: 'action.hover'
    }
  }}
>
  Content
</Box>
```

---

## Comments

### When to Comment

```typescript
// ✅ Good - Complex logic
// Calculate total price including tax and discount
const totalPrice = basePrice * (1 - discountRate) * (1 + taxRate)

// ✅ Good - Workaround explanation
// TODO: Remove this workaround when upstream bug is fixed
// Reference: https://github.com/org/repo/issues/123
const result = workaroundFunction()

// ❌ Bad - Obvious comments
// Increment counter by one
counter++
```

---

## Naming Conventions

| Type       | Convention                 | Example                                   |
| ---------- | -------------------------- | ----------------------------------------- |
| Variables  | camelCase                  | `chatMessage`, `isValid`                  |
| Constants  | UPPER_SNAKE_CASE           | `MAX_RETRY_COUNT`                         |
| Interfaces | PascalCase with `I` prefix | `IChatFlow`, `INodeParams`                |
| Classes    | PascalCase                 | `InternalFlowiseError`, `ChatFlowService` |
| Functions  | camelCase                  | `getChatflow`, `saveMessage`              |
| Files      | kebab-case                 | `chat-flow.service.ts`                    |
| Components | PascalCase                 | `ChatInterface.tsx`                       |

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
