# 07-DEBUGGING.md - Hướng Dẫn Debugging và Troubleshooting

## Mục lục

- [Debugging Frontend](#debugging-frontend)
- [Debugging Backend](#debugging-backend)
- [Debugging Components](#debugging-components)
- [Debugging Database](#debugging-database)
- [Common Issues](#common-issues)
- [Tools và Resources](#tools-và-resources)

---

## Debugging Frontend

### Browser DevTools

**Console Logging:**

```javascript
// Log với label để dễ identify
console.log('[ComponentName] State:', state)
console.warn('[ComponentName] Warning:', warning)
console.error('[ComponentName] Error:', error)

// Log objects với pretty print
console.log('[ComponentName] Data:', JSON.stringify(data, null, 2))
```

**Network Tab:**

```javascript
// Debug API calls
// Mở Network tab > Chọn request > Xem:
// - Headers
// - Payload
// - Response
// - Timing
```

**React DevTools:**

```javascript
// Install React DevTools extension
// Sử dụng để:
// - Inspect component tree
// - View props và state
// - Profile performance
// - Trace updates
```

**Redux DevTools:**

```javascript
// Install Redux DevTools extension
// Sử dụng để:
// - Inspect Redux state
// - View dispatched actions
// - Time-travel debugging
// - Dispatch actions manually
```

### VS Code Debugging

**launch.json:**

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Debug React",
            "url": "http://localhost:8080",
            "webRoot": "${workspaceFolder}/packages/ui/src",
            "sourceMaps": true
        }
    ]
}
```

### Common Frontend Issues

**1. Component không re-render:**

```javascript
// ❌ Wrong - Object/Array reference changed
const handleClick = () => {
    setItems([...items, newItem]) // Creates new array
}

// ✅ Correct - Mutation
const handleClick = () => {
    setItems((prev) => [...prev, newItem]) // Uses callback
}
```

**2. State không update ngay lập tức:**

```javascript
// ❌ Wrong
const handleClick = () => {
    setCount(count + 1)
    console.log(count) // Still old value
}

// ✅ Correct
const handleClick = () => {
    setCount((prev) => {
        const newCount = prev + 1
        console.log(newCount) // Correct value
        return newCount
    })
}
```

**3. Memory leak trong useEffect:**

```javascript
// ❌ Wrong
useEffect(() => {
    const subscription = dataSource.subscribe()
}, []) // Missing cleanup

// ✅ Correct
useEffect(() => {
    const subscription = dataSource.subscribe()
    return () => {
        subscription.unsubscribe() // Cleanup
    }
}, [])
```

---

## Debugging Backend

### Console Logging

```typescript
// src/services/chatflow/index.ts
import logger from '../../utils/logger'

const createChatflow = async (data: any) => {
    logger.info('[ChatflowService] Creating chatflow', { name: data.name })
    logger.debug('[ChatflowService] Input data', data)

    try {
        // Logic
        logger.info('[ChatflowService] Chatflow created', { id: result.id })
        return result
    } catch (error) {
        logger.error('[ChatflowService] Failed to create chatflow', { error })
        throw error
    }
}
```

### Debug Mode

```bash
# Bật debug mode
export DEBUG=*
pnpm start

# Debug specific module
export DEBUG=flowise:chatflow,flowise:prediction
pnpm start
```

### VS Code Debugging

**launch.json:**

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Debug Server",
            "runtimeExecutable": "pnpm",
            "runtimeArgs": ["start"],
            "cwd": "${workspaceFolder}/packages/server",
            "env": {
                "NODE_OPTIONS": "--inspect"
            }
        }
    ]
}
```

### Breakpoint Debugging

```typescript
// Set breakpoint in VS Code hoặc Chrome DevTools
const getChatflow = async (id: string) => {
    // Breakpoint here
    const chatflow = await repository.findOne({ where: { id } })
    return chatflow
}
```

### Common Backend Issues

**1. Database connection failed:**

```bash
# Check database status
systemctl status mysql

# Check connection
mysql -u root -p -h localhost

# Check .env configuration
cat packages/server/.env | grep DATABASE
```

**2. Memory issues:**

```bash
# Check memory usage
htop

# Increase heap size
export NODE_OPTIONS="--max-old-space-size=4096"
```

**3. Port already in use:**

```bash
# Find process using port
lsof -i :3000

# Kill process
kill -9 <PID>
```

---

## Debugging Components

### Logging trong Node

```typescript
// packages/components/nodes/llms/OpenAI/OpenAI.ts
class OpenAI_LLMs implements INode {
    async init(nodeData: INodeData): Promise<any> {
        console.log('[OpenAI] Initializing with config:', {
            modelName: nodeData.inputs?.modelName,
            temperature: nodeData.inputs?.temperature
        })

        try {
            const model = new OpenAI({
                /* config */
            })
            console.log('[OpenAI] Model initialized successfully')
            return model
        } catch (error) {
            console.error('[OpenAI] Failed to initialize:', error)
            throw error
        }
    }
}
```

### Test Component

```typescript
// packages/components/src/validator.test.ts
describe('validateMimeTypeAndExtensionMatch', () => {
    it('should pass validation for matching MIME type and extension', () => {
        console.log('Testing: document.txt with text/plain')
        expect(() => {
            validateMimeTypeAndExtensionMatch('document.txt', 'text/plain')
        }).not.toThrow()
    })
})
```

---

## Debugging Database

### TypeORM Logging

```typescript
// packages/server/src/DataSource.ts
export const AppDataSource = new DataSource({
    type: 'sqlite',
    database: process.env.DATABASE_PATH || './flowise.db',
    logging: process.env.DEBUG === 'true', // Enable SQL logging
    synchronize: true
})
```

### Raw SQL Query

```typescript
// Debug query
const chatflows = await repository.createQueryBuilder('chatflow').where('chatflow.workspaceId = :workspaceId', { workspaceId }).getMany()

console.log('[SQL]', chatflows.query)
```

### Database Inspection

```bash
# SQLite
sqlite3 ~/.flowise/flowise.db
.tables
.schema chatflows
SELECT * FROM chatflows LIMIT 5;

# MySQL
mysql -u root -p flowise
SHOW TABLES;
SELECT * FROM chatflows LIMIT 5;
```

---

## Common Issues

### Issue 1: Frontend không kết nối được Backend

**Symptoms:**

- Network error trong console
- 404 hoặc CORS error

**Solution:**

```bash
# 1. Check backend đang chạy
curl http://localhost:3000/api/v1/ping

# 2. Check CORS config
cat packages/server/.env | grep CORS

# 3. Check Vite proxy
cat packages/ui/vite.config.js | grep proxy
```

### Issue 2: Build fail với memory error

**Symptoms:**

- "JavaScript heap out of memory"
- Build process bị kill

**Solution:**

```bash
export NODE_OPTIONS="--max-old-space-size=4096"
pnpm build
```

### Issue 3: Database locked

**Symptoms:**

- "Database is locked" error
- Cannot write to database

**Solution:**

```bash
# Kill all Node processes
pkill -f node

# Hoặc xóa database và tạo mới
rm ~/.flowise/flowise.db
pnpm start
```

### Issue 4: Hot Module Replacement không hoạt động

**Symptoms:**

- Code thay đổi nhưng UI không reload

**Solution:**

```bash
# Xóa Vite cache
rm -rf packages/ui/node_modules/.vite

# Restart dev server
```

### Issue 5: TypeScript errors không disappear

**Symptoms:**

- TypeScript errors vẫn hiển thị sau khi fix

**Solution:**

```bash
# Restart TypeScript server trong VS Code
# Ctrl+Shift+P > TypeScript: Restart TS Server
```

---

## Tools và Resources

### Frontend Tools

| Tool            | Purpose                  | Link                                                    |
| --------------- | ------------------------ | ------------------------------------------------------- |
| React DevTools  | Inspect React components | chrome.google.com/webstore/detail/react-developer-tools |
| Redux DevTools  | Debug Redux state        | chrome.google.com/webstore/detail/redux-devtools        |
| Vue.js DevTools | Vue debugging            | -                                                       |

### Backend Tools

| Tool     | Purpose         | Link          |
| -------- | --------------- | ------------- |
| Postman  | API testing     | postman.com   |
| Insomnia | API testing     | insomnia.rest |
| httpie   | CLI HTTP client | httpie.org    |

### Database Tools

| Tool           | Purpose          | Link              |
| -------------- | ---------------- | ----------------- |
| DBeaver        | Universal DB GUI | dbeaver.io        |
| TablePlus      | Database GUI     | tableplus.com     |
| SQLite Browser | SQLite GUI       | sqlitebrowser.org |

### Monitoring

| Tool      | Purpose         | Link              |
| --------- | --------------- | ----------------- |
| PM2       | Process manager | pm2.keymetrics.io |
| New Relic | APM             | newrelic.com      |
| Datadog   | APM             | datadog.com       |

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
