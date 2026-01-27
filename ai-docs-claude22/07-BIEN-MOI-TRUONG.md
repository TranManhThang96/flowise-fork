# 07. Biến Môi Trường

## Tổng Quan

Flowise sử dụng biến môi trường để cấu hình:
- **Server**: `packages/server/.env`
- **UI**: `packages/ui/.env`

## Server Environment Variables

### Cấu Hình Cơ Bản

```env
# === SERVER ===
PORT=3000                        # Port server lắng nghe
HOST=                            # Host binding (default: all interfaces)
```

### Database

```env
# === DATABASE ===
DATABASE_TYPE=sqlite             # sqlite | mysql | mariadb | postgres
DATABASE_PATH=/root/.flowise     # Đường dẫn cho SQLite

# Cho MySQL/PostgreSQL/MariaDB
DATABASE_HOST=localhost
DATABASE_PORT=5432               # 5432 (postgres) | 3306 (mysql)
DATABASE_NAME=flowise
DATABASE_USER=root
DATABASE_PASSWORD=your_password
DATABASE_SSL=false               # Enable SSL connection
DATABASE_SSL_KEY_BASE64=         # SSL key (base64)
```

### Logging

```env
# === LOGGING ===
DEBUG=false                      # Enable debug mode
LOG_PATH=/root/.flowise/logs     # Log file location
LOG_LEVEL=info                   # error | warn | info | verbose | debug
```

### Authentication

```env
# === BASIC AUTH (Simple) ===
FLOWISE_USERNAME=admin           # Basic auth username
FLOWISE_PASSWORD=your_password   # Basic auth password

# === JWT AUTH (Advanced) ===
JWT_AUTH_TOKEN_SECRET=your-secret-key-min-32-chars
JWT_REFRESH_TOKEN_SECRET=your-refresh-secret-key
JWT_ISSUER=flowise
JWT_AUDIENCE=flowise-users
JWT_TOKEN_EXPIRY_IN_MINUTES=360           # 6 hours
JWT_REFRESH_TOKEN_EXPIRY_IN_MINUTES=43200 # 30 days
```

### Security

```env
# === SECURITY ===
CORS_ORIGINS=*                   # Allowed origins (* = all)
IFRAME_ORIGINS=*                 # Allowed iframe origins
FLOWISE_FILE_SIZE_LIMIT=50mb     # Max upload file size
TRUST_PROXY=false                # Trust reverse proxy headers
HTTP_DENY_LIST=                  # Blocked HTTP endpoints
```

### Encryption

```env
# === ENCRYPTION ===
SECRETKEY_STORAGE_TYPE=local     # local | aws
SECRETKEY_PATH=/root/.flowise    # Path to encryption key
FLOWISE_SECRETKEY_OVERWRITE=     # Override encryption key

# AWS KMS (if SECRETKEY_STORAGE_TYPE=aws)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_KMS_KEY_ID=
```

### Storage

```env
# === FILE STORAGE ===
STORAGE_TYPE=local               # local | s3 | gcs
BLOB_STORAGE_PATH=/root/.flowise/storage

# S3 Storage
S3_STORAGE_BUCKET_NAME=
S3_STORAGE_ACCESS_KEY_ID=
S3_STORAGE_SECRET_ACCESS_KEY=
S3_STORAGE_REGION=us-east-1
S3_ENDPOINT_URL=                 # Custom S3 endpoint (MinIO)

# Google Cloud Storage
GCS_BUCKET_NAME=
GCS_PROJECT_ID=
GCS_KEYFILE_PATH=
```

### Queue (Redis)

```env
# === QUEUE MODE ===
MODE=main                        # main | queue
QUEUE_NAME=flowise-queue

# Redis Configuration
REDIS_URL=redis://localhost:6379
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_USERNAME=
REDIS_PASSWORD=
REDIS_TLS=false

# Worker Configuration
WORKER_CONCURRENCY=100000        # Max concurrent jobs
```

### Metrics & Observability

```env
# === METRICS ===
ENABLE_METRICS=false
METRICS_PROVIDER=prometheus      # prometheus | open_telemetry
METRICS_SERVICE_NAME=FlowiseAI
METRICS_INCLUDE_NODE_LABEL=false

# OpenTelemetry
OTEL_EXPORTER_OTLP_ENDPOINT=
OTEL_EXPORTER_OTLP_HEADERS=
```

### Email (SMTP)

```env
# === EMAIL ===
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_USER=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_SECURE=true                 # Use TLS
SENDER_EMAIL=noreply@example.com
```

### Model Configuration

```env
# === AI MODELS ===
MODEL_LIST_CONFIG_JSON=          # Custom model list JSON path
TOOL_FUNCTION_BUILTIN_DEP=       # Built-in tool dependencies
TOOL_FUNCTION_EXTERNAL_DEP=      # External tool dependencies
```

### Rate Limiting

```env
# === RATE LIMITING ===
RATE_LIMIT_WINDOW_MS=60000       # Window in milliseconds
RATE_LIMIT_MAX_REQUESTS=100      # Max requests per window
```

## UI Environment Variables

```env
# === UI SERVER ===
VITE_PORT=8080                   # Dev server port

# === API CONFIGURATION ===
# Uncomment if backend runs on different host
# VITE_API_BASE_URL=http://localhost:3000

# === UI BASE URL ===
# For embedded widgets
# VITE_UI_BASE_URL=http://localhost:3000
```

## Cấu Hình Theo Môi Trường

### Development

```env
# packages/server/.env
PORT=3000
DATABASE_TYPE=sqlite
DATABASE_PATH=./data
DEBUG=true
LOG_LEVEL=debug
CORS_ORIGINS=*
```

### Staging

```env
# packages/server/.env
PORT=3000
DATABASE_TYPE=postgres
DATABASE_HOST=staging-db.example.com
DATABASE_PORT=5432
DATABASE_NAME=flowise_staging
DATABASE_USER=flowise
DATABASE_PASSWORD=staging_password
DATABASE_SSL=true
DEBUG=false
LOG_LEVEL=info
CORS_ORIGINS=https://staging.example.com
FLOWISE_USERNAME=admin
FLOWISE_PASSWORD=staging_admin_password
```

### Production

```env
# packages/server/.env
PORT=3000
DATABASE_TYPE=postgres
DATABASE_HOST=prod-db.example.com
DATABASE_PORT=5432
DATABASE_NAME=flowise_prod
DATABASE_USER=flowise
DATABASE_PASSWORD=super_secure_password
DATABASE_SSL=true
DEBUG=false
LOG_LEVEL=warn
CORS_ORIGINS=https://app.example.com
STORAGE_TYPE=s3
S3_STORAGE_BUCKET_NAME=flowise-prod-storage
S3_STORAGE_ACCESS_KEY_ID=AKIA...
S3_STORAGE_SECRET_ACCESS_KEY=...
S3_STORAGE_REGION=us-east-1
ENABLE_METRICS=true
METRICS_PROVIDER=prometheus

# JWT Auth
JWT_AUTH_TOKEN_SECRET=production-secret-key-very-long
JWT_REFRESH_TOKEN_SECRET=production-refresh-secret-key
```

## Bảng Tham Chiếu Nhanh

### Database Types

| Type | DATABASE_TYPE | Default Port |
|------|---------------|--------------|
| SQLite | sqlite | N/A (file) |
| PostgreSQL | postgres | 5432 |
| MySQL | mysql | 3306 |
| MariaDB | mariadb | 3306 |

### Log Levels

| Level | Mô tả |
|-------|-------|
| error | Chỉ errors |
| warn | Errors + warnings |
| info | + Info messages (default) |
| verbose | + Verbose output |
| debug | Tất cả logs |

### Storage Types

| Type | STORAGE_TYPE | Mô tả |
|------|--------------|-------|
| Local | local | Lưu trên disk |
| S3 | s3 | AWS S3 hoặc S3-compatible |
| GCS | gcs | Google Cloud Storage |

## Lưu Ý Bảo Mật

1. **KHÔNG commit file .env vào git**
   ```bash
   # .gitignore đã có
   .env
   ```

2. **Sử dụng secrets manager cho production**
   - AWS Secrets Manager
   - HashiCorp Vault
   - Kubernetes Secrets

3. **Rotate secrets định kỳ**
   - JWT secrets
   - Database passwords
   - API keys

4. **Giới hạn CORS trong production**
   ```env
   # Không dùng * trong production
   CORS_ORIGINS=https://app.example.com,https://admin.example.com
   ```

## Tiếp Theo

Đọc [08-DATABASE.md](./08-DATABASE.md) để hiểu chi tiết cấu hình database.
