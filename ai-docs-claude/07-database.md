# 07 - Database (Cấu trúc cơ sở dữ liệu)

## Tổng quan

Flowise sử dụng **TypeORM** làm ORM, hỗ trợ nhiều loại database:

| Database | Use Case | Connection String |
|----------|----------|-------------------|
| **SQLite** | Development, small deployments | File-based |
| **PostgreSQL** | Production, scalable | `postgres://user:pass@host:5432/db` |
| **MySQL** | Production alternative | `mysql://user:pass@host:3306/db` |
| **MariaDB** | MySQL-compatible | `mariadb://user:pass@host:3306/db` |

## Cấu hình Database

### SQLite (Default - Development)

```bash
# packages/server/.env
DATABASE_TYPE=sqlite
DATABASE_PATH=./flowise.db
```

### PostgreSQL (Production)

```bash
# packages/server/.env
DATABASE_TYPE=postgres
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=flowise
DATABASE_USER=postgres
DATABASE_PASSWORD=your_password
DATABASE_SSL=false

# Connection string alternative
# DATABASE_URL=postgres://postgres:password@localhost:5432/flowise
```

### MySQL/MariaDB

```bash
# packages/server/.env
DATABASE_TYPE=mysql  # hoặc mariadb
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_NAME=flowise
DATABASE_USER=root
DATABASE_PASSWORD=your_password
```

## Database Entities

**Location**: `packages/server/src/database/entities/`

### Core Entities

#### 1. ChatFlow
Lưu trữ thông tin chatflow (flow diagram).

```typescript
// ChatFlow.ts
@Entity()
export class ChatFlow {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column({ type: 'text' })
  flowData: string  // JSON string của nodes và edges

  @Column({ nullable: true })
  deployed: boolean

  @Column({ nullable: true })
  isPublic: boolean

  @Column({ nullable: true })
  apikeyid: string

  @Column({ nullable: true })
  chatbotConfig: string  // JSON config

  @Column({ nullable: true })
  category: string

  @Column({ nullable: true })
  speechToText: string

  @Column({ nullable: true })
  type: string  // 'CHATFLOW' | 'MULTIAGENT' | 'AGENTFLOW'

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

#### 2. ChatMessage
Lưu trữ lịch sử chat messages.

```typescript
// ChatMessage.ts
@Entity()
export class ChatMessage {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  role: string  // 'user' | 'assistant' | 'system'

  @Column({ type: 'text' })
  content: string

  @Index()
  @Column()
  chatflowid: string

  @Column({ nullable: true })
  chatType: string  // 'INTERNAL' | 'EXTERNAL'

  @Column({ nullable: true })
  chatId: string  // Session ID

  @Column({ nullable: true })
  memoryType: string

  @Column({ nullable: true })
  sessionId: string

  @Column({ nullable: true, type: 'text' })
  sourceDocuments: string  // JSON

  @Column({ nullable: true, type: 'text' })
  usedTools: string  // JSON

  @Column({ nullable: true, type: 'text' })
  fileAnnotations: string  // JSON

  @Column({ nullable: true, type: 'text' })
  agentReasoning: string  // JSON

  @CreateDateColumn()
  createdDate: Date
}
```

#### 3. Credential
Lưu trữ API credentials (encrypted).

```typescript
// Credential.ts
@Entity()
export class Credential {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column()
  credentialName: string  // Type: openAIApi, pineconeApi, etc.

  @Column({ type: 'text' })
  encryptedData: string  // Encrypted JSON

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

#### 4. ApiKey
Lưu trữ API keys cho external access.

```typescript
// ApiKey.ts
@Entity()
export class ApiKey {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  keyName: string

  @Column()
  apiKey: string  // Hashed

  @Column({ nullable: true })
  apiSecret: string

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

### Document Store Entities

#### 5. DocumentStore
Quản lý document stores cho RAG.

```typescript
// DocumentStore.ts
@Entity()
export class DocumentStore {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column({ nullable: true })
  description: string

  @Column({ nullable: true, type: 'text' })
  loaders: string  // JSON - document loaders config

  @Column({ nullable: true })
  whereUsed: string  // JSON - chatflows using this store

  @Column({ nullable: true })
  status: string  // 'EMPTY' | 'SYNC' | 'SYNCING' | 'STALE'

  @Column({ nullable: true })
  vectorStoreConfig: string  // JSON

  @Column({ nullable: true })
  embeddingConfig: string  // JSON

  @Column({ nullable: true })
  recordManagerConfig: string  // JSON

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

#### 6. DocumentStoreFileChunk
Lưu trữ document chunks.

```typescript
// DocumentStoreFileChunk.ts
@Entity()
export class DocumentStoreFileChunk {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  docId: string

  @Column()
  storeId: string

  @Column({ nullable: true })
  chunkNo: number

  @Column({ type: 'text' })
  pageContent: string

  @Column({ nullable: true, type: 'text' })
  metadata: string  // JSON

  @CreateDateColumn()
  createdDate: Date
}
```

### Tool & Assistant Entities

#### 7. Tool
Custom tools definition.

```typescript
// Tool.ts
@Entity()
export class Tool {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column({ nullable: true, type: 'text' })
  description: string

  @Column()
  color: string

  @Column({ nullable: true })
  iconSrc: string

  @Column({ nullable: true, type: 'text' })
  schema: string  // JSON schema

  @Column({ nullable: true, type: 'text' })
  func: string  // JavaScript function code

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

#### 8. Assistant
OpenAI Assistants configuration.

```typescript
// Assistant.ts
@Entity()
export class Assistant {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column({ nullable: true, type: 'text' })
  details: string  // JSON - assistant config

  @Column()
  credential: string  // Credential ID

  @Column({ nullable: true })
  iconSrc: string

  @Column({ nullable: true })
  type: string

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

### Evaluation Entities

#### 9. Dataset
Test datasets for evaluation.

```typescript
// Dataset.ts
@Entity()
export class Dataset {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  name: string

  @Column({ nullable: true })
  description: string

  @CreateDateColumn()
  createdDate: Date

  @UpdateDateColumn()
  updatedDate: Date
}
```

#### 10. DatasetRow
Individual test cases.

```typescript
// DatasetRow.ts
@Entity()
export class DatasetRow {
  @PrimaryGeneratedColumn('uuid')
  id: string

  @Column()
  datasetId: string

  @Column({ type: 'text' })
  input: string

  @Column({ nullable: true, type: 'text' })
  expectedOutput: string

  @CreateDateColumn()
  createdDate: Date
}
```

### Other Entities

| Entity | Mô tả |
|--------|-------|
| **ChatMessageFeedback** | User feedback cho messages |
| **CustomTemplate** | Custom chatflow templates |
| **Execution** | Execution history |
| **Lead** | Lead capture data |
| **UpsertHistory** | Vector upsert history |
| **Variable** | Global variables |

## Entity Relationships

```
┌─────────────────┐     ┌─────────────────┐
│    ChatFlow     │────<│   ChatMessage   │
│                 │     │                 │
│  - id           │     │  - chatflowid   │
│  - flowData     │     │  - content      │
│  - apikeyid ────│──┐  │  - role         │
└─────────────────┘  │  └─────────────────┘
                     │
                     │  ┌─────────────────┐
                     └─>│     ApiKey      │
                        │                 │
                        │  - id           │
                        │  - apiKey       │
                        └─────────────────┘

┌─────────────────┐     ┌─────────────────────────┐
│  DocumentStore  │────<│ DocumentStoreFileChunk  │
│                 │     │                         │
│  - id           │     │  - storeId              │
│  - loaders      │     │  - pageContent          │
└─────────────────┘     └─────────────────────────┘

┌─────────────────┐     ┌─────────────────┐
│    Dataset      │────<│   DatasetRow    │
│                 │     │                 │
│  - id           │     │  - datasetId    │
│  - name         │     │  - input        │
└─────────────────┘     └─────────────────┘
```

## Database Migrations

### Location
`packages/server/src/database/migrations/`

### Chạy migrations

```bash
# Migrations tự động chạy khi start server
pnpm start

# Hoặc manual (nếu cần)
cd packages/server
npx typeorm migration:run
```

### Tạo migration mới

```bash
cd packages/server

# Generate migration từ entity changes
npx typeorm migration:generate -n MigrationName

# Tạo empty migration
npx typeorm migration:create -n MigrationName
```

## Truy vấn Database

### Sử dụng Repository Pattern

```typescript
// Trong service
import { getRepository } from 'typeorm'
import { ChatFlow } from '../database/entities/ChatFlow'

// Get all chatflows
const chatflowRepository = getRepository(ChatFlow)
const chatflows = await chatflowRepository.find()

// Get by ID
const chatflow = await chatflowRepository.findOne({ where: { id } })

// Create
const newChatflow = chatflowRepository.create({ name, flowData })
await chatflowRepository.save(newChatflow)

// Update
await chatflowRepository.update(id, { name: 'New Name' })

// Delete
await chatflowRepository.delete(id)
```

### Query Builder

```typescript
const chatflows = await chatflowRepository
  .createQueryBuilder('chatflow')
  .where('chatflow.deployed = :deployed', { deployed: true })
  .andWhere('chatflow.isPublic = :isPublic', { isPublic: true })
  .orderBy('chatflow.createdDate', 'DESC')
  .getMany()
```

## Backup & Restore

### SQLite

```bash
# Backup
cp packages/server/flowise.db packages/server/flowise.db.backup

# Restore
cp packages/server/flowise.db.backup packages/server/flowise.db
```

### PostgreSQL

```bash
# Backup
pg_dump -U postgres flowise > flowise_backup.sql

# Restore
psql -U postgres flowise < flowise_backup.sql
```

## Tiếp theo

Đọc [08-api-routes.md](./08-api-routes.md) để hiểu các API endpoints.
