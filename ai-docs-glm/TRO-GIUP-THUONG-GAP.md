# Trợ Giúp Thường Gặp - Flowise

Tài liệu này tập hợp các vấn đề thường gặp khi làm việc với Flowise và cách giải quyết.

## 📋 Mục Lục

- [Cài đặt & Setup](#cài-đặt--setup)
- [Backend Issues](#backend-issues)
- [Frontend Issues](#frontend-issues)
- [Components Issues](#components-issues)
- [Database Issues](#database-issues)
- [Development Issues](#development-issues)
- [Performance Issues](#performance-issues)
- [Deployment Issues](#deployment-issues)

---

## Cài đặt & Setup

### Issue: `pnpm install` thất bại

**Lỗi**:

```
ERR_PNPM_NO_MATCHING_VERSION
```

**Giải pháp**:

```bash
# Check pnpm version
pnpm --version

# Upgrade pnpm nếu cần
npm install -g pnpm@latest

# Hoặc upgrade pnpm với chính nó
pnpm add -g pnpm
```

### Issue: Build fail với heap out of memory

**Lỗi**:

```
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
```

**Giải pháp**:

```bash
# macOS / Linux / Git Bash
export NODE_OPTIONS="--max-old-space-size=4096"
pnpm build

# Windows PowerShell
$env:NODE_OPTIONS="--max-old-space-size=4096"
pnpm build

# Windows CMD
set NODE_OPTIONS=--max-old-space-size=4096
pnpm build
```

### Issue: Port already in use

**Lỗi**:

```
Error: listen EADDRINUSE: address already in use :::3000
```

**Giải pháp**:

```bash
# Tìm process đang dùng port
lsof -i :3000

# Kill process
kill -9 <PID>

# Hoặc đổi port trong .env
PORT=3001
```

---

## Backend Issues

### Issue: Backend không start

**Lỗi**:

```
Cannot find module 'express'
```

**Giải pháp**:

```bash
# Reinstall dependencies
cd packages/server
rm -rf node_modules
pnpm install

# Build lại
pnpm build
```

### Issue: Database connection error

**Lỗi**:

```
Error: Access denied for user 'root'@'localhost'
```

**Giải pháp**:

1. Check credentials trong `.env`
2. Đảm bảo database đã được tạo
3. Check database server đang chạy:

```bash
# MySQL
systemctl status mysql

# PostgreSQL
systemctl status postgresql
```

### Issue: API không accessible

**Lỗi**:

```
404 Not Found
```

**Giải pháp**:

1. Check backend đang chạy: `curl http://localhost:3000/api/v1/ping`
2. Check routes đã được đăng ký
3. Check port configuration trong `.env`

### Issue: CORS errors

**Lỗi**:

```
Access to XMLHttpRequest has been blocked by CORS policy
```

**Giải pháp**:
Update `.env`:

```bash
CORS_ORIGINS=http://localhost:8080
```

### Issue: File upload không hoạt động

**Lỗi**:

```
Multer Error: File too large
```

**Giải pháp**:
Update `.env`:

```bash
FLOWISE_FILE_SIZE_LIMIT=100mb
```

---

## Frontend Issues

### Issue: Frontend không load

**Lỗi**: Màn hình trắng

**Giải pháp**:

```bash
# Check console errors (F12 > Console)

# Clear cache
rm -rf node_modules/.vite
pnpm dev

# Reinstall dependencies
rm -rf node_modules
pnpm install
```

### Issue: HMR (Hot Module Replacement) không hoạt động

**Lỗi**: Code thay đổi nhưng UI không reload

**Giải pháp**:

```bash
# Stop dev server (Ctrl+C)
# Clear cache
rm -rf node_modules/.vite
# Start lại
pnpm dev
```

### Issue: Không thể kết nối backend API

**Lỗi**:

```
Network Error: Failed to fetch
```

**Giải pháp**:

1. Đảm bảo backend đang chạy
2. Check `VITE_API_BASE_URL` trong `.env`
3. Check CORS config trong backend
4. Check firewall không block port 3000

### Issue: ReactFlow canvas không hiển thị

**Lỗi**: Canvas trống hoặc không render nodes

**Giải pháp**:

1. Check Redux state `canvas.nodes`
2. Check ReactFlow version compatibility
3. Inspect browser console cho errors
4. Clear browser cache

### Issue: Node editor không hiển thị

**Lỗi**: Click vào node nhưng không thấy editor panel

**Giải pháp**:

1. Check `canvas.selectedNode` state
2. Check `NodeSelector` component
3. Inspect browser console cho errors

---

## Components Issues

### Issue: Custom node không hiển thị trong sidebar

**Lỗi**: Node được tạo nhưng không thấy trong UI

**Giải pháp**:

1. Check node đã được export trong `packages/components/src/index.ts`
2. Build lại components: `pnpm --filter components build`
3. Restart backend server
4. Refresh browser

### Issue: Node init() không được gọi

**Lỗi**: Node không khởi tạo khi execute

**Giải pháp**:

1. Check node data structure
2. Verify inputs có đúng types
3. Check logs trong terminal
4. Debug với breakpoints

### Issue: LangChain errors

**Lỗi**:

```
Error: LangChainError: ...
```

**Giải pháp**:

1. Check LangChain version compatibility
2. Verify input/output types
3. Check API keys/credentials
4. Review LangChain docs: https://js.langchain.com/

### Issue: Vector store connection errors

**Lỗi**:

```
Error: Failed to connect to vector store
```

**Giải pháp**:

1. Verify vector store credentials
2. Check network connectivity
3. Verify index/collection đã được tạo
4. Check API rate limits

---

## Database Issues

### Issue: SQLite database corrupted

**Lỗi**:

```
Error: Database is locked
```

**Giải pháp**:

```bash
# Backup database hiện tại
cp ~/.flowise/flowise.db ~/.flowise/flowise.db.backup

# Xóa và tạo mới
rm ~/.flowise/flowise.db
pnpm start
```

### Issue: Migration fail

**Lỗi**:

```
Error: Migration failed
```

**Giải pháp**:

```bash
# Revert last migration
cd packages/server
pnpm typeorm migration:revert -d ./src/utils/typeormDataSource.ts

# Rerun migration
pnpm typeorm migration:run -d ./src/utils/typeormDataSource.ts
```

### Issue: Database query slow

**Lỗi**: Queries take too long

**Giải pháp**:

1. Add database indexes
2. Optimize queries
3. Use connection pooling
4. Consider database scaling

---

## Development Issues

### Issue: TypeScript compilation errors

**Lỗi**:

```
TypeScript compilation error
```

**Giải pháp**:

```bash
# Check types
cd packages/server
npx tsc --noEmit

# Fix type errors
# - Add explicit types
# - Use type guards
# - Update @types packages
```

### Issue: ESLint errors

**Lỗi**:

```
ESLint error
```

**Giải pháp**:

```bash
# Check linting
pnpm lint

# Fix automatically
pnpm lint-fix

# Or manually fix
# - Remove unused imports
# - Fix indentation
# - Add missing semicolons
```

### Issue: Tests fail

**Lỗi**:

```
Test failed
```

**Giải pháp**:

```bash
# Run tests with verbose output
cd packages/server
npx jest --verbose

# Run specific test
npx jest test/specific.test.ts --no-coverage

# Debug tests
npx jest --detectOpenHandles --forceExit
```

---

## Performance Issues

### Issue: Slow chatflow execution

**Lỗi**: Chatflow takes too long to respond

**Giải pháp**:

1. Optimize node connections
2. Use caching cho expensive operations
3. Implement async processing với queues
4. Optimize database queries
5. Use streaming responses

### Issue: High memory usage

**Lỗi**: Server memory usage grows

**Giải pháp**:

1. Fix memory leaks
2. Use connection pooling
3. Implement cleanup in node init()
4. Monitor memory usage
5. Add garbage collection hints

### Issue: Large bundle size

**Lỗi**: Frontend bundle too large

**Giải pháp**:

1. Implement code splitting
2. Lazy load routes
3. Use tree shaking
4. Optimize images
5. Use compression

---

## Deployment Issues

### Issue: Docker build fail

**Lỗi**:

```
Docker build failed
```

**Giải pháp**:

```bash
# Clear Docker cache
docker system prune -a

# Build lại
docker build --no-cache -t flowise .
```

### Issue: Environment variables không load

**Lỗi**: Config không hoạt động trong production

**Giải pháp**:

1. Verify `.env` file exists
2. Check environment variable names
3. Ensure `.env` not gitignored
4. Restart server

### Issue: Production build errors

**Lỗi**:

```
Production build failed
```

**Giải pháp**:

1. Check `NODE_ENV=production`
2. Verify production dependencies
3. Check build artifacts
4. Review production logs

---

## Debugging Tips

### Enable debug mode

```bash
# Enable debug logs
export DEBUG=*

# Run with inspect mode
node --inspect dist/index.js

# Or with Node.js inspector
node --inspect-brk dist/index.js
```

### Check logs

```bash
# View logs
tail -f /path/to/logs/flowise.log

# Search logs
grep "ERROR" /path/to/logs/flowise.log
```

### Browser DevTools

1. **Console**: View logs and errors
2. **Network**: Inspect API requests
3. **React DevTools**: Inspect React components
4. **Redux DevTools**: Inspect state and actions

---

## Getting Help

Nếu vấn đề không được giải quyết:

1. **Search trước**:
    - Check tài liệu trong `ai-docs/`
    - Search [GitHub Issues](https://github.com/FlowiseAI/Flowise/issues)
    - Search [GitHub Discussions](https://github.com/FlowiseAI/Flowise/discussions)

2. **Ask trong team**:
    - Ping trong Slack/Discord với context đầy đủ
    - Mô tả vấn đề chi tiết
    - Đính kèm logs/screenshots

3. **Mở issue**:
    - Tạo issue trên GitHub với template
    - Provide reproduction steps
    - Attach logs and error messages

---

## Emergency Recovery

### Reset database

```bash
# WARNING: This will delete all data!
rm -rf ~/.flowise
pnpm start
```

### Full reset

```bash
# WARNING: This will delete all data and dependencies!
rm -rf node_modules
rm -rf ~/.flowise
pnpm install
pnpm build
pnpm start
```

---

## Prevention

### Regular backups

```bash
# Backup database
cp ~/.flowise/flowise.db ~/.flowise/backup/flowise.db.$(date +%Y%m%d)

# Backup credentials
cp ~/.flowise/secretkey ~/.flowise/backup/secretkey.$(date +%Y%m%d)
```

### Monitor logs

```bash
# Monitor errors
tail -f /path/to/logs/flowise.log | grep ERROR

# Monitor performance
tail -f /path/to/logs/flowise.log | grep "Execution time"
```

---

## Next Steps

- [CHAY-BACKEND.md](./CHAY-BACKEND.md) - Hướng dẫn chạy backend
- [CHAY-FRONTEND.md](./CHAY-FRONTEND.md) - Hướng dẫn chạy frontend
- [QUY-TRINH-DEV.md](./QUY-TRINH-DEV.md) - Quy trình development

---

_Bài viết cập nhật lần cuối: 2025-01-22_
