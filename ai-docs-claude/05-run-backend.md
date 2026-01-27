# 05 - Hướng dẫn chạy Backend (Server)

## Tổng quan

Backend của Flowise là một Express.js server viết bằng TypeScript, cung cấp REST API và WebSocket cho frontend.

**Location**: `packages/server/`

## Các lệnh chạy Backend

### Development Mode (Khuyến nghị khi phát triển)

```bash
# Từ thư mục root
pnpm dev
```

**Đặc điểm**:
- Hot reload khi thay đổi code
- Chạy cả backend và frontend
- Log level: debug
- Source maps enabled

### Production Mode

```bash
# Build trước
pnpm build

# Chạy production
pnpm start
```

### Chỉ chạy Backend (không có Frontend)

```bash
# Development
cd packages/server
pnpm dev

# Production
cd packages/server
pnpm start
```

## Cấu hình Environment Variables

### File: `packages/server/.env`

#### Cấu hình cơ bản

```bash
# ============================================
# SERVER CONFIGURATION
# ============================================

# Port server lắng nghe
PORT=3000

# Host binding (0.0.0.0 cho Docker)
HOST=localhost

# ============================================
# DATABASE CONFIGURATION
# ============================================

# Loại database: sqlite | postgres | mysql | mariadb
DATABASE_TYPE=sqlite

# Đường dẫn file SQLite (chỉ cho sqlite)
DATABASE_PATH=./flowise.db

# PostgreSQL/MySQL configuration
# DATABASE_HOST=localhost
# DATABASE_PORT=5432
# DATABASE_NAME=flowise
# DATABASE_USER=postgres
# DATABASE_PASSWORD=your_password
# DATABASE_SSL=false

# ============================================
# STORAGE CONFIGURATION
# ============================================

# Loại storage: local | s3 | gcs
STORAGE_TYPE=local

# Đường dẫn lưu files
BLOB_STORAGE_PATH=./storage

# S3 Configuration (nếu STORAGE_TYPE=s3)
# S3_STORAGE_BUCKET_NAME=your-bucket
# S3_STORAGE_ACCESS_KEY_ID=your-access-key
# S3_STORAGE_SECRET_ACCESS_KEY=your-secret-key
# S3_STORAGE_REGION=us-east-1

# ============================================
# LOGGING
# ============================================

# Log level: error | warn | info | verbose | debug
LOG_LEVEL=info

# Đường dẫn lưu log files
LOG_PATH=./logs

# ============================================
# SECURITY
# ============================================

# CORS origins (comma-separated hoặc * cho tất cả)
CORS_ORIGINS=*

# Basic Auth (optional)
# FLOWISE_USERNAME=admin
# FLOWISE_PASSWORD=your_password

# ============================================
# JWT AUTHENTICATION (cho enterprise features)
# ============================================

# JWT_AUTH_TOKEN_SECRET=your-secret-key-min-32-chars
# JWT_REFRESH_TOKEN_SECRET=your-refresh-secret-key
# JWT_ISSUER=flowise
# JWT_AUDIENCE=flowise-users
# JWT_TOKEN_EXPIRY=1h
# JWT_REFRESH_TOKEN_EXPIRY=7d
```

#### Cấu hình nâng cao

```bash
# ============================================
# QUEUE MODE (với Redis)
# ============================================

# MODE=queue
# REDIS_HOST=localhost
# REDIS_PORT=6379
# REDIS_PASSWORD=
# REDIS_USERNAME=

# ============================================
# METRICS & MONITORING
# ============================================

# Enable Prometheus metrics
# ENABLE_METRICS=true
# METRICS_PORT=9090

# OpenTelemetry
# OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318

# ============================================
# RATE LIMITING
# ============================================

# RATE_LIMIT_WINDOW_MS=60000
# RATE_LIMIT_MAX_REQUESTS=100

# ============================================
# FILE UPLOAD
# ============================================

# Max file size in MB
# MAX_FILE_SIZE_MB=50
```

## Cấu trúc thư mục Backend

```
packages/server/
├── src/
│   ├── commands/              # CLI commands
│   │   ├── base.ts           # Base command class
│   │   ├── start.ts          # Start server
│   │   ├── worker.ts         # Queue worker
│   │   └── user.ts           # User management
│   │
│   ├── controllers/           # Request handlers
│   │   ├── chatflows/
│   │   ├── predictions/
│   │   ├── credentials/
│   │   └── ...
│   │
│   ├── database/
│   │   ├── entities/          # TypeORM entities
│   │   │   ├── ChatFlow.ts
│   │   │   ├── ChatMessage.ts
│   │   │   ├── Credential.ts
│   │   │   └── ...
│   │   └── migrations/        # Database migrations
│   │
│   ├── routes/                # API route definitions
│   │   ├── index.ts          # Route aggregator
│   │   ├── chatflows/
│   │   ├── predictions/
│   │   └── ...
│   │
│   ├── services/              # Business logic
│   │   ├── chatflows/
│   │   ├── predictions/
│   │   └── ...
│   │
│   ├── utils/                 # Utilities
│   │   ├── logger.ts
│   │   ├── buildChatflow.ts
│   │   └── ...
│   │
│   ├── Interface.ts           # TypeScript interfaces
│   └── index.ts               # Main entry point
│
├── bin/
│   └── run                    # CLI binary
│
├── dist/                      # Compiled output
├── .env                       # Environment config
├── .env.example               # Environment template
├── package.json
└── tsconfig.json
```

## Entry Point chi tiết

### `src/index.ts`

```typescript
// Main exports
export { App } from './App'
export { start } from './start'
export { getInstance } from './getInstance'
```

### App Class

```typescript
class App {
  app: express.Application

  constructor() {
    this.app = express()
  }

  async initDatabase()      // Khởi tạo TypeORM
  async initMiddleware()    // Setup middleware
  async initRoutes()        // Register routes
  async start()             // Start server
}
```

## API Endpoints chính

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| GET | `/api/v1/chatflows` | Lấy danh sách chatflows |
| POST | `/api/v1/chatflows` | Tạo chatflow mới |
| GET | `/api/v1/chatflows/:id` | Lấy chi tiết chatflow |
| PUT | `/api/v1/chatflows/:id` | Cập nhật chatflow |
| DELETE | `/api/v1/chatflows/:id` | Xóa chatflow |
| POST | `/api/v1/prediction/:id` | Chạy prediction |
| POST | `/api/v1/vector/upsert/:id` | Upsert vectors |

Xem chi tiết tại [08-api-routes.md](./08-api-routes.md)

## Debug Backend

### Sử dụng VS Code Debugger

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Server",
      "skipFiles": ["<node_internals>/**"],
      "program": "${workspaceFolder}/packages/server/dist/index.js",
      "preLaunchTask": "build-server",
      "outFiles": ["${workspaceFolder}/packages/server/dist/**/*.js"],
      "env": {
        "LOG_LEVEL": "debug"
      }
    }
  ]
}
```

### Sử dụng console.log

```typescript
// Trong code
import logger from './utils/logger'

logger.debug('Debug message', { data: someData })
logger.info('Info message')
logger.error('Error message', error)
```

### Xem logs

```bash
# Real-time logs
tail -f packages/server/logs/flowise.log

# Hoặc trong terminal khi chạy dev
pnpm dev
```

## Testing API

### Sử dụng curl

```bash
# Health check
curl http://localhost:3000/api/v1/ping

# Lấy danh sách chatflows
curl http://localhost:3000/api/v1/chatflows

# Tạo prediction
curl -X POST http://localhost:3000/api/v1/prediction/<chatflow-id> \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
```

### Sử dụng Swagger UI

Truy cập: `http://localhost:3000/api-docs`

## Xử lý lỗi thường gặp

### Lỗi: Database connection failed

```bash
# Kiểm tra DATABASE_TYPE và DATABASE_PATH
# Đảm bảo thư mục tồn tại
mkdir -p ./flowise-data
```

### Lỗi: Port already in use

```bash
# Tìm process
lsof -i :3000

# Kill process
kill -9 <PID>

# Hoặc đổi port
PORT=3001 pnpm dev
```

### Lỗi: Module not found

```bash
# Rebuild
pnpm build

# Hoặc clean và install lại
pnpm clean
pnpm install
pnpm build
```

## Tiếp theo

Đọc [06-run-frontend.md](./06-run-frontend.md) để chạy Frontend.
