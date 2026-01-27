# 11 - Troubleshooting (Xử lý lỗi thường gặp)

## Mục lục

1. [Lỗi cài đặt](#1-lỗi-cài-đặt)
2. [Lỗi chạy Backend](#2-lỗi-chạy-backend)
3. [Lỗi chạy Frontend](#3-lỗi-chạy-frontend)
4. [Lỗi Database](#4-lỗi-database)
5. [Lỗi khi chạy Chatflow](#5-lỗi-khi-chạy-chatflow)
6. [Lỗi Docker](#6-lỗi-docker)
7. [Lỗi Performance](#7-lỗi-performance)

---

## 1. Lỗi cài đặt

### 1.1. `pnpm: command not found`

**Nguyên nhân**: pnpm chưa được cài đặt hoặc không có trong PATH.

**Giải pháp**:
```bash
# Cài đặt pnpm
npm install -g pnpm

# Hoặc sử dụng corepack (Node.js 16.13+)
corepack enable
corepack prepare pnpm@latest --activate

# Verify
pnpm --version
```

### 1.2. `Node.js version mismatch`

**Nguyên nhân**: Version Node.js không đúng yêu cầu (>=18.15.0 <19.0.0 || ^20).

**Giải pháp**:
```bash
# Kiểm tra version hiện tại
node --version

# Sử dụng nvm để chuyển version
nvm install 20
nvm use 20

# Set default
nvm alias default 20
```

### 1.3. `EACCES: permission denied`

**Nguyên nhân**: Không có quyền ghi vào thư mục npm global.

**Giải pháp**:
```bash
# KHÔNG dùng sudo với npm/pnpm
# Thay vào đó, fix npm permissions

# Option 1: Đổi npm prefix
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Option 2: Sử dụng nvm (khuyến nghị)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

### 1.4. `pnpm install` fails với native modules

**Nguyên nhân**: Thiếu build tools cho native modules.

**Giải pháp**:
```bash
# Ubuntu/Debian
sudo apt-get install -y build-essential python3

# macOS
xcode-select --install

# Windows
npm install -g windows-build-tools
```

### 1.5. `Out of memory` khi build

**Nguyên nhân**: Không đủ RAM cho build process.

**Giải pháp**:
```bash
# Tăng memory limit cho Node.js
export NODE_OPTIONS="--max-old-space-size=4096"

# Sau đó build lại
pnpm build
```

---

## 2. Lỗi chạy Backend

### 2.1. `EADDRINUSE: address already in use`

**Nguyên nhân**: Port 3000 đã được sử dụng bởi process khác.

**Giải pháp**:
```bash
# Tìm process đang dùng port
lsof -i :3000

# Kill process
kill -9 <PID>

# Hoặc đổi port
PORT=3001 pnpm dev
```

### 2.2. `Cannot find module`

**Nguyên nhân**: Dependencies chưa được install hoặc build.

**Giải pháp**:
```bash
# Clean và reinstall
pnpm clean
rm -rf node_modules
rm -rf packages/*/node_modules
pnpm install
pnpm build
```

### 2.3. `Database connection failed`

**Nguyên nhân**: Cấu hình database không đúng.

**Giải pháp**:
```bash
# Kiểm tra .env
cat packages/server/.env

# Đảm bảo thư mục tồn tại (cho SQLite)
mkdir -p $(dirname $DATABASE_PATH)

# Test PostgreSQL connection
psql -h localhost -U postgres -d flowise -c "SELECT 1"
```

### 2.4. `JWT secret not configured`

**Nguyên nhân**: Thiếu JWT secret trong .env.

**Giải pháp**:
```bash
# Thêm vào packages/server/.env
JWT_AUTH_TOKEN_SECRET=$(openssl rand -hex 32)
JWT_REFRESH_TOKEN_SECRET=$(openssl rand -hex 32)
```

### 2.5. `CORS error`

**Nguyên nhân**: Frontend origin không được phép.

**Giải pháp**:
```bash
# Trong packages/server/.env
CORS_ORIGINS=http://localhost:8080,http://localhost:3000

# Hoặc cho development
CORS_ORIGINS=*
```

---

## 3. Lỗi chạy Frontend

### 3.1. `Vite server không start`

**Nguyên nhân**: Port 8080 đã được sử dụng hoặc config lỗi.

**Giải pháp**:
```bash
# Kiểm tra port
lsof -i :8080

# Đổi port trong packages/ui/.env
VITE_PORT=8081

# Clear Vite cache
rm -rf packages/ui/node_modules/.vite
```

### 3.2. `API requests fail (Network Error)`

**Nguyên nhân**: Backend không chạy hoặc proxy config sai.

**Giải pháp**:
```bash
# Đảm bảo backend đang chạy
curl http://localhost:3000/api/v1/ping

# Kiểm tra vite.config.js proxy
# packages/ui/vite.config.js
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:3000',
      changeOrigin: true
    }
  }
}
```

### 3.3. `Hot reload không hoạt động`

**Nguyên nhân**: File watcher limit hoặc cache issue.

**Giải pháp**:
```bash
# Linux: Tăng file watcher limit
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

# Clear cache
rm -rf packages/ui/node_modules/.vite
pnpm dev
```

### 3.4. `Blank page / White screen`

**Nguyên nhân**: JavaScript error hoặc build issue.

**Giải pháp**:
```bash
# Mở DevTools Console để xem error
# F12 -> Console tab

# Rebuild
pnpm build

# Clear browser cache
# Ctrl+Shift+R (hard refresh)
```

---

## 4. Lỗi Database

### 4.1. `SQLite database is locked`

**Nguyên nhân**: Multiple processes đang access database.

**Giải pháp**:
```bash
# Stop tất cả Flowise processes
pkill -f flowise

# Restart
pnpm dev
```

### 4.2. `Migration failed`

**Nguyên nhân**: Database schema không sync.

**Giải pháp**:
```bash
# Backup database trước
cp packages/server/flowise.db packages/server/flowise.db.backup

# Xóa database và chạy lại (development only)
rm packages/server/flowise.db
pnpm dev
```

### 4.3. `PostgreSQL connection refused`

**Nguyên nhân**: PostgreSQL không chạy hoặc config sai.

**Giải pháp**:
```bash
# Kiểm tra PostgreSQL status
sudo systemctl status postgresql

# Start PostgreSQL
sudo systemctl start postgresql

# Test connection
psql -h localhost -U postgres -c "SELECT 1"

# Kiểm tra .env
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=flowise
DATABASE_USER=postgres
DATABASE_PASSWORD=your_password
```

### 4.4. `Credential decryption failed`

**Nguyên nhân**: Encryption key thay đổi hoặc database corrupted.

**Giải pháp**:
```bash
# Xóa credentials cũ và tạo lại
# Trong UI: Settings -> Credentials -> Delete all

# Hoặc trong database
# DELETE FROM credential;
```

---

## 5. Lỗi khi chạy Chatflow

### 5.1. `API key invalid`

**Nguyên nhân**: API key không đúng hoặc hết hạn.

**Giải pháp**:
1. Kiểm tra API key trong Credentials
2. Verify key trên provider dashboard (OpenAI, Anthropic, etc.)
3. Tạo credential mới với key đúng

### 5.2. `Rate limit exceeded`

**Nguyên nhân**: Vượt quá giới hạn API calls.

**Giải pháp**:
- Đợi và thử lại sau
- Upgrade API plan
- Implement caching
- Giảm request frequency

### 5.3. `Context length exceeded`

**Nguyên nhân**: Input quá dài cho model.

**Giải pháp**:
- Giảm số documents trong RAG
- Sử dụng text splitter với chunk size nhỏ hơn
- Chọn model với context window lớn hơn (GPT-4-turbo, Claude 3)

### 5.4. `Vector store connection failed`

**Nguyên nhân**: Vector store không accessible.

**Giải pháp**:
```bash
# Pinecone
# Kiểm tra API key và environment
# Verify index exists

# Qdrant
curl http://localhost:6333/collections

# Chroma
curl http://localhost:8000/api/v1/heartbeat
```

### 5.5. `Tool execution failed`

**Nguyên nhân**: Tool configuration sai hoặc external service down.

**Giải pháp**:
1. Kiểm tra tool configuration
2. Test external service manually
3. Check logs cho error details

---

## 6. Lỗi Docker

### 6.1. `Container không start`

**Nguyên nhân**: Config sai hoặc port conflict.

**Giải pháp**:
```bash
# Xem logs
docker logs flowise

# Kiểm tra port
docker ps -a
lsof -i :3000

# Restart container
docker restart flowise
```

### 6.2. `Volume permission denied`

**Nguyên nhân**: Permission mismatch giữa host và container.

**Giải pháp**:
```bash
# Fix permissions
sudo chown -R 1000:1000 ./flowise-data

# Hoặc trong docker-compose
user: "1000:1000"
```

### 6.3. `Cannot connect to database (Docker)`

**Nguyên nhân**: Network configuration sai.

**Giải pháp**:
```yaml
# docker-compose.yml
services:
  flowise:
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DATABASE_HOST: postgres  # Dùng service name, không phải localhost
```

### 6.4. `Out of disk space`

**Nguyên nhân**: Docker images/volumes chiếm nhiều disk.

**Giải pháp**:
```bash
# Clean unused resources
docker system prune -a

# Remove unused volumes
docker volume prune
```

---

## 7. Lỗi Performance

### 7.1. `Slow response time`

**Nguyên nhân**: Nhiều yếu tố có thể gây chậm.

**Giải pháp**:
- Enable caching (Redis)
- Optimize vector store queries
- Use smaller/faster models
- Reduce document chunk size

### 7.2. `High memory usage`

**Nguyên nhân**: Memory leak hoặc large data processing.

**Giải pháp**:
```bash
# Monitor memory
docker stats flowise

# Increase container memory
docker run -m 4g flowise

# Use queue mode for heavy workloads
MODE=queue
```

### 7.3. `CPU spike during embedding`

**Nguyên nhân**: Local embedding models sử dụng nhiều CPU.

**Giải pháp**:
- Sử dụng cloud embedding (OpenAI, Cohere)
- Batch embedding requests
- Use GPU if available

---

## Debug Tips

### Enable Debug Logging

```bash
# packages/server/.env
LOG_LEVEL=debug
```

### Xem Server Logs

```bash
# Development
pnpm dev  # Logs hiển thị trong terminal

# Production
tail -f packages/server/logs/flowise.log

# Docker
docker logs -f flowise
```

### Browser DevTools

1. **Console**: Xem JavaScript errors
2. **Network**: Xem API requests/responses
3. **Application**: Xem localStorage, cookies

### Database Queries

```bash
# SQLite
sqlite3 packages/server/flowise.db
.tables
SELECT * FROM chat_flow LIMIT 5;

# PostgreSQL
psql -U postgres -d flowise
\dt
SELECT * FROM chat_flow LIMIT 5;
```

---

## Liên hệ hỗ trợ

Nếu vẫn gặp vấn đề sau khi thử các giải pháp trên:

1. **Search existing issues**: https://github.com/FlowiseAI/Flowise/issues
2. **Create new issue** với thông tin:
   - Flowise version
   - Node.js version
   - OS và version
   - Error message đầy đủ
   - Steps to reproduce
3. **Discord community**: https://discord.gg/flowiseai
