# 03-RUN-BACKEND - CHẠY BACKEND NHANH

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ có thể chạy Backend của Flowise thành công.

**Thời gian ước tính: 10 phút**

---

## 🚀 QUICK START

### Chạy Backend Production Mode (Recommended)

```bash
# 1. Đảm bảo đã build
pnpm build

# 2. Chạy backend
pnpm start

# 3. Verify
curl http://localhost:3000/api/v1/ping
# Should return: {"status":"ok"}
```

### Chạy Backend Development Mode

```bash
# Chạy với hot reload
pnpm dev

# Hoặc chạy server package trực tiếp
cd packages/server && pnpm dev
```

---

## 📋 CÁC CÁCH CHẠY BACKEND

### Mode 1: Production Mode (Default)

```bash
pnpm start
```

**Khi nào dùng:**

- ✅ Production deployment
- ✅ Testing complete features
- ✅ Performance testing
- ✅ API testing

**Ưu điểm:**

- Optimized code
- Error handling tốt
- Logging đầy đủ

**Nhược điểm:**

- Không có hot reload
- Phải restart khi code thay đổi

### Mode 2: Development Mode

```bash
pnpm dev
```

**Khi nào dùng:**

- ✅ Development
- ✅ Debugging
- ✅ Testing changes
- ✅ Learning code

**Ưu điểm:**

- Hot reload khi code thay đổi
- Source maps
- Detailed error messages
- Auto restart

**Nhược điểm:**

- Chậm hơn production
- Sử dụng nhiều memory

### Mode 3: Worker Mode

```bash
cd packages/server
./bin/run worker
```

**Khi nào dùng:**

- ✅ Long-running predictions
- ✅ Background processing
- ✅ Queue processing

### Mode 4: User Management Mode

```bash
cd packages/server
./bin/run user
```

**Khi nào dùng:**

- ✅ Create new users
- ✅ Manage user accounts
- ✅ Reset passwords

---

## 🔍 VERIFY BACKEND ĐANG CHẠY

### Check 1: Terminal Logs

Khi backend start thành công, bạn sẽ thấy:

```
[server]: Data Source has been initialized!
[server]: Connected to the database
[server]: Server started on port 3000
[server]: [nodemon] watching 35 files - restart due to changes...
```

### Check 2: Health Endpoint

```bash
# Test basic health
curl http://localhost:3000/api/v1/ping

# Response: {"status":"ok"}
```

### Check 3: API Documentation

Truy cập: http://localhost:3000/docs

Bạn sẽ thấy Swagger UI với tất cả API endpoints.

### Check 4: Database Connection

Backend logs sẽ hiển thị:

```
[server]: Connected to the database
```

---

## 🎨 API ENDPOINTS CƠ BẢN

### Health & Status

```bash
# Health check
GET /api/v1/ping
# Returns: {"status":"ok"}

# Detailed health
GET /api/v1/health
# Returns: {"status":"ok", "uptime": 123, "memory": {...}}
```

### Chatflows

```bash
# List chatflows
GET /api/v1/chatflows

# Get chatflow by ID
GET /api/v1/chatflows/:id

# Create chatflow
POST /api/v1/chatflows

# Update chatflow
PUT /api/v1/chatflows/:id

# Delete chatflow
DELETE /api/v1/chatflows/:id
```

### Prediction

```bash
# Run prediction
POST /api/v1/prediction/:chatflowId
# Body: {"question": "Hello", "chatId": "xxx"}

# Run prediction with streaming
POST /api/v1/prediction/:chatflowId/stream
```

### Nodes

```bash
# List all available nodes
GET /api/v1/nodes

# Get node configuration
GET /api/v1/nodes/:name

# Load node options
POST /api/v1/nodes/load
```

---

## 🔧 TROUBLESHOOTING BACKEND

### Issue 1: "Port 3000 already in use"

```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or use different port
PORT=3001 pnpm start
```

### Issue 2: "Database connection failed"

```bash
# Check .env configuration
cat packages/server/.env | grep DATABASE

# Verify database file exists (SQLite)
ls -la ~/.flowise/flowise.db

# Restart backend
pnpm start
```

### Issue 3: "Cannot find module"

```bash
# Reinstall dependencies
cd packages/server
rm -rf node_modules
pnpm install

# Rebuild
pnpm build
```

### Issue 4: "TypeScript compilation error"

```bash
# Check TypeScript
cd packages/server
npx tsc --noEmit

# Fix errors or use development mode
pnpm dev
```

### Issue 5: "Memory heap out of memory"

```bash
# Increase Node memory
NODE_OPTIONS="--max-old-space-size=4096" pnpm start
```

### Issue 6: "CORS error"

```bash
# Check CORS configuration
cat packages/server/.env | grep CORS

# Add frontend origin
CORS_ORIGINS=http://localhost:8080
```

---

## 📊 MONITORING BACKEND

### Logs

Backend sử dụng Winston cho logging:

```bash
# View logs in real-time
tail -f logs/flowise.log

# Search for errors
grep "ERROR" logs/flowise.log

# Search by date
grep "2025-01-22" logs/flowise.log
```

### Metrics

Flowise exposes Prometheus metrics:

```bash
# Get metrics
curl http://localhost:3000/metrics

# Example output:
# HELP http_request_total Total number of HTTP requests
# TYPE http_request_total counter
# http_request_total{method="GET",path="/api/v1/ping"} 123
```

### Performance Monitoring

```bash
# Check memory usage
ps aux | grep flowise

# Check port usage
netstat -tulpn | grep :3000

# Monitor with htop
htop
```

---

## 🎯 DEVELOPMENT WORKFLOW

### Daily Development

```bash
# 1. Start development mode
pnpm dev

# 2. Make changes to code
# Backend: packages/server/src/
# Components: packages/components/src/

# 3. Auto reload happens
# Check terminal for compilation errors

# 4. Test changes
curl http://localhost:3000/api/v1/ping

# 5. Check logs
tail -f logs/flowise.log
```

### Testing API Changes

```bash
# Use curl for quick testing
curl -X POST http://localhost:3000/api/v1/chatflows \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Chatflow"}'

# Or use Postman/Insomnia
# Import collection from: packages/server/test/
```

---

## 🔧 CONFIGURATION FILES

### Environment Variables (.env)

```env
# Server
PORT=3000
DEBUG=
LOG_LEVEL=info

# Database
DATABASE_TYPE=sqlite
DATABASE_PATH=~/.flowise

# Security
SECRETKEY_PATH=~/.flowise

# Storage
STORAGE_TYPE=local
BLOB_STORAGE_PATH=~/.flowise/storage

# CORS
CORS_ORIGINS=http://localhost:8080
```

### TypeScript Configuration (tsconfig.json)

```json
{
    "compilerOptions": {
        "target": "es2021",
        "lib": ["es2021"],
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true,
        "module": "commonjs",
        "outDir": "dist",
        "esModuleInterop": true,
        "forceConsistentCasingInFileNames": true,
        "strict": true,
        "skipLibCheck": true,
        "sourceMap": true,
        "strictPropertyInitialization": false,
        "declaration": true
    },
    "include": ["src/**/*.ts"],
    "exclude": ["node_modules"]
}
```

### Package Configuration (package.json)

```json
{
    "name": "flowise",
    "version": "3.0.12",
    "scripts": {
        "build": "tsc && gulp",
        "start": "run-script-os",
        "dev": "nodemon",
        "test": "jest --runInBand --detectOpenHandles --forceExit"
    }
}
```

---

## 🚀 ADVANCED USAGE

### Running Multiple Instances

```bash
# Instance 1: Port 3000
PORT=3000 pnpm start

# Instance 2: Port 3001
PORT=3001 pnpm start

# Use nginx for load balancing
```

### Database Migrations

```bash
# Generate migration
cd packages/server
pnpm typeorm migration:generate -d ./src/utils/typeormDataSource.ts -n AddNewTable

# Run migrations
pnpm typeorm migration:run -d ./src/utils/typeormDataSource.ts

# Revert migration
pnpm typeorm migration:revert -d ./src/utils/typeormDataSource.ts
```

### PM2 Process Manager

```bash
# Install PM2
npm install -g pm2

# Create ecosystem file
cat > ecosystem.config.js << 'EOF'
module.exports = {
  apps: [{
    name: 'flowise-backend',
    script: './bin/run',
    args: 'start',
    cwd: '/path/to/Flowise/packages/server',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    }
  }]
}
EOF

# Start with PM2
pm2 start ecosystem.config.js
pm2 status
```

---

## 📊 CHECKLIST BACKEND

- [ ] Backend builds successfully (`pnpm build`)
- [ ] Backend starts without errors (`pnpm start`)
- [ ] Health check returns OK
- [ ] API documentation accessible at /docs
- [ ] Database connection working
- [ ] Logs are being written
- [ ] CORS configured correctly

---

## 🎯 NEXT STEPS

1. **Run Frontend** (04-RUN-FRONTEND.md)
2. **Create your first chatflow** (try it now!)
3. **Deep dive into architecture** (05-ARCHITECTURE.md)

---

## 📞 SUPPORT

Nếu gặp vấn đề:

1. **Check logs**: `tail -f logs/flowise.log`
2. **Test endpoints**: `curl http://localhost:3000/api/v1/ping`
3. **Restart**: `pnpm start`
4. **Ask team**: Ping on Slack/Discord

---

**🎉 Backend is running! Let's move to frontend!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
