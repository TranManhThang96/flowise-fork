# 09. Hướng Dẫn Chạy Với Docker

## Tổng Quan

Flowise cung cấp nhiều cách chạy với Docker:
- **Docker Compose**: Đơn giản, phù hợp development
- **Docker Compose với Queue**: Production với Redis
- **Dockerfile**: Build custom image

## Quick Start với Docker Compose

### 1. Chạy Cơ Bản

```bash
cd docker

# Start Flowise
docker-compose up -d

# Xem logs
docker-compose logs -f

# Stop
docker-compose down
```

**Truy cập:** http://localhost:3000

### 2. File docker-compose.yml

```yaml
version: '3.1'

services:
  flowise:
    image: flowiseai/flowise:latest
    restart: always
    environment:
      - PORT=3000
      - FLOWISE_USERNAME=admin
      - FLOWISE_PASSWORD=your_password
    ports:
      - '3000:3000'
    volumes:
      - ~/.flowise:/root/.flowise
    healthcheck:
      test: wget --no-verbose --tries=1 --spider http://localhost:3000/api/v1/ping || exit 1
      interval: 30s
      timeout: 10s
      retries: 3
```

## Docker Compose với PostgreSQL

### docker-compose-postgres.yml

```yaml
version: '3.8'

services:
  flowise:
    image: flowiseai/flowise:latest
    restart: always
    environment:
      - PORT=3000
      - DATABASE_TYPE=postgres
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_NAME=flowise
      - DATABASE_USER=flowise
      - DATABASE_PASSWORD=flowise_password
      - FLOWISE_USERNAME=admin
      - FLOWISE_PASSWORD=admin_password
    ports:
      - '3000:3000'
    volumes:
      - flowise_data:/root/.flowise
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:15
    restart: always
    environment:
      - POSTGRES_USER=flowise
      - POSTGRES_PASSWORD=flowise_password
      - POSTGRES_DB=flowise
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U flowise']
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  flowise_data:
  postgres_data:
```

### Chạy

```bash
docker-compose -f docker-compose-postgres.yml up -d
```

## Docker Compose với Queue Mode (Production)

### docker-compose-queue.yml

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    restart: always
    ports:
      - '6379:6379'
    volumes:
      - redis_data:/data
    healthcheck:
      test: ['CMD', 'redis-cli', 'ping']
      interval: 10s
      timeout: 5s
      retries: 5

  flowise-main:
    image: flowiseai/flowise:latest
    restart: always
    environment:
      - PORT=3000
      - MODE=queue
      - DATABASE_TYPE=postgres
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_NAME=flowise
      - DATABASE_USER=flowise
      - DATABASE_PASSWORD=flowise_password
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - QUEUE_NAME=flowise-queue
    ports:
      - '3000:3000'
    volumes:
      - flowise_data:/root/.flowise
    depends_on:
      redis:
        condition: service_healthy
      postgres:
        condition: service_healthy

  flowise-worker:
    image: flowiseai/flowise:latest
    restart: always
    command: pnpm start-worker
    environment:
      - MODE=queue
      - DATABASE_TYPE=postgres
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_NAME=flowise
      - DATABASE_USER=flowise
      - DATABASE_PASSWORD=flowise_password
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - QUEUE_NAME=flowise-queue
      - WORKER_CONCURRENCY=10
    volumes:
      - flowise_data:/root/.flowise
    depends_on:
      redis:
        condition: service_healthy
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:15
    restart: always
    environment:
      - POSTGRES_USER=flowise
      - POSTGRES_PASSWORD=flowise_password
      - POSTGRES_DB=flowise
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U flowise']
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  flowise_data:
  postgres_data:
  redis_data:
```

### Chạy

```bash
docker-compose -f docker-compose-queue.yml up -d

# Scale workers
docker-compose -f docker-compose-queue.yml up -d --scale flowise-worker=3
```

## Build Custom Docker Image

### Dockerfile

```dockerfile
FROM node:20-alpine

# Install dependencies
RUN apk add --no-cache git python3 make g++

# Set working directory
WORKDIR /app

# Install pnpm
RUN npm install -g pnpm

# Copy package files
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml turbo.json ./
COPY packages/server/package.json ./packages/server/
COPY packages/ui/package.json ./packages/ui/
COPY packages/components/package.json ./packages/components/

# Install dependencies
RUN pnpm install --frozen-lockfile

# Copy source code
COPY . .

# Build
RUN pnpm build

# Expose port
EXPOSE 3000

# Start command
CMD ["pnpm", "start"]
```

### Build và Run

```bash
# Build image
docker build -t flowise-custom:latest .

# Run container
docker run -d \
  --name flowise \
  -p 3000:3000 \
  -v ~/.flowise:/root/.flowise \
  -e FLOWISE_USERNAME=admin \
  -e FLOWISE_PASSWORD=password \
  flowise-custom:latest
```

## Docker Commands Hữu Ích

### Quản lý Container

```bash
# Xem containers đang chạy
docker ps

# Xem logs
docker logs flowise -f

# Vào container shell
docker exec -it flowise sh

# Restart container
docker restart flowise

# Stop và remove
docker stop flowise && docker rm flowise
```

### Quản lý Volumes

```bash
# List volumes
docker volume ls

# Inspect volume
docker volume inspect flowise_data

# Backup volume
docker run --rm \
  -v flowise_data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/flowise-backup.tar.gz /data

# Restore volume
docker run --rm \
  -v flowise_data:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/flowise-backup.tar.gz -C /
```

### Docker Compose Commands

```bash
# Start services
docker-compose up -d

# Stop services
docker-compose down

# Rebuild và start
docker-compose up -d --build

# Xem logs tất cả services
docker-compose logs -f

# Xem logs 1 service
docker-compose logs -f flowise

# Scale service
docker-compose up -d --scale flowise-worker=3

# Remove volumes khi down
docker-compose down -v
```

## Environment Variables trong Docker

### Cách 1: Inline

```bash
docker run -d \
  -e PORT=3000 \
  -e DATABASE_TYPE=sqlite \
  flowiseai/flowise
```

### Cách 2: File .env

```bash
# Tạo file .env
cat > .env << EOF
PORT=3000
DATABASE_TYPE=postgres
DATABASE_HOST=localhost
EOF

# Run với --env-file
docker run -d --env-file .env flowiseai/flowise
```

### Cách 3: Docker Compose

```yaml
services:
  flowise:
    image: flowiseai/flowise
    env_file:
      - .env
    # hoặc
    environment:
      - PORT=3000
      - DATABASE_TYPE=postgres
```

## Troubleshooting

### Lỗi: Container không start

```bash
# Xem logs
docker logs flowise

# Kiểm tra exit code
docker inspect flowise --format='{{.State.ExitCode}}'
```

### Lỗi: Permission denied

```bash
# Sửa quyền volume
sudo chown -R 1000:1000 ~/.flowise
```

### Lỗi: Port already in use

```bash
# Tìm process dùng port
lsof -i :3000

# Hoặc đổi port mapping
docker run -p 3001:3000 flowiseai/flowise
```

### Lỗi: Out of memory

```bash
# Giới hạn memory
docker run -m 2g flowiseai/flowise

# Trong docker-compose
services:
  flowise:
    deploy:
      resources:
        limits:
          memory: 2G
```

### Lỗi: Database connection refused

```bash
# Kiểm tra network
docker network ls
docker network inspect <network_name>

# Đảm bảo services cùng network
docker-compose up -d  # Tự động tạo network
```

## Production Checklist

- [ ] Sử dụng PostgreSQL thay vì SQLite
- [ ] Cấu hình Redis cho queue mode
- [ ] Set FLOWISE_USERNAME và FLOWISE_PASSWORD
- [ ] Mount volume cho persistent data
- [ ] Cấu hình healthcheck
- [ ] Set resource limits (memory, CPU)
- [ ] Cấu hình logging
- [ ] Setup reverse proxy (nginx/traefik)
- [ ] Enable SSL/TLS
- [ ] Backup strategy cho volumes

## Tiếp Theo

Đọc [10-WORKFLOW-PHAT-TRIEN.md](./10-WORKFLOW-PHAT-TRIEN.md) để hiểu quy trình phát triển.
