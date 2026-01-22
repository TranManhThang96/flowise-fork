# 07-DEBUGGING - HƯỚNG DẪN DEBUGGING

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ biết cách debug hiệu quả trong Flowise.

**Thời gian ước tính: 15 phút**

---

## 🔍 DEBUGGING FRONTEND

### Browser DevTools

**Console Logging:**

```javascript
// ✅ Good logging
console.log('[ChatInterface] Sending message:', { message, userId })
console.warn('[API] Rate limit approaching:', { remaining: 5 })
console.error('[Auth] Login failed:', error)

// ❌ Bad logging
console.log('sending') // Too vague
console.log(data) // No context
console.log('error') // No details
```

**Network Tab:**

1. **Open DevTools** (F12)
2. **Network tab**
3. **Reload page**
4. **Check requests:**
    - `/api/v1/ping` - Health check
    - `/api/v1/chatflows` - API calls
    - Status codes (200, 404, 500)

**React DevTools:**

1. **Install extension:** React Developer Tools
2. **Inspect components:** View props, state, hooks
3. **Profile performance:** Find slow renders
4. **Debug state changes:** Track updates

### VS Code Debugging

**Launch configuration:**

```json
{
    "type": "chrome",
    "request": "launch",
    "name": "Debug React",
    "url": "http://localhost:8080",
    "webRoot": "${workspaceFolder}/packages/ui/src"
}
```

**Set breakpoints:**

1. Open file in VS Code
2. Click line number to add breakpoint
3. Start debugging
4. Trigger the code path

---

## ⚙️ DEBUGGING BACKEND

### Console Logging

```typescript
// packages/server/src/services/chatflow/index.ts
import logger from '../../utils/logger'

const createChatflow = async (data: any) => {
    logger.info('[ChatflowService] Creating chatflow', {
        name: data.name,
        userId: data.userId
    })

    try {
        // Business logic
        logger.debug('[ChatflowService] Processing data', data)
        const result = await processData(data)
        logger.info('[ChatflowService] Chatflow created', { id: result.id })
        return result
    } catch (error) {
        logger.error('[ChatflowService] Failed to create chatflow', {
            error: error.message,
            stack: error.stack,
            data
        })
        throw error
    }
}
```

### VS Code Debugging

**Launch configuration:**

```json
{
    "type": "node",
    "request": "launch",
    "name": "Debug Server",
    "runtimeExecutable": "pnpm",
    "runtimeArgs": ["start"],
    "cwd": "${workspaceFolder}/packages/server"
}
```

### Debug với curl

```bash
# Test API endpoints
curl -v http://localhost:3000/api/v1/ping

# Test with data
curl -X POST http://localhost:3000/api/v1/chatflows \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Chatflow"}'

# Test authentication
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/v1/chatflows
```

---

## 🔧 DEBUGGING COMPONENTS

### Node Debugging

```typescript
// packages/components/nodes/llms/OpenAI/OpenAI.ts
class OpenAI_LLMs implements INode {
    async init(nodeData: INodeData): Promise<any> {
        console.log('[OpenAI Node] Initializing with config:', {
            modelName: nodeData.inputs?.modelName,
            temperature: nodeData.inputs?.temperature,
            apiKey: nodeData.inputs?.apiKey ? '[REDACTED]' : undefined
        })

        try {
            const model = new OpenAI({
                modelName: nodeData.inputs?.modelName,
                temperature: parseFloat(nodeData.inputs?.temperature || '0.7'),
                openAIApiKey: nodeData.inputs?.apiKey
            })

            console.log('[OpenAI Node] Model initialized successfully')
            return model
        } catch (error) {
            console.error('[OpenAI Node] Initialization failed:', error)
            throw new Error(`OpenAI initialization failed: ${error.message}`)
        }
    }
}
```

### Test Debugging

```typescript
// packages/components/src/validator.test.ts
describe('validateMimeTypeAndExtensionMatch', () => {
    it('should validate correctly', () => {
        console.log('Testing MIME validation...')

        expect(() => {
            validateMimeTypeAndExtensionMatch('test.txt', 'text/plain')
        }).not.toThrow()

        console.log('✅ Validation test passed')
    })
})
```

---

## 💾 DEBUGGING DATABASE

### TypeORM Logging

Enable SQL logging:

```typescript
// packages/server/src/DataSource.ts
export const AppDataSource = new DataSource({
    type: 'sqlite',
    database: process.env.DATABASE_PATH,
    logging: process.env.DEBUG === 'true' // Enable SQL logs
    // ... other config
})
```

### Query Debugging

```typescript
const chatflows = await repository.createQueryBuilder('chatflow').where('chatflow.workspaceId = :workspaceId', { workspaceId }).getMany()

console.log('[SQL]', chatflows.query) // Log the SQL query
```

### Database Inspection

```bash
# SQLite
sqlite3 ~/.flowise/flowise.db
.tables
.schema chatflows
SELECT * FROM chatflows LIMIT 5;
.quit

# MySQL
mysql -u root -p flowise
SHOW TABLES;
SELECT * FROM chatflows LIMIT 5;
EXIT;
```

---

## 🚨 COMMON ISSUES & SOLUTIONS

### Issue 1: "Cannot connect to backend"

**Symptoms:** Frontend loads but API calls fail

**Debug steps:**

```bash
# 1. Check backend running
curl http://localhost:3000/api/v1/ping

# 2. Check CORS config
cat packages/server/.env | grep CORS

# 3. Check VITE_API_BASE_URL
cat packages/ui/.env

# 4. Check browser network tab
# Look for failed requests
```

### Issue 2: "Hot reload not working"

**Symptoms:** Code changes but UI doesn't update

**Solutions:**

```bash
# Clear Vite cache
rm -rf packages/ui/node_modules/.vite

# Restart dev server
pnpm dev
```

### Issue 3: "Database connection failed"

**Symptoms:** Backend crashes on startup

**Debug:**

```bash
# Check .env config
cat packages/server/.env | grep DATABASE

# Check database exists
ls -la ~/.flowise/flowise.db

# Test connection manually
```

### Issue 4: "Build failed"

**Symptoms:** `pnpm build` fails

**Solutions:**

```bash
# Increase memory
NODE_OPTIONS="--max-old-space-size=4096" pnpm build

# Check TypeScript errors
cd packages/ui
npx tsc --noEmit

# Clean and rebuild
pnpm clean
pnpm install
pnpm build
```

### Issue 5: "Tests failing"

**Symptoms:** `pnpm test` fails

**Debug:**

```bash
# Run with verbose output
pnpm test --verbose

# Run specific test
pnpm test -- packages/components/src/validator.test.ts

# Debug with breakpoints
# Add debugger statements in test code
```

### Issue 6: "Node not loading in canvas"

**Symptoms:** Custom node không hiển thị

**Debug:**

```bash
# Check node exported
grep -r "nodeClass:" packages/components/src/index.ts

# Check build output
ls -la packages/components/dist/

# Restart backend
pnpm start
```

---

## 🛠️ DEBUGGING TOOLS

### Frontend Tools

| Tool            | Purpose               | How to use       |
| --------------- | --------------------- | ---------------- |
| React DevTools  | Inspect React tree    | Chrome extension |
| Redux DevTools  | Debug state changes   | Chrome extension |
| Browser Console | View logs/errors      | F12 → Console    |
| Network Tab     | Inspect HTTP requests | F12 → Network    |

### Backend Tools

| Tool             | Purpose            | How to use                               |
| ---------------- | ------------------ | ---------------------------------------- |
| Winston Logger   | Structured logging | `logger.info()`, `logger.error()`        |
| VS Code Debugger | Breakpoints        | Launch config + F5                       |
| curl/Postman     | Test APIs          | `curl http://localhost:3000/api/v1/ping` |
| Database GUI     | Inspect data       | DBeaver, TablePlus                       |

### General Tools

| Tool            | Purpose              | How to use                    |
| --------------- | -------------------- | ----------------------------- |
| Git bisect      | Find bug commit      | `git bisect start`            |
| Process monitor | Check resource usage | `htop`, `ps aux`              |
| Log analysis    | Parse logs           | `grep ERROR logs/flowise.log` |

---

## 📝 DEBUGGING WORKFLOW

### 1. Reproduce the issue

```bash
# Clear all state
rm -rf ~/.flowise
pnpm clean
pnpm install
pnpm build

# Start fresh
pnpm dev
```

### 2. Add logging

```javascript
// Add console.log everywhere
console.log('Step 1: Starting process')
console.log('Data received:', data)
console.log('Step 2: Processing...')
```

### 3. Use breakpoints

```javascript
// In VS Code or browser
function processData(data) {
    debugger // Execution stops here
    const result = transform(data)
    return result
}
```

### 4. Check logs

```bash
# Backend logs
tail -f logs/flowise.log

# Frontend logs
# Open browser console
```

### 5. Isolate the problem

```bash
# Test individual components
# Comment out code sections
# Use simplified test cases
```

### 6. Fix and verify

```bash
# Make the fix
# Test again
# Remove debug code
# Commit changes
```

---

## 🔍 ADVANCED DEBUGGING

### Memory Leaks

```javascript
// Check for memory leaks
const memUsage = process.memoryUsage()
console.log('Memory usage:', {
    rss: `${Math.round(memUsage.rss / 1024 / 1024)} MB`,
    heapTotal: `${Math.round(memUsage.heapTotal / 1024 / 1024)} MB`,
    heapUsed: `${Math.round(memUsage.heapUsed / 1024 / 1024)} MB`
})
```

### Performance Profiling

```javascript
// Time function execution
const startTime = Date.now()
const result = await expensiveOperation()
const duration = Date.now() - startTime
console.log(`Operation took ${duration}ms`)
```

### Network Debugging

```bash
# Monitor network traffic
tcpdump -i lo0 port 3000

# Check open connections
netstat -tulpn | grep :3000
```

---

## 📋 DEBUGGING CHECKLIST

- [ ] **Reproduce the issue** consistently
- [ ] **Add logging** at key points
- [ ] **Check environment** (ports, configs)
- [ ] **Test individual components** in isolation
- [ ] **Use debugger** to step through code
- [ ] **Check logs** for error messages
- [ ] **Verify fix** with test cases
- [ ] **Remove debug code** before commit

---

## 🎯 NEXT STEPS

1. **Practice debugging** on real issues
2. **Learn advanced tools** (Chrome DevTools, VS Code debugger)
3. **Contribute fixes** for bugs you find
4. **Help others** debug their issues

---

## 📞 SUPPORT

**Stuck? Ask for help:**

- **Team chat:** Share your debugging steps
- **GitHub Issues:** Create detailed bug reports
- **Code review:** Ask for pair debugging

**Remember:** Every bug is a learning opportunity! 🐛➡️🦋

---

**🎉 Happy debugging!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
