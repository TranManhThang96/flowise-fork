# Cách Chạy Backend Flowise

Tài liệu này hướng dẫn bạn cách setup và chạy backend của Flowise trên máy local.

## 📋 Mục Lục

- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cài đặt môi trường](#cài-đặt-môi trường)
- [Cấu hình môi trường](#cấu-hình-môi trường)
- [Cách chạy backend](#cách-chạy-backend)
- [Khởi tạo database](#khởi-tạo-database)
- [Debugging](#debugging)
- [Vấn đề thường gặp](#vấn-đề-thường-gặp)

---

## Yêu cầu hệ thống

### Minimum Requirements

| Yêu cầu | Version                          | Kiểm tra         |
| ------- | -------------------------------- | ---------------- |
| Node.js | >=18.15.0 <19.0.0 hoặc ^20       | `node --version` |
| pnpm    | >=9                              | `pnpm --version` |
| Git     | bất kỳ                           | `git --version`  |
| RAM     | Tối thiểu 4GB (khuyến nghị 8GB+) | -                |
| Disk    | Tối thiểu 2GB free space         | -                |

### Hệ điều hành hỗ trợ

- ✅ macOS
- ✅ Linux (Ubuntu, Debian, CentOS, v.v.)
- ✅ Windows 10/11 (WSL2 recommended)

---

## Cài đặt môi trường

### Step 1: Clone repository

```bash
# Clone repository từ GitHub
git clone https://github.com/FlowiseAI/Flowise.git

# Hoặc clone từ fork của bạn
git clone https://github.com/YOUR_USERNAME/Flowise.git

# Di chuyển vào thư mục dự án
cd Flowise
```

### Step 2: Cài đặt pnpm (nếu chưa có)

```bash
# Cài đặt pnpm global
npm install -g pnpm

# Kiểm tra phiên bản
pnpm --version
# Output: 9.x.x
```

### Step 3: Install dependencies

```bash
# Install tất cả dependencies cho cả 3 packages
pnpm install

# Quá trình này sẽ:
# - Cài đặt dependencies cho packages/server
# - Cài đặt dependencies cho packages/ui
# - Cài đặt dependencies cho packages/components
# - Link internal packages với nhau
```

⏱️ **Thời gian**: ~5-10 phút tùy tốc độ mạng

### Step 4: Build packages

```bash
# Build tất cả packages
pnpm build

# Quá trình này sẽ:
# - TypeScript compilation cho server & components
# - Build UI với Vite
# - Copy assets và files cần thiết
```

⏱️ **Thời gian**: ~10-20 phút

**Nếu gặp lỗi "JavaScript heap out of memory"**:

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

---

## Cấu hình môi trường

### Step 1: Tạo file .env

Backend cần file `.env` để hoạt động. Copy từ file example:

```bash
# Di chuyển vào thư mục server
cd packages/server

# Copy file .env.example thành .env
cp .env.example .env
```

### Step 2: Cấu hình các biến môi trường quan trọng

Mở file `.env` và chỉnh sửa các biến sau:

```bash
# Port cho backend server
PORT=3000

# Debug mode (true/false)
# Enable để xem detailed logs
DEBUG=

# Database type: sqlite, mysql, postgres
DATABASE_TYPE=sqlite

# Database path (nếu dùng SQLite)
DATABASE_PATH=/your-home-dir/.flowise

# Database config (nếu dùng MySQL/PostgreSQL)
# DATABASE_HOST=localhost
# DATABASE_PORT=3306
# DATABASE_USER=root
# DATABASE_PASSWORD=your_password
# DATABASE_NAME=flowise

# API Key encryption path
SECRETKEY_PATH=/path/to/packages/server

# Storage type cho uploaded files: local, s3, gcs
STORAGE_TYPE=local

# Local storage path (nếu dùng local)
BLOB_STORAGE_PATH=/your-home-dir/.flowise/storage

# CORS origins (nếu cần)
# CORS_ORIGINS=http://localhost:8080

# Log level: error, info, verbose, debug
LOG_LEVEL=info
```

### Step 3: Database setup

**Nếu dùng SQLite (mặc định)**:

- Không cần cấu hình thêm, database sẽ tự động tạo

**Nếu dùng MySQL/PostgreSQL**:

1. Tạo database:

```sql
-- MySQL
CREATE DATABASE flowise CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- PostgreSQL
CREATE DATABASE flowise;
```

2. Update `.env` với database credentials

3. Chạy migrations:

```bash
cd packages/server
pnpm typeorm migration:run -d ./src/utils/typeormDataSource.ts
```

---

## Cách chạy backend

### Mode 1: Production Mode (Recommended)

Đây là mode chuẩn, chạy production build:

```bash
# Từ root directory
pnpm start

# Hoặc chạy trực tiếp trong package server
cd packages/server

# macOS/Linux
./bin/run start

# Windows
cd bin && run start
```

🚀 **Backend sẽ chạy tại**: `http://localhost:3000`

### Mode 2: Development Mode với Auto-reload

Đây là mode cho development, code sẽ tự reload khi có thay đổi:

```bash
# Từ root directory, chạy cả backend và frontend
pnpm dev

# Hoặc chỉ chạy backend
cd packages/server
pnpm dev
```

🔥 **Backend dev server**: `http://localhost:3000`

### Mode 3: Worker Mode (cho queue processing)

Nếu bạn cần chạy worker để process queue jobs:

```bash
cd packages/server

# macOS/Linux
./bin/run worker

# Windows
cd bin && run worker
```

### Mode 4: User Management Mode

Để tạo user mới hoặc manage users:

```bash
cd packages/server

# macOS/Linux
./bin/run user

# Windows
cd bin && run user
```

---

## Kiểm tra backend đã chạy thành công

### Test 1: Health check endpoint

```bash
curl http://localhost:3000/api/v1/ping
```

**Expected output**:

```json
{
    "status": "ok"
}
```

### Test 2: Check API documentation

Mở browser tại: `http://localhost:3000/docs`

### Test 3: Check database connection

Logs trong terminal sẽ hiển thị:

```
[server]: Data Source has been initialized!
[server]: Connected to the database
[server]: Server started on port 3000
```

### Test 4: Check components loaded

```bash
curl http://localhost:3000/api/v1/nodes
```

**Expected output**: JSON array với danh sách tất cả nodes

---

## Khởi tạo database

### Run migrations (nếu cần)

Migrations tự động chạy khi server start, nhưng bạn có thể chạy thủ công:

```bash
cd packages/server

# Run migrations
pnpm typeorm migration:run -d ./src/utils/typeormDataSource.ts

# Revert last migration (nếu cần)
pnpm typeorm migration:revert -d ./src/utils/typeormDataSource.ts
```

### Create custom migration

```bash
cd packages/server

# Tạo migration mới
pnpm typeorm migration:generate -d ./src/utils/typeormDataSource.ts -n YourMigrationName
```

---

## Debugging

### Debug với VS Code

Tạo file `.vscode/launch.json`:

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
        }
    ]
}
```

Sau đó:

1. Mở file bạn muốn debug trong `packages/server/src`
2. Set breakpoints
3. Chạy configuration "Debug Flowise Server"

### Debug logs

Enable debug mode trong `.env`:

```bash
DEBUG=*
```

Hoặc xem logs:

```bash
# Logs được lưu tại (nếu cấu hình LOG_PATH)
tail -f /path/to/logs/flowise.log

# Hoặc xem logs trực tiếp trong terminal
```

### Common debugging commands

```bash
# Xóa database và build lại
rm -rf ~/.flowise
pnpm build
pnpm start

# Xóa node_modules và cài lại
pnpm nuke
pnpm install
pnpm build
```

---

## Vấn đề thường gặp

### Issue 1: Port already in use

**Lỗi**:

```
Error: listen EADDRINUSE: address already in use :::3000
```

**Giải pháp**:

```bash
# Tìm process đang dùng port 3000
lsof -i :3000

# Kill process (thay thế PID với actual process ID)
kill -9 <PID>

# Hoặc đổi port trong .env
PORT=3001
```

### Issue 2: Database connection error

**Lỗi**:

```
Error: Access denied for user 'root'@'localhost'
```

**Giải pháp**:

1. Check database credentials trong `.env`
2. Đảm bảo database đã được tạo
3. Check database server đang chạy:

```bash
# MySQL
systemctl status mysql
# hoặc
brew services list | grep mysql

# PostgreSQL
systemctl status postgresql
```

### Issue 3: Module not found

**Lỗi**:

```
Error: Cannot find module 'some-module'
```

**Giải pháp**:

```bash
# Reinstall dependencies
cd packages/server
rm -rf node_modules
pnpm install

# Hoặc reinstall từ root
pnpm nuke
pnpm install
```

### Issue 4: Build errors

**Lỗi**:

```
TypeScript compilation error
```

**Giải pháp**:

```bash
# Increase Node heap size
export NODE_OPTIONS="--max-old-space-size=4096"

# Xóa build artifacts
rm -rf packages/server/dist

# Build lại
pnpm build
```

### Issue 5: CORS errors khi call từ frontend

**Lỗi**:

```
Access to XMLHttpRequest has been blocked by CORS policy
```

**Giải pháp**:
Add frontend origin vào `.env`:

```bash
CORS_ORIGINS=http://localhost:8080
```

### Issue 6: File upload fails

**Lỗi**:

```
Multer Error: File too large
```

**Giải pháp**:
Update trong `.env`:

```bash
FLOWISE_FILE_SIZE_LIMIT=100mb
```

---

## Commands hữu ích

```bash
# Build server
pnpm --filter server build

# Clean build artifacts
pnpm --filter server clean

# Run tests
cd packages/server
pnpm test

# Run single test file
cd packages/server
npx jest test/index.test.ts --no-coverage

# Run tests in watch mode
cd packages/server
npx jest --watch

# Check TypeScript types
cd packages/server
npx tsc --noEmit

# Format code
pnpm format

# Lint code
pnpm lint
pnpm lint-fix
```

---

## Next Steps

- [CHAY-FRONTEND.md](./CHAY-FRONTEND.md) - Hướng dẫn chạy frontend
- [DATABASE-GUIDE.md](./DATABASE-GUIDE.md) - Hướng dẫn làm việc với database
- [QUY-TRINH-DEV.md](./QUY-TRINH-DEV.md) - Quy trình development

---

## Support

Nếu gặp vấn đề không giải quyết được:

1. Check [GitHub Issues](https://github.com/FlowiseAI/Flowise/issues)
2. Join [Discord](https://discord.gg/jbaHfsRVBW)
3. Ask trong team channel

---

_Bài viết cập nhật lần cuối: 2025-01-22_
