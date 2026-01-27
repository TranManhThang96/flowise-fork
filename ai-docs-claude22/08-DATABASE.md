# 08. Hướng Dẫn Cấu Hình Database

## Tổng Quan

Flowise sử dụng **TypeORM** làm ORM, hỗ trợ nhiều loại database:

| Database | Khuyến nghị | Use Case |
|----------|-------------|----------|
| SQLite | Development | Local dev, testing |
| PostgreSQL | Production | Production, high traffic |
| MySQL | Production | Alternative production |
| MariaDB | Production | MySQL-compatible |

## SQLite (Mặc định)

### Cấu hình

```env
DATABASE_TYPE=sqlite
DATABASE_PATH=/home/user/.flowise
```

### Đặc điểm
- **Ưu điểm**: Không cần cài đặt, file-based, đơn giản
- **Nhược điểm**: Không phù hợp cho production, không hỗ trợ concurrent writes tốt

### File Location
```
~/.flowise/
├── database.sqlite          # Main database file
├── encryption.key           # Encryption key
└── logs/
    └── flowise.log
```

## PostgreSQL (Khuyến nghị Production)

### 1. Cài đặt PostgreSQL

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib

# Start service
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

**macOS:**
```bash
brew install postgresql@15
brew services start postgresql@15
```

**Docker:**
```bash
docker run -d \
  --name flowise-postgres \
  -e POSTGRES_USER=flowise \
  -e POSTGRES_PASSWORD=your_password \
  -e POSTGRES_DB=flowise \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:15
```

### 2. Tạo Database

```bash
# Login vào PostgreSQL
sudo -u postgres psql

# Tạo user và database
CREATE USER flowise WITH PASSWORD 'your_password';
CREATE DATABASE flowise OWNER flowise;
GRANT ALL PRIVILEGES ON DATABASE flowise TO flowise;

# Exit
\q
```

### 3. Cấu hình Flowise

```env
DATABASE_TYPE=postgres
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=flowise
DATABASE_USER=flowise
DATABASE_PASSWORD=your_password
DATABASE_SSL=false
```

### 4. SSL Connection (Production)

```env
DATABASE_SSL=true
DATABASE_SSL_KEY_BASE64=<base64-encoded-ssl-key>
```

## MySQL

### 1. Cài đặt MySQL

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install mysql-server

# Secure installation
sudo mysql_secure_installation
```

**Docker:**
```bash
docker run -d \
  --name flowise-mysql \
  -e MYSQL_ROOT_PASSWORD=root_password \
  -e MYSQL_DATABASE=flowise \
  -e MYSQL_USER=flowise \
  -e MYSQL_PASSWORD=your_password \
  -p 3306:3306 \
  -v mysql_data:/var/lib/mysql \
  mysql:8
```

### 2. Tạo Database

```bash
# Login
mysql -u root -p

# Tạo database và user
CREATE DATABASE flowise CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'flowise'@'%' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON flowise.* TO 'flowise'@'%';
FLUSH PRIVILEGES;

# Exit
exit
```

### 3. Cấu hình Flowise

```env
DATABASE_TYPE=mysql
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_NAME=flowise
DATABASE_USER=flowise
DATABASE_PASSWORD=your_password
```

## MariaDB

### Cấu hình (tương tự MySQL)

```env
DATABASE_TYPE=mariadb
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_NAME=flowise
DATABASE_USER=flowise
DATABASE_PASSWORD=your_password
```

## Database Migrations

### Chạy Migrations

```bash
cd packages/server

# Chạy tất cả pending migrations
pnpm typeorm:migration-run
```

### Tạo Migration Mới

```bash
cd packages/server

# Generate migration từ entity changes
pnpm typeorm:migration-generate -- -n MigrationName
```

### Revert Migration

```bash
cd packages/server

# Revert migration cuối
pnpm typeorm:migration-revert
```

### Migration Files Location

```
packages/server/src/database/migrations/
├── sqlite/
│   ├── 1693840429259-Init.ts
│   ├── 1693997791471-AddApiConfig.ts
│   └── ...
├── postgres/
│   ├── 1693840429259-Init.ts
│   └── ...
├── mysql/
│   └── ...
└── mariadb/
    └── ...
```

## Database Entities

### Danh sách Entities (21)

| Entity | Mô tả |
|--------|-------|
| `ChatFlow` | Chatflow definitions |
| `ChatMessage` | Chat history |
| `ChatMessageFeedback` | User feedback |
| `Credential` | Encrypted API credentials |
| `Tool` | Custom tools |
| `Assistant` | AI assistants |
| `DocumentStore` | Document stores |
| `DocumentStoreFileChunk` | Document chunks |
| `Lead` | Lead capture data |
| `UpsertHistory` | Vector upsert history |
| `Variable` | Global variables |
| `ApiKey` | API keys |
| `User` | User accounts |
| `Workspace` | Multi-tenant workspaces |
| ... | ... |

### Entity Location

```
packages/server/src/database/entities/
├── ChatFlow.ts
├── ChatMessage.ts
├── Credential.ts
├── Tool.ts
├── Assistant.ts
└── ...
```

### Ví dụ Entity

```typescript
// ChatFlow.ts
@Entity()
export class ChatFlow {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column({ type: 'text' })
  flowData: string

  @Column({ nullable: true })
  deployed: boolean

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

## Backup & Restore

### SQLite

```bash
# Backup
cp ~/.flowise/database.sqlite ~/.flowise/database.sqlite.backup

# Restore
cp ~/.flowise/database.sqlite.backup ~/.flowise/database.sqlite
```

### PostgreSQL

```bash
# Backup
pg_dump -U flowise -h localhost flowise > backup.sql

# Restore
psql -U flowise -h localhost flowise < backup.sql
```

### MySQL

```bash
# Backup
mysqldump -u flowise -p flowise > backup.sql

# Restore
mysql -u flowise -p flowise < backup.sql
```

## Troubleshooting

### Lỗi: Connection refused

```
Error: connect ECONNREFUSED 127.0.0.1:5432
```

**Giải pháp:**
1. Kiểm tra database service đang chạy
2. Kiểm tra port đúng
3. Kiểm tra firewall

```bash
# PostgreSQL
sudo systemctl status postgresql

# MySQL
sudo systemctl status mysql
```

### Lỗi: Authentication failed

```
Error: password authentication failed for user "flowise"
```

**Giải pháp:**
1. Kiểm tra username/password trong .env
2. Kiểm tra user có quyền truy cập database

### Lỗi: Database does not exist

```
Error: database "flowise" does not exist
```

**Giải pháp:**
```bash
# PostgreSQL
sudo -u postgres createdb flowise

# MySQL
mysql -u root -p -e "CREATE DATABASE flowise"
```

### Lỗi: Migration failed

```
Error: Migration "xxx" has already been applied
```

**Giải pháp:**
```bash
# Xem migrations đã chạy
cd packages/server
pnpm typeorm:migration-show

# Nếu cần, xóa migration record trong database
# Table: migrations
```

### Lỗi: SQLite database locked

```
Error: SQLITE_BUSY: database is locked
```

**Giải pháp:**
1. Đảm bảo chỉ có 1 instance đang chạy
2. Xóa file lock nếu có
```bash
rm ~/.flowise/*.lock
```

## Performance Tips

### PostgreSQL

```sql
-- Tạo indexes cho queries thường dùng
CREATE INDEX idx_chatflow_name ON chat_flow(name);
CREATE INDEX idx_chatmessage_chatflowid ON chat_message(chatflowid);
CREATE INDEX idx_chatmessage_createdate ON chat_message(createdDate);
```

### Connection Pooling

Flowise sử dụng TypeORM connection pooling mặc định. Có thể tune trong code nếu cần.

## Tiếp Theo

Đọc [09-DOCKER.md](./09-DOCKER.md) để hiểu cách chạy với Docker.
