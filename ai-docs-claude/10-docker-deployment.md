# 10 - Docker Deployment

## Tổng quan

Flowise cung cấp Docker image chính thức để triển khai production.

**Docker Hub**: `flowiseai/flowise`

## Quick Start

### Sử dụng Docker Run

```bash
# Pull image
docker pull flowiseai/flowise

# Run container
docker run -d \
  --name flowise \
  -p 3000:3000 \
  -v flowise_data:/root/.flowise \
  flowiseai/flowise
```

### Sử dụng Docker Compose

```bash
# Di chuyển vào thư mục docker
cd docker

# Copy file env mẫu
cp .env.example .env

# Chỉnh sửa .env theo nhu cầu
nano .env

# Chạy
docker compose up -d
```

## Docker Compose Configuration

### File: `docker/docker-compose.yml`

```yaml
version: '3.8'

services:
  flowise:
    image: flowiseai/flowise
    container_name: flowise
    restart: unless-stopped
    ports:
      - "${PORT:-3000}:3000"
    volumes:
      - flowise_data:/root/.flowise
    environment:
      - PORT=${PORT:-3000}
      - DATABASE_TYPE=${DATABASE_TYPE:-sqlite}
      - DATABASE_PATH=${DATABASE_PATH:-/root/.flowise}
      - FLOWISE_USERNAME=${FLOWISE_USERNAME}
      - FLOWISE_PASSWORD=${FLOWISE_PASSWORD}
      - CORS_ORIGINS=${CORS_ORIGINS:-*}
      - LOG_LEVEL=${LOG_LEVEL:-info}
    networks:
      - flowise-network

volumes:
  flowise_data:

networks:
  flowise-network:
    driver: bridge
```

### File: `docker/.env.example`

```bash
# ============================================
# SERVER
# ============================================
PORT=3000

# ============================================
# DATABASE
# ============================================
DATABASE_TYPE=sqlite
DATABASE_PATH=/root/.flowise

# PostgreSQL (uncomment if using)
# DATABASE_TYPE=postgres
# DATABASE_HOST=postgres
# DATABASE_PORT=5432
# DATABASE_NAME=flowise
# DATABASE_USER=postgres
# DATABASE_PASSWORD=your_password

# ============================================
# AUTHENTICATION
# ============================================
FLOWISE_USERNAME=admin
FLOWISE_PASSWORD=your_secure_password

# ============================================
# SECURITY
# ============================================
CORS_ORIGINS=*

# ============================================
# LOGGING
# ============================================
LOG_LEVEL=info
```

## Docker Compose với PostgreSQL

```yaml
# docker/docker-compose-postgres.yml
version: '3.8'

services:
  flowise:
    image: flowiseai/flowise
    container_name: flowise
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - flowise_data:/root/.flowise
    environment:
      - PORT=3000
      - DATABASE_TYPE=postgres
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_NAME=flowise
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres_password
      - FLOWISE_USERNAME=admin
      - FLOWISE_PASSWORD=admin_password
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - flowise-network

  postgres:
    image: postgres:15-alpine
    container_name: flowise-postgres
    restart: unless-stopped
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres_password
      - POSTGRES_DB=flowise
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - flowise-network

volumes:
  flowise_data:
  postgres_data:

networks:
  flowise-network:
    driver: bridge
```

**Chạy**:
```bash
docker compose -f docker-compose-postgres.yml up -d
```

## Docker Compose với Redis (Queue Mode)

```yaml
# docker/docker-compose-redis.yml
version: '3.8'

services:
  flowise:
    image: flowiseai/flowise
    container_name: flowise
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - PORT=3000
      - MODE=queue
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - DATABASE_TYPE=postgres
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_NAME=flowise
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres_password
    depends_on:
      - postgres
      - redis
    networks:
      - flowise-network

  flowise-worker:
    image: flowiseai/flowise
    container_name: flowise-worker
    restart: unless-stopped
    command: flowise worker
    environment:
      - MODE=queue
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - DATABASE_TYPE=postgres
      - DATABASE_HOST=postgres
      - DATABASE_PORT=5432
      - DATABASE_NAME=flowise
      - DATABASE_USER=postgres
      - DATABASE_PASSWORD=postgres_password
    depends_on:
      - postgres
      - redis
    networks:
      - flowise-network

  postgres:
    image: postgres:15-alpine
    container_name: flowise-postgres
    restart: unless-stopped
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres_password
      - POSTGRES_DB=flowise
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - flowise-network

  redis:
    image: redis:7-alpine
    container_name: flowise-redis
    restart: unless-stopped
    volumes:
      - redis_data:/data
    networks:
      - flowise-network

volumes:
  postgres_data:
  redis_data:

networks:
  flowise-network:
    driver: bridge
```

## Build Docker Image từ source

### Dockerfile

```dockerfile
# Flowise/Dockerfile
FROM node:20-alpine

# Install dependencies
RUN apk add --no-cache git python3 make g++

# Set working directory
WORKDIR /app

# Copy package files
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml turbo.json ./
COPY packages/server/package.json ./packages/server/
COPY packages/ui/package.json ./packages/ui/
COPY packages/components/package.json ./packages/components/
COPY packages/api-documentation/package.json ./packages/api-documentation/

# Install pnpm
RUN npm install -g pnpm

# Install dependencies
RUN pnpm install

# Copy source code
COPY . .

# Build
RUN pnpm build

# Expose port
EXPOSE 3000

# Start command
CMD ["pnpm", "start"]
```

### Build và chạy

```bash
# Build image
docker build -t flowise-custom .

# Run
docker run -d \
  --name flowise-custom \
  -p 3000:3000 \
  -v flowise_data:/root/.flowise \
  flowise-custom
```

## Volume Mounts

### Data Persistence

```bash
# Named volume (recommended)
-v flowise_data:/root/.flowise

# Bind mount (for development)
-v $(pwd)/data:/root/.flowise
```

### Cấu trúc data directory

```
/root/.flowise/
├── flowise.db          # SQLite database
├── storage/            # Uploaded files
│   ├── chatflows/
│   └── ...
└── logs/               # Log files
    └── flowise.log
```

## Environment Variables cho Docker

### Essential

| Variable | Default | Mô tả |
|----------|---------|-------|
| `PORT` | 3000 | Server port |
| `DATABASE_TYPE` | sqlite | Database type |
| `DATABASE_PATH` | /root/.flowise | SQLite path |
| `FLOWISE_USERNAME` | - | Basic auth username |
| `FLOWISE_PASSWORD` | - | Basic auth password |

### Database (PostgreSQL)

| Variable | Mô tả |
|----------|-------|
| `DATABASE_HOST` | PostgreSQL host |
| `DATABASE_PORT` | PostgreSQL port |
| `DATABASE_NAME` | Database name |
| `DATABASE_USER` | Database user |
| `DATABASE_PASSWORD` | Database password |

### Queue Mode

| Variable | Mô tả |
|----------|-------|
| `MODE` | Set to `queue` |
| `REDIS_HOST` | Redis host |
| `REDIS_PORT` | Redis port |
| `REDIS_PASSWORD` | Redis password |

## Health Check

```yaml
healthcheck:
  test: ["CMD", "wget", "--spider", "-q", "http://localhost:3000/api/v1/ping"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

## Logging

### Xem logs

```bash
# Docker logs
docker logs flowise

# Follow logs
docker logs -f flowise

# Tail logs
docker logs --tail 100 flowise
```

### Log rotation

```yaml
services:
  flowise:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

## Reverse Proxy (Nginx)

### nginx.conf

```nginx
server {
    listen 80;
    server_name flowise.example.com;

    location / {
        proxy_pass http://flowise:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Docker Compose với Nginx

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - flowise
    networks:
      - flowise-network
```

## Backup & Restore

### Backup

```bash
# Backup volume
docker run --rm \
  -v flowise_data:/data \
  -v $(pwd)/backup:/backup \
  alpine tar czf /backup/flowise-backup.tar.gz -C /data .

# Backup PostgreSQL
docker exec flowise-postgres pg_dump -U postgres flowise > backup.sql
```

### Restore

```bash
# Restore volume
docker run --rm \
  -v flowise_data:/data \
  -v $(pwd)/backup:/backup \
  alpine tar xzf /backup/flowise-backup.tar.gz -C /data

# Restore PostgreSQL
docker exec -i flowise-postgres psql -U postgres flowise < backup.sql
```

## Troubleshooting

### Container không start

```bash
# Xem logs
docker logs flowise

# Kiểm tra container status
docker ps -a

# Inspect container
docker inspect flowise
```

### Permission issues

```bash
# Fix permissions
docker exec flowise chown -R node:node /root/.flowise
```

### Database connection issues

```bash
# Test database connection
docker exec flowise-postgres pg_isready -U postgres

# Check network
docker network inspect flowise-network
```

## Tiếp theo

Đọc [11-troubleshooting.md](./11-troubleshooting.md) để xử lý các lỗi thường gặp.
