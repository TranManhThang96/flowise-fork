# 05. Hướng Dẫn Chạy Backend (Server)

## Tổng Quan

Backend của Flowise là một Express.js server với các tính năng:
- RESTful API
- WebSocket cho real-time communication
- TypeORM cho database operations
- BullMQ cho background job processing
- CLI interface (oclif)

## Cách Chạy

### 1. Development Mode (Khuyến nghị khi phát triển)

```bash
# Từ thư mục root
pnpm dev
```

**Đặc điểm:**
- Hot reload khi thay đổi code
- Chạy cả backend và frontend song song
- Backend: http://localhost:3000
- Frontend: http://localhost:8080

### 2. Chạy Riêng Backend

```bash
# Từ thư mục root
cd packages/server

# Development với hot reload
pnpm dev

# Hoặc production mode
pnpm start
```

### 3. Sử Dụng CLI

```bash
cd packages/server/bin

# Start server
./run start

# Start với options
./run start --port 3001

# Start worker (cho queue processing)
./run worker

# User management
./run user
```

### 4. Production Mode

```bash
# Build trước
pnpm build

# Start production
pnpm start
```

## Cấu Hình Server

### File .env

Tạo file `packages/server/.env`:

```env
# === BASIC ===
PORT=3000

# === DATABASE ===
DATABASE_TYPE=sqlite
DATABASE_PATH=/home/user/.flowise

# === LOGGING ===
DEBUG=true
LOG_LEVEL=info
LOG_PATH=/home/user/.flowise/logs

# === SECURITY ===
FLOWISE_USERNAME=admin
FLOWISE_PASSWORD=your_password

# === CORS ===
CORS_ORIGINS=*
```

### Các Biến Môi Trường Quan Trọng

| Biến | Mô tả | Mặc định |
|------|-------|----------|
| `PORT` | Port server | 3000 |
| `DATABASE_TYPE` | Loại database | sqlite |
| `DATABASE_PATH` | Đường dẫn SQLite | ~/.flowise |
| `DEBUG` | Enable debug mode | false |
| `LOG_LEVEL` | Log level | info |
| `FLOWISE_USERNAME` | Basic auth username | - |
| `FLOWISE_PASSWORD` | Basic auth password | - |

## API Endpoints Chính

### Health Check
```
GET /api/v1/ping
Response: "pong"
```

### Chatflows
```
GET    /api/v1/chatflows              # List all chatflows
POST   /api/v1/chatflows              # Create chatflow
GET    /api/v1/chatflows/:id          # Get chatflow by ID
PUT    /api/v1/chatflows/:id          # Update chatflow
DELETE /api/v1/chatflows/:id          # Delete chatflow
```

### Predictions (Chạy AI)
```
POST   /api/v1/prediction/:chatflowId
Body: {
  "question": "Hello, how are you?",
  "overrideConfig": {}
}
```

### Credentials
```
GET    /api/v1/credentials            # List credentials
POST   /api/v1/credentials            # Create credential
PUT    /api/v1/credentials/:id        # Update credential
DELETE /api/v1/credentials/:id        # Delete credential
```

### Nodes
```
GET    /api/v1/nodes                  # List all available nodes
GET    /api/v1/nodes/:name            # Get node by name
```

## Cấu Trúc Code Backend

```
packages/server/src/
├── index.ts                 # Entry point
├── commands/
│   └── start.ts            # Server startup logic
├── routes/                  # API route definitions
│   └── index.ts            # Route registration
├── controllers/             # Request handlers
├── services/                # Business logic
├── database/
│   ├── entities/           # TypeORM entities
│   └── migrations/         # Database migrations
├── middlewares/             # Express middlewares
└── utils/                   # Utility functions
```

### Flow Xử Lý Request

```
Request
   │
   ▼
┌─────────────────┐
│   Middleware    │  (auth, cors, rate-limit)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│     Routes      │  (route matching)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Controller    │  (request handling)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Service      │  (business logic)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Database      │  (TypeORM)
└────────┬────────┘
         │
         ▼
Response
```

## Debug Backend

### 1. Enable Debug Logs

```env
DEBUG=true
LOG_LEVEL=debug
```

### 2. VS Code Debug

Tạo `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Server",
      "cwd": "${workspaceFolder}/packages/server",
      "runtimeExecutable": "pnpm",
      "runtimeArgs": ["dev"],
      "console": "integratedTerminal"
    }
  ]
}
```

### 3. Xem Logs

```bash
# Logs được lưu tại
tail -f ~/.flowise/logs/flowise.log

# Hoặc xem trong console khi chạy dev mode
```

## Xử Lý Lỗi Thường Gặp

### Lỗi: Port đã được sử dụng
```bash
# Tìm process đang dùng port
lsof -i :3000

# Kill process
kill -9 <PID>

# Hoặc đổi port trong .env
PORT=3001
```

### Lỗi: Database locked (SQLite)
```bash
# Xóa file lock
rm ~/.flowise/*.lock

# Hoặc restart server
```

### Lỗi: Cannot find module
```bash
# Rebuild
pnpm clean
pnpm install
pnpm build
```

### Lỗi: TypeORM migration
```bash
cd packages/server

# Chạy migrations
pnpm typeorm:migration-run

# Nếu cần revert
pnpm typeorm:migration-revert
```

## Queue Mode (Advanced)

Khi cần xử lý nhiều requests đồng thời:

### 1. Cài đặt Redis
```bash
# Ubuntu
sudo apt install redis-server
sudo systemctl start redis

# macOS
brew install redis
brew services start redis

# Docker
docker run -d -p 6379:6379 redis
```

### 2. Cấu hình Queue Mode
```env
MODE=queue
REDIS_URL=redis://localhost:6379
QUEUE_NAME=flowise-queue
```

### 3. Chạy Worker riêng
```bash
# Terminal 1: Main server
cd packages/server/bin
./run start

# Terminal 2: Worker
./run worker
```

## Testing

### Chạy Tests
```bash
cd packages/server

# Unit tests
pnpm test

# E2E tests
pnpm e2e

# Cypress tests
pnpm cypress:open
```

### Test API với cURL

```bash
# Health check
curl http://localhost:3000/api/v1/ping

# List chatflows
curl http://localhost:3000/api/v1/chatflows

# Run prediction
curl -X POST http://localhost:3000/api/v1/prediction/<chatflow-id> \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
```

## Tiếp Theo

Đọc [06-CHAY-FRONTEND.md](./06-CHAY-FRONTEND.md) để hiểu cách chạy Frontend.
