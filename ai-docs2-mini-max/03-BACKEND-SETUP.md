# 03-BACKEND-SETUP.md - Hướng Dẫn Chi Tiết Chạy Backend

## Mục lục

- [Tổng quan Backend](#tổng-quan-backend)
- [Cấu trúc Backend](#cấu-trúc-backend)
- [Các cách chạy Backend](#các-cách-chạy-backend)
- [Development Mode](#development-mode)
- [Production Mode](#production-mode)
- [Worker Mode](#worker-mode)
- [User Management Mode](#user-management-mode)
- [Cấu hình nâng cao](#cấu-hình-nâng-cao)
- [Debugging Backend](#debugging-backend)
- [Monitoring & Logging](#monitoring--logging)
- [Vấn đề thường gặp](#vấn-đề-thường-gặp)
- [API Endpoints](#api-endpoints)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

---

## Tổng quan Backend

Backend của Flowise là một **Node.js Express application** xử lý:

- REST API requests từ Frontend
- Chatflow execution và prediction
- User authentication và authorization
- File upload và storage
- Database operations (TypeORM)
- Queue processing (BullMQ)
- Real-time updates (Socket.io - optional)

### Kiến trúc Backend

```
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   Express Application                    │   │
│   │                                                         │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │   │
│   │   │   Routes    │  │ Controllers │  │  Services   │    │   │
│   │   │  (API def)  │  │ (Handlers)  │  │ (Business)  │    │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘    │   │
│   │                                                         │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │   │
│   │   │ Middleware  │  │   Errors    │  │   Queue     │    │   │
│   │   └─────────────┘  └─────────────┘  │  (BullMQ)   │    │   │
│   │                                     └─────────────┘    │   │
│   └─────────────────────────────────────────────────────────┘   │
│                            │                                   │
│                            ▼                                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                   Data Layer                             │   │
│   │   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │   │
│   │   │  TypeORM    │  │   Cache     │  │   Nodes     │    │   │
│   │   │ (Database)  │  │   Pool      │  │   Pool      │    │   │
│   │   └─────────────┘  └─────────────┘  └─────────────┘    │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cấu trúc Backend

### Thư mục chính

```
packages/server/
├── bin/                           # CLI executables
│   ├── run                        # Main CLI script
│   └── dev                        # Dev CLI script
│
├── src/                           # Source code
│   ├── commands/                  # CLI commands
│   │   ├── start.ts              # Start command
│   │   ├── worker.ts             # Worker command
│   │   └── user.ts               # User management command
│   │
│   ├── controllers/               # HTTP request handlers
│   │   ├── chatflow/             # Chatflow operations
│   │   ├── prediction/           # Prediction operations
│   │   ├── credentials/          # Credential management
│   │   ├── nodes/                # Node operations
│   │   ├── chatmessage/          # Chat messages
│   │   └── ...
│   │
│   ├── routes/                   # API route definitions
│   │   ├── v1/                   # v1 API routes
│   │   │   ├── chatflow.ts
│   │   │   ├── prediction.ts
│   │   │   └── ...
│   │   ├── index.ts              # Route registration
│   │   └── ...
│   │
│   ├── services/                 # Business logic
│   │   ├── nodes/               # Node service
│   │   ├── chatflow/            # Chatflow service
│   │   ├── prediction/          # Prediction service
│   │   └── ...
│   │
│   ├── database/                 # Database layer
│   │   ├── entities/            # TypeORM entities
│   │   └── migrations/          # Migrations
│   │
│   ├── queue/                    # BullMQ queue
│   │   ├── queues/              # Queue definitions
│   │   └── handlers/            # Job handlers
│   │
│   ├── middlewares/              # Express middlewares
│   │   ├── auth/                # Authentication
│   │   ├── errors/              # Error handling
│   │   └── ...
│   │
│   ├── utils/                    # Utility functions
│   │   ├── logger.ts            # Winston logger
│   │   ├── telemetry.ts         # Telemetry
│   │   └── ...
│   │
│   ├── errors/                   # Custom errors
│   │   ├── internalFlowiseError/
│   │   └── utils/
│   │
│   ├── index.ts                  # App entry point
│   ├── DataSource.ts             # Database config
│   ├── NodesPool.ts              # Nodes pool
│   └── ...
│
├── test/                         # Tests
│   ├── routes/                   # Route tests
│   └── index.test.ts
│
├── .env                          # Environment config
├── .env.example                  # Environment example
├── package.json
├── tsconfig.json
└── jest.config.js
```

### Entry point chính

**`packages/server/src/index.ts`:**

```typescript
import express from 'express'
import { DataSource } from './DataSource'
import { App } from './App'
import { createServer } from 'http'
import logger from './utils/logger'

// Khởi tạo DataSource (Database connection)
const AppDataSource = new DataSource({
    type: 'sqlite',
    database: process.env.DATABASE_PATH || './flowise.db'
    // ... các config khác
})

// Khởi tạo Express app
const app = express()

// Setup routes, middlewares, etc.
App.setup(app, AppDataSource)

// Start server
const server = createServer(app)
server.listen(process.env.PORT || 3000, () => {
    logger.info(`Server started on port ${process.env.PORT || 3000}`)
})

export { AppDataSource, app, server }
```

---

## Các cách chạy Backend

Flowise Backend có thể được chạy ở nhiều modes khác nhau:

| Mode                | Command            | Mục đích              |
| ------------------- | ------------------ | --------------------- |
| **Production**      | `pnpm start`       | Chạy production build |
| **Development**     | `pnpm dev`         | Dev với hot reload    |
| **Worker**          | `./bin/run worker` | Process queue jobs    |
| **User Management** | `./bin/run user`   | Quản lý users         |
| **OCLIF Dev**       | `./bin/dev start`  | Development với OCLIF |

---

## Development Mode

### Chạy Development Mode

```bash
# Từ thư mục gốc
cd ~/projects/Flowise

# Chỉ chạy backend
cd packages/server
pnpm dev

# Hoặc chạy tất cả packages (backend + frontend)
cd ../..
pnpm dev
```

### Đặc điểm của Development Mode

```
┌─────────────────────────────────────────────────────────────┐
│                  DEVELOPMENT MODE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Hot Module Replacement (HMR)                            │
│  ✅ TypeScript compilation on-the-fly                       │
│  ✅ Detailed error messages                                 │
│  ✅ Source maps cho debugging                               │
│  ✅ Auto-restart khi có file changes                       │
│  ✅ Detailed logs trong terminal                            │
│                                                             │
│  ⚠️  Chậm hơn production build                              │
│  ⚠️  Sử dụng nhiều RAM hơn                                  │
│  ⚠️  Không nên dùng cho production                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Khi thành công, bạn sẽ thấy:

```
[nodemon] 2.0.x
[nodemon] to restart at any time, enter `rs`
[nodemon] watching dir(s): src/**
[nodemon] starting `ts-node src/index.ts`

[server]: Data Source has been initialized!
[server]: Connected to the database
[server]: Server started on port 3000
[server]: [nodemon] watching 35 files - restart due to changes...
```

### Cấu hình nodemon

File `packages/server/nodemon.json`:

```json
{
    "watch": ["src"],
    "ext": "ts,json",
    "ignore": ["src/**/*.spec.ts", "src/**/*.test.ts"],
    "exec": "ts-node src/index.ts"
}
```

### Tùy chỉnh Development Mode

**Sử dụng `ts-node` trực tiếp:**

```bash
# Chạy với ts-node
cd packages/server
npx ts-node src/index.ts

# Với custom port
PORT=3001 npx ts-node src/index.ts
```

**Sử dụng `tsc-watch`:**

```bash
# Với tsc-watch (compile + restart)
cd packages/server
npx tsc-watch --onSuccess "node dist/index.js"
```

---

## Production Mode

### Build trước khi chạy

```bash
# Build server package
cd ~/projects/Flowise
pnpm --filter server build

# Hoặc build tất cả
pnpm build
```

### Chạy Production Mode

```bash
# Từ thư mục gốc
pnpm start

# Hoặc chạy trực tiếp
cd packages/server
./bin/run start

# Hoặc chạy dist file
cd packages/server/dist
node index.js
```

### Đặc điểm của Production Mode

```
┌─────────────────────────────────────────────────────────────┐
│                  PRODUCTION MODE                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Nhanh hơn development mode                              │
│  ✅ Sử dụng ít RAM hơn                                      │
│  ✅ Optimized build                                         │
│  ✅ Ready cho deployment                                    │
│                                                             │
│  ⚠️  Không có hot reload                                    │
│  ⚠️  Cần restart khi có thay đổi code                       │
│  ⚠️  Errors không chi tiết bằng dev mode                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Khi thành công, bạn sẽ thấy:

```
[server]: Data Source has been initialized!
[server]: Connected to the database
[server]: Server started on port 3000
```

### Chạy như service (Linux)

**Systemd service:**

```bash
# Tạo systemd service file
sudo nano /etc/systemd/system/flowise.service
```

```ini
[Unit]
Description=Flowise Server
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/Flowise
ExecStart=/usr/bin/pnpm start
Restart=on-failure
Environment=NODE_ENV=production
EnvironmentFile=/home/ubuntu/Flowise/.env

[Install]
WantedBy=multi-user.target
```

```bash
# Enable và start service
sudo systemctl enable flowise
sudo systemctl start flowise
sudo systemctl status flowise
```

**PM2 process manager:**

```bash
# Cài đặt PM2
npm install -g pm2

# Tạo ecosystem file
cat > ecosystem.config.js << 'EOF'
module.exports = {
  apps: [{
    name: 'flowise',
    script: './bin/run',
    args: 'start',
    cwd: '/home/ubuntu/Flowise/packages/server',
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

# Start với PM2
pm2 start ecosystem.config.js
pm2 status
pm2 logs flowise
```

---

## Worker Mode

Worker Mode được sử dụng để **process background jobs** từ queue (BullMQ).

### Khi nào cần Worker Mode?

```
┌─────────────────────────────────────────────────────────────┐
│                  KHI NÀO CẦN WORKER MODE?                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Long-running predictions                                 │
│  ✅ Batch processing                                        │
│  ✅ Heavy computations                                      │
│  ✅ Email notifications                                     │
│  ✅ Report generation                                       │
│                                                             │
│  ❌ Không cần cho simple chatflows                          │
│  ❌ Không cần khi chỉ có 1 user                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Chạy Worker Mode

```bash
# Từ thư mục server
cd packages/server

# macOS/Linux
./bin/run worker

# Windows
cd bin && run worker
```

### Khi thành công, bạn sẽ thấy:

```
[server]: Worker started
[server]: Listening for jobs...
[server]: Processing job [job_id] - prediction
[server]: Job [job_id] completed
```

### Cấu hình Worker

**Queue configuration trong `.env`:**

```env
# Queue name
QUEUE_NAME=flowise

# Number of workers
WORKER_CONCURRENCY=1

# Job retry attempts
QUEUE_RETRY_ATTEMPTS=3

# Job retry delay (ms)
QUEUE_RETRY_DELAY=5000
```

---

## User Management Mode

User Management Mode cho phép **quản lý users** (create, list, delete).

### Các lệnh có sẵn

```bash
# Từ thư mục server
cd packages/server

# Hiển thị help
./bin/run user --help

# Tạo user mới
./bin/run user create

# Liệt kê users
./bin/run user list

# Xóa user
./bin/run user delete

# Cập nhật password
./bin/run user reset-password
```

### Tạo user mới

```bash
./bin/run user create

# Output:
# ? Enter your name: John Doe
# ? Enter your email: john@example.com
# ? Enter your password: *********
# ? Role (admin/user): admin
# User created successfully!
```

---

## Cấu hình nâng cao

### Environment Variables chi tiết

```env
# ===========================================
# SERVER CONFIGURATION
# ===========================================

# Port
PORT=3000

# Debug mode - bật debug logging
DEBUG=*

# Log level
LOG_LEVEL=info

# App mode: queue hoặc main
MODE=main

# ===========================================
# DATABASE CONFIGURATION
# ===========================================

DATABASE_TYPE=sqlite
DATABASE_PATH=~/.flowise

# MySQL/PostgreSQL config (nếu dùng)
# DATABASE_HOST=localhost
# DATABASE_PORT=3306
# DATABASE_USER=root
# DATABASE_PASSWORD=secret
# DATABASE_NAME=flowise

# ===========================================
# SECURITY CONFIGURATION
# ===========================================

SECRETKEY_PATH=~/.flowise
# FLOWISE_SECRETKEY_OVERWRITE=your_secret_key

# ===========================================
# STORAGE CONFIGURATION
# ===========================================

STORAGE_TYPE=local
BLOB_STORAGE_PATH=~/.flowise/storage

# ===========================================
# CORS CONFIGURATION
# ===========================================

CORS_ORIGINS=http://localhost:8080

# ===========================================
# QUEUE CONFIGURATION
# ===========================================

QUEUE_NAME=flowise
QUEUE_RETRY_ATTEMPTS=3
QUEUE_RETRY_DELAY=5000

# ===========================================
# FEATURE FLAGS
# ===========================================

# SHOW_COMMUNITY_NODES=true
# DISABLED_NODES=CustomTool,PythonFunction

# ===========================================
# TELEMETRY
# ===========================================

# DISABLE_TELEMETRY=true
```

### SSL/HTTPS Configuration

**Sử dụng nginx reverse proxy:**

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Chạy với SSL termination:**

```bash
# Sử dụng nginx với Let's Encrypt
sudo apt install nginx certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```

### Rate Limiting

```typescript
// Thêm trong src/index.ts
import rateLimit from 'express-rate-limit'

const limiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 phút
    max: 100, // Giới hạn 100 requests per windowMs
    message: 'Too many requests from this IP'
})

app.use('/api/', limiter)
```

---

## Debugging Backend

### Debug với VS Code

**Tạo `.vscode/launch.json`:**

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Debug Flowise Server",
            "runtimeExecutable": "pnpm",
            "runtimeArgs": ["start"],
            "cwd": "${workspaceFolder}/packages/server",
            "skipFiles": ["<node_internals>/**"],
            "env": {
                "NODE_OPTIONS": "--inspect"
            }
        },
        {
            "type": "node",
            "request": "launch",
            "name": "Debug Dev Server",
            "runtimeExecutable": "pnpm",
            "runtimeArgs": ["dev"],
            "cwd": "${workspaceFolder}/packages/server",
            "skipFiles": ["<node_internals>/**"],
            "console": "integratedTerminal"
        }
    ]
}
```

**Debug steps:**

1. Mở file cần debug trong VS Code
2. Set breakpoints (click vào số dòng)
3. Chạy "Debug Flowise Server" configuration
4. Trigger API call
5. Watch variables ở Debug panel

### Debug với Chrome DevTools

```bash
# Chạy server với inspect flag
cd packages/server
node --inspect src/index.ts

# Mở Chrome và truy cập
chrome://inspect

# Click "Open dedicated DevTools for Node"
```

### Debug Logs

**Bật debug mode:**

```bash
# Bật tất cả debug logs
export DEBUG=*
pnpm start

# Chỉ bật specific module
export DEBUG=flowise:chatflow,flowise:prediction
pnpm start
```

**Categories có sẵn:**

```bash
# All
DEBUG=*

# By module
DEBUG=flowise:*
DEBUG=flowise:chatflow
DEBUG=flowise:prediction
DEBUG=flowise:nodes
DEBUG=flowise:database
DEBUG=flowise:queue
```

### Log Files

**Cấu hình log file trong `.env`:**

```env
LOG_PATH=./logs
LOG_LEVEL=info
LOG_JSON_SPACES=2
```

**Xem logs:**

```bash
# Xem logs theo thời gian thực
tail -f logs/flowise.log

# Xem errors
tail -f logs/flowise.log | grep ERROR

# Xem specific timeframe
grep "2024-01-22" logs/flowise.log
```

---

## Monitoring & Logging

### Prometheus Metrics

Flowise tích hợp Prometheus metrics:

```bash
# Metrics endpoint
curl http://localhost:3000/metrics
```

**Metrics có sẵn:**

```
# HELP http_request_total Total number of HTTP requests
# TYPE http_request_total counter
http_request_total{method="GET",path="/api/v1/ping"} 123

# HELP process_cpu_user_seconds_total Total user CPU time spent in seconds
# TYPE process_cpu_user_seconds_total counter
process_cpu_user_seconds_total 1.234

# HELP process_memory_heap_bytes Process heap memory bytes
# TYPE process_memory_heap_bytes gauge
process_memory_heap_bytes 52428800
```

### Health Check Endpoints

```bash
# Basic health check
curl http://localhost:3000/api/v1/ping

# Detailed health check
curl http://localhost:3000/api/v1/health
```

**Response:**

```json
{
    "status": "ok",
    "timestamp": "2024-01-22T10:00:00.000Z",
    "uptime": 123456,
    "database": "connected",
    "memory": {
        "heapUsed": "50MB",
        "heapTotal": "100MB"
    }
}
```

### Winston Logger

**Logger configuration:**

```typescript
// src/utils/logger.ts
import winston from 'winston'

const logger = winston.createLogger({
    level: process.env.LOG_LEVEL || 'info',
    format: winston.format.combine(winston.format.timestamp(), winston.format.json()),
    transports: [
        new winston.transports.Console(),
        new winston.transports.File({
            filename: 'logs/error.log',
            level: 'error'
        }),
        new winston.transports.File({
            filename: 'logs/combined.log'
        })
    ]
})

export default logger
```

**Sử dụng logger:**

```typescript
import logger from '../utils/logger'

// Các levels: error, warn, info, http, verbose, debug, silly
logger.error('This is an error', { error })
logger.warn('This is a warning')
logger.info('This is info', { data })
logger.debug('Debug information')
```

---

## Vấn đề thường gặp

### Issue 1: Port already in use

**Lỗi:**

```
Error: listen EADDRINUSE: address already in use :::3000
```

**Giải pháp:**

```bash
# Tìm process đang dùng port 3000
lsof -i :3000
# hoặc
netstat -ano | findstr :3000

# Kill process
kill -9 <PID>

# Hoặc đổi port
PORT=3001 pnpm start
```

### Issue 2: Database connection failed

**Lỗi:**

```
Error: Connection failed: connect ECONNREFUSED 127.0.0.1:3306
```

**Giải pháp:**

```bash
# Kiểm tra database status
# MySQL
sudo systemctl status mysql

# PostgreSQL
sudo systemctl status postgresql

# Kiểm tra credentials trong .env
# Đảm bảo database đã được tạo
```

### Issue 3: Out of memory

**Lỗi:**

```
FATAL ERROR: Reached heap limit Allocation failed
```

**Giải pháp:**

```bash
# Tăng heap size
export NODE_OPTIONS="--max-old-space-size=4096"
pnpm start

# Hoặc chạy worker mode riêng
./bin/run worker
```

### Issue 4: CORS errors

**Lỗi:**

```
Access to XMLHttpRequest has been blocked by CORS policy
```

**Giải pháp:**

```bash
# Thêm origin vào .env
CORS_ORIGINS=http://localhost:8080,https://your-domain.com

# Restart server
```

### Issue 5: Modules not found

**Lỗi:**

```
Error: Cannot find module 'some-module'
```

**Giải pháp:**

```bash
# Reinstall dependencies
cd packages/server
rm -rf node_modules
pnpm install

# Rebuild
pnpm build
```

### Issue 6: Queue not processing

**Lỗi:** Jobs stuck trong queue

**Giải pháp:**

```bash
# Kiểm tra worker đang chạy
ps aux | grep worker

# Start worker
./bin/run worker &

# Kiểm tra queue status
curl http://localhost:3000/api/v1/queue/status
```

---

## API Endpoints

### Core Endpoints

| Method | Endpoint          | Mô tả           |
| ------ | ----------------- | --------------- |
| GET    | `/api/v1/ping`    | Health check    |
| GET    | `/api/v1/health`  | Detailed health |
| GET    | `/api/v1/version` | Version info    |

### Chatflow Endpoints

| Method | Endpoint                | Mô tả              |
| ------ | ----------------------- | ------------------ |
| GET    | `/api/v1/chatflows`     | List all chatflows |
| POST   | `/api/v1/chatflows`     | Create chatflow    |
| GET    | `/api/v1/chatflows/:id` | Get chatflow       |
| PUT    | `/api/v1/chatflows/:id` | Update chatflow    |
| DELETE | `/api/v1/chatflows/:id` | Delete chatflow    |

### Prediction Endpoints

| Method | Endpoint                                | Mô tả             |
| ------ | --------------------------------------- | ----------------- |
| POST   | `/api/v1/prediction/:chatflowId`        | Get prediction    |
| POST   | `/api/v1/prediction/:chatflowId/stream` | Stream prediction |

### Node Endpoints

| Method | Endpoint              | Mô tả             |
| ------ | --------------------- | ----------------- |
| GET    | `/api/v1/nodes`       | List all nodes    |
| GET    | `/api/v1/nodes/:name` | Get node config   |
| POST   | `/api/v1/nodes/load`  | Load node options |

### Credentials Endpoints

| Method | Endpoint                  | Mô tả             |
| ------ | ------------------------- | ----------------- |
| GET    | `/api/v1/credentials`     | List credentials  |
| POST   | `/api/v1/credentials`     | Create credential |
| GET    | `/api/v1/credentials/:id` | Get credential    |
| DELETE | `/api/v1/credentials/:id` | Delete credential |

---

## Tài liệu liên quan

### Tài liệu trong ai-docs2s

| File                                           | Mô tả              |
| ---------------------------------------------- | ------------------ |
| [01-OVERVIEW.md](./01-OVERVIEW.md)             | Tổng quan dự án    |
| [02-INSTALLATION.md](./02-INSTALLATION.md)     | Cài đặt môi trường |
| [04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md) | Chạy Frontend      |
| [05-ARCHITECTURE.md](./05-ARCHITECTURE.md)     | Kiến trúc chi tiết |
| [07-DEBUGGING.md](./07-DEBUGGING.md)           | Debugging guide    |

### Tài liệu bên ngoài

- [Express.js Documentation](https://expressjs.com/)
- [TypeORM Documentation](https://typeorm.io/)
- [BullMQ Documentation](https://docs.bullmq.io/)
- [Winston Documentation](https://github.com/winstonjs/winston)

---

## ✅ Checklist Backend

- [ ] Backend chạy thành công (`pnpm start`)
- [ ] Health check trả về OK (`curl http://localhost:3000/api/v1/ping`)
- [ ] Frontend có thể kết nối (CORS đã cấu hình)
- [ ] Database hoạt động (không có connection errors)
- [ ] Logs được ghi đúng (`LOG_PATH` đã cấu hình)
- [ ] Hiểu các API endpoints chính

---

## 🔜 Bước tiếp theo

Tiếp tục với tài liệu tiếp theo:

**[04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md)** → Hướng dẫn chi tiết chạy Frontend

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
