# 09-CODING-STANDARDS - TIÊU CHUẨN CODE

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ viết code theo chuẩn của Flowise.

**Thời gian ước tính: 10 phút**

---

## 📋 QUICK CHECKLIST

- [ ] TypeScript types everywhere
- [ ] No `any` types
- [ ] Descriptive variable names
- [ ] Consistent formatting (Prettier)
- [ ] Error handling with try/catch
- [ ] Meaningful commit messages
- [ ] Tests for new features

---

## 🔷 TYPESCRIPT GUIDELINES

### Use Explicit Types

```typescript
// ✅ Good
interface User {
    id: string
    name: string
    email: string
    createdAt: Date
}

const getUser = (id: string): Promise<User> => {
    return db.findUser(id)
}

// ❌ Bad
const getUser = (id) => {
    return db.findUser(id)
}
```

### Avoid `any`

```typescript
// ✅ Good
const validateEmail = (email: string): boolean => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    return emailRegex.test(email)
}

// ❌ Bad
const validateEmail = (email: any): boolean => {
    return email.includes('@')
}
```

### Use Type Guards

```typescript
// ✅ Good
const isUser = (obj: unknown): obj is User => {
    return typeof obj === 'object' && obj !== null && 'id' in obj && 'email' in obj
}

if (isUser(data)) {
    console.log(data.email) // TypeScript knows it's User
}
```

---

## ⚛️ REACT GUIDELINES

### Functional Components

```typescript
// ✅ Good
interface Props {
  title: string
  onClick: () => void
}

const Button: React.FC<Props> = ({ title, onClick }) => {
  return (
    <button onClick={onClick}>
      {title}
    </button>
  )
}

Button.propTypes = {
  title: PropTypes.string.isRequired,
  onClick: PropTypes.func.isRequired
}

// ❌ Bad
const Button = ({ title, onClick }) => {
  return <button onClick={onClick}>{title}</button>
}
```

### Hooks Usage

```typescript
// ✅ Good
const useUserData = (userId: string) => {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(false)

  useEffect(() => {
    const fetchUser = async () => {
      setLoading(true)
      const data = await api.getUser(userId)
      setUser(data)
      setLoading(false)
    }
    fetchUser()
  }, [userId])

  return { user, loading }
}

// ❌ Bad
const UserComponent = ({ userId }) => {
  const [user, setUser] = useState()

  useEffect(() => {
    api.getUser(userId).then(setUser)
  }, [userId])

  return <div>{user?.name}</div>
}
```

---

## 🖥️ BACKEND GUIDELINES

### Error Handling

```typescript
// ✅ Good
import { StatusCodes } from 'http-status-codes'
import { InternalFlowiseError } from '../errors/internalFlowiseError'

const createChatflow = async (data: any) => {
    try {
        // Validation
        if (!data.name) {
            throw new InternalFlowiseError(StatusCodes.BAD_REQUEST, 'Chatflow name is required')
        }

        // Business logic
        const chatflow = await repository.save(data)

        return chatflow
    } catch (error) {
        throw new InternalFlowiseError(StatusCodes.INTERNAL_SERVER_ERROR, `Failed to create chatflow: ${getErrorMessage(error)}`)
    }
}

// ❌ Bad
const createChatflow = async (data) => {
    const chatflow = await repository.save(data)
    return chatflow
}
```

### Async/Await

```typescript
// ✅ Good
const processData = async (input: string): Promise<string> => {
    try {
        const validated = await validateInput(input)
        const processed = await transformData(validated)
        const saved = await saveToDatabase(processed)
        return saved
    } catch (error) {
        logger.error('Processing failed', { error })
        throw error
    }
}

// ❌ Bad
const processData = (input) => {
    return validateInput(input)
        .then(transformData)
        .then(saveToDatabase)
        .catch((error) => {
            console.log(error)
            throw error
        })
}
```

---

## 🎨 FORMATTING (PRETTIER)

### Configuration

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

### Examples

```typescript
// ✅ Formatted
interface User {
    id: string
    name: string
    email: string
}

const getUser = async (id: string): Promise<User> => {
    const user = await db.findOne({ where: { id } })
    return user
}

// ❌ Unformatted
interface User {
    id: string
    name: string
    email: string
}
const getUser = async (id: string): Promise<User> => {
    const user = await db.findOne({ where: { id } })
    return user
}
```

---

## 📝 NAMING CONVENTIONS

### Variables & Functions

| Type       | Convention       | Example                             |
| ---------- | ---------------- | ----------------------------------- |
| Variables  | camelCase        | `userData`, `isValid`               |
| Functions  | camelCase        | `getUser()`, `validateEmail()`      |
| Constants  | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`                   |
| Interfaces | PascalCase + I   | `IUser`, `IChatFlow`                |
| Classes    | PascalCase       | `UserService`, `ChatFlowController` |
| Files      | kebab-case       | `user-service.ts`, `chat-flow.ts`   |
| Components | PascalCase       | `UserProfile.tsx`                   |

```typescript
// ✅ Good
interface IUser {
    id: string
    firstName: string
    lastName: string
}

class UserService {
    private readonly MAX_RETRY_COUNT = 3

    async getUserById(userId: string): Promise<IUser> {
        // implementation
    }
}

// ❌ Bad
interface user {
    id: string
    firstname: string
    lastname: string
}

class userservice {
    private readonly max_retry_count = 3

    async getuserbyid(userid: string) {
        // implementation
    }
}
```

---

## 📚 COMMENTS

### When to Comment

```typescript
// ✅ Good - Complex business logic
// Calculate total price including tax and discount
// Formula: basePrice * (1 - discountRate) * (1 + taxRate)
const totalPrice = basePrice * (1 - discountRate) * (1 + taxRate)

// ✅ Good - Workaround explanation
// TODO: Remove this workaround when API supports filtering
// Reference: https://github.com/org/repo/issues/123
const filteredData = data.filter(item => item.status === 'active')

// ❌ Bad - Obvious comments
// Increment counter by one
counter++

// ❌ Bad - Commented out code
// const oldLogic = () => { ... }
const newLogic = () => { ... }
```

### JSDoc for Complex Functions

```typescript
/**
 * Validates and processes user registration data
 * @param userData - Raw user input data
 * @returns Processed user data ready for database
 * @throws {ValidationError} When userData is invalid
 */
const processUserRegistration = (userData: any): IUser => {
    // validation logic
    // processing logic
    return processedUser
}
```

---

## 🧪 TESTING GUIDELINES

### Unit Tests

```typescript
// ✅ Good
describe('UserService', () => {
    describe('getUserById', () => {
        it('should return user when found', async () => {
            const mockUser = { id: '1', name: 'John' }
            mockRepository.findOne.mockResolvedValue(mockUser)

            const result = await userService.getUserById('1')

            expect(result).toEqual(mockUser)
            expect(mockRepository.findOne).toHaveBeenCalledWith({ id: '1' })
        })

        it('should throw error when user not found', async () => {
            mockRepository.findOne.mockResolvedValue(null)

            await expect(userService.getUserById('999')).rejects.toThrow('User not found')
        })
    })
})

// ❌ Bad
describe('UserService', () => {
    it('should work', async () => {
        const result = await userService.getUserById('1')
        expect(result).toBeDefined()
    })
})
```

---

## 📋 CODE REVIEW CHECKLIST

### For Authors

- [ ] Code compiles without errors (`pnpm build`)
- [ ] Linting passes (`pnpm lint`)
- [ ] Tests pass (`pnpm test`)
- [ ] No TypeScript `any` types
- [ ] Variables/functions have descriptive names
- [ ] Error handling is implemented
- [ ] Code is properly formatted
- [ ] Commit messages follow conventions
- [ ] PR description is clear

### For Reviewers

- [ ] Code is readable and maintainable
- [ ] Logic is correct
- [ ] Tests are adequate
- [ ] No security vulnerabilities
- [ ] Performance considerations
- [ ] Documentation is updated

---

## 🛠️ TOOLS

### Automatic Formatting

```bash
# Format all files
pnpm format

# Check formatting
pnpm format --check
```

### Linting

```bash
# Check linting
pnpm lint

# Fix linting issues
pnpm lint-fix
```

### Type Checking

```bash
# Check TypeScript types
cd packages/server && npx tsc --noEmit
cd packages/ui && npx tsc --noEmit
cd packages/components && npx tsc --noEmit
```

---

## 🎯 BEST PRACTICES

### Code Organization

```
✅ Good: Logical grouping
src/
├── controllers/
├── services/
├── models/
├── utils/
└── types/

❌ Bad: Everything in one file
src/
└── index.ts (5000 lines)
```

### Function Length

```
✅ Good: Small, focused functions
const validateEmail = (email: string): boolean => {
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return regex.test(email)
}

const createUser = async (data: CreateUserInput): Promise<User> => {
  const validated = validateUserData(data)
  const hashedPassword = await hashPassword(data.password)
  return await userRepository.create({
    ...validated,
    password: hashedPassword
  })
}

❌ Bad: Long functions
const createUser = async (data) => {
  // 50 lines of validation, hashing, saving...
}
```

### Error Messages

```
✅ Good: Descriptive messages
throw new Error('Email is required and must be valid')

❌ Bad: Vague messages
throw new Error('Invalid input')
```

---

## 📞 SUPPORT

**Questions about standards?**

- **Check existing code** for examples
- **Ask team** on Slack/Discord
- **Read ESLint rules** in `.eslintrc.js`
- **Check Prettier config** in `package.json`

---

## 🎯 NEXT STEPS

1. **Apply standards** to your code
2. **Run linting** before commit
3. **Review others' code** using these standards
4. **Contribute** style improvements

---

**🎉 Code standards mastered!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
