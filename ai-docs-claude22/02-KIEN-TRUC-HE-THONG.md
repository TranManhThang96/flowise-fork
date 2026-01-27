# 02. Kiến Trúc Hệ Thống

## Tổng Quan Kiến Trúc

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Web UI    │  │  Embedded   │  │      External API       │  │
│  │  (React)    │  │   Widget    │  │       Consumers         │  │
│  └──────┬──────┘  └──────┬──────┘  └───────────┬─────────────┘  │
└─────────┼────────────────┼─────────────────────┼────────────────┘
          │                │                     │
          └────────────────┼─────────────────────┘
                           │ HTTP/WebSocket
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                         API LAYER                                │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    Express.js Server                         ││
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────────┐  ││
│  │  │  Routes  │ │Middleware│ │Controllers│ │  WebSocket     │  ││
│  │  │  (58)    │ │  (Auth,  │ │   (46)    │ │  Handler       │  ││
│  │  │          │ │  CORS)   │ │           │ │                │  ││
│  │  └──────────┘ └──────────┘ └──────────┘ └────────────────┘  ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                       SERVICE LAYER                              │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐  │
│  │  ChatFlow   │ │  Prediction │ │  Credential │ │  Document │  │
│  │  Service    │ │  Service    │ │  Service    │ │  Service  │  │
│  └─────────────┘ └─────────────┘ └─────────────┘ └───────────┘  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌───────────┐  │
│  │   Tool      │ │  Assistant  │ │   Vector    │ │   Queue   │  │
│  │  Service    │ │  Service    │ │  Service    │ │  Service  │  │
│  └─────────────┘ └─────────────┘ └─────────────┘ └───────────┘  │
└─────────────────────────────────────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────┐
│   DATA LAYER    │ │ QUEUE LAYER │ │ COMPONENT LAYER │
│  ┌───────────┐  │ │ ┌─────────┐ │ │  ┌───────────┐  │
│  │  TypeORM  │  │ │ │ BullMQ  │ │ │  │  Nodes    │  │
│  │  Entities │  │ │ │  Redis  │ │ │  │  (200+)   │  │
│  └───────────┘  │ │ └─────────┘ │ │  └───────────┘  │
│  ┌───────────┐  │ │ ┌─────────┐ │ │  ┌───────────┐  │
│  │ SQLite/   │  │ │ │ Worker  │ │ │  │ LangChain │  │
│  │ Postgres  │  │ │ │ Process │ │ │  │Integration│  │
│  └───────────┘  │ │ └─────────┘ │ │  └───────────┘  │
└─────────────────┘ └─────────────┘ └─────────────────┘
```

## Chi Tiết Các Layer

### 1. Client Layer

#### Web UI (packages/ui)
- **Framework**: React 18 với Vite
- **UI Library**: Material-UI (MUI)
- **Flow Editor**: ReactFlow - thư viện tạo node-based editor
- **State Management**: Redux Toolkit
- **Routing**: React Router v6

#### Embedded Widget
- Cho phép embed chatbot vào website bên ngoài
- Sử dụng iframe hoặc script injection

#### External API
- RESTful API cho integration bên ngoài
- Hỗ trợ streaming responses

### 2. API Layer (packages/server)

#### Routes (58 routes)
Các nhóm route chính:
```
/api/v1/
├── chatflows/          # CRUD chatflows
├── predictions/        # Run predictions
├── chatmessage/        # Chat history
├── credentials/        # API keys management
├── tools/              # Custom tools
├── assistants/         # AI assistants
├── documentstore/      # Document management
├── vectors/            # Vector operations
├── apikey/             # API key management
├── node/               # Node operations
└── ...
```

#### Controllers (46 controllers)
Xử lý business logic cho từng route:
- `chatflows/index.ts` - Quản lý chatflows
- `predictions/index.ts` - Xử lý predictions
- `credentials/index.ts` - Quản lý credentials
- ...

#### Middleware
- **Authentication**: JWT + Passport.js
- **Authorization**: Role-based access control
- **Rate Limiting**: Giới hạn request
- **CORS**: Cross-origin configuration
- **Error Handling**: Global error handler
- **Sanitization**: Input sanitization

### 3. Service Layer (39 services)

Services chứa business logic chính:

| Service | Chức năng |
|---------|-----------|
| `chatflows` | CRUD và execute chatflows |
| `predictions` | Chạy AI predictions |
| `credentials` | Mã hóa/giải mã API keys |
| `documentstore` | Quản lý documents |
| `vectors` | Vector store operations |
| `assistants` | OpenAI Assistants API |
| `tools` | Custom tools management |
| `apikey` | API key generation |
| `stats` | Analytics và statistics |

### 4. Data Layer

#### TypeORM Entities (21 entities)
```
packages/server/src/database/entities/
├── ChatFlow.ts         # Chatflow definitions
├── ChatMessage.ts      # Chat history
├── Credential.ts       # Encrypted credentials
├── Tool.ts             # Custom tools
├── Assistant.ts        # AI assistants
├── DocumentStore.ts    # Document stores
├── DocumentStoreFileChunk.ts
├── Lead.ts             # Lead capture
├── UpsertHistory.ts    # Vector upsert history
├── Variable.ts         # Global variables
├── ApiKey.ts           # API keys
└── ...
```

#### Database Support
- **SQLite**: Default, file-based, tốt cho development
- **PostgreSQL**: Khuyến nghị cho production
- **MySQL/MariaDB**: Alternative production options

#### Migrations
Migrations được tổ chức theo database type:
```
packages/server/src/database/migrations/
├── sqlite/
├── postgres/
├── mysql/
└── mariadb/
```

### 5. Queue Layer

#### BullMQ + Redis
Dùng cho background job processing:
- **Prediction Queue**: Xử lý AI predictions async
- **Upsert Queue**: Vector upsert operations
- **Document Processing**: Xử lý documents lớn

#### Modes
```
MODE=main     # API server only
MODE=queue    # API server + queue producer
Worker        # Separate process for job execution
```

### 6. Component Layer (packages/components)

#### Node Categories (27 categories)
```
packages/components/nodes/
├── agents/             # AI agents (14 types)
├── chains/             # LangChain chains
├── chatmodels/         # Chat models (31 providers)
├── documentloaders/    # Document loaders (41 types)
├── embeddings/         # Embedding models (17 types)
├── llms/               # Language models (14 types)
├── memory/             # Memory systems (14 types)
├── retrievers/         # Retrieval systems (17 types)
├── tools/              # Tools (42 types)
├── vectorstores/       # Vector databases (26 types)
└── ...
```

#### Node Interface
Mỗi node implement interface:
```typescript
interface INode {
  label: string;
  name: string;
  type: string;
  icon: string;
  category: string;
  description: string;
  inputs: INodeParams[];
  outputs: INodeOutputsValue[];
  init(nodeData, input, options): Promise<any>;
  run(nodeData, input, options): Promise<any>;
}
```

## Data Flow

### 1. Chatflow Execution Flow
```
User Input
    │
    ▼
┌─────────────────┐
│  API Endpoint   │  POST /api/v1/prediction/{chatflowId}
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Load Chatflow  │  Fetch from database
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Build Graph    │  Construct node graph from JSON
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Initialize Nodes│  Load credentials, init connections
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Execute Flow   │  Run nodes in topological order
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Return Response │  Stream or JSON response
└─────────────────┘
```

### 2. Document Processing Flow
```
Upload Document
    │
    ▼
┌─────────────────┐
│ Document Loader │  PDF, Word, CSV, Web...
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Text Splitter  │  Chunk documents
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Embeddings    │  Generate vectors
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vector Store   │  Store in Pinecone/Qdrant/...
└─────────────────┘
```

## Security Architecture

### Authentication Flow
```
Login Request
    │
    ▼
┌─────────────────┐
│ Passport.js     │  Validate credentials
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Generate JWT   │  Access + Refresh tokens
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Return Tokens   │  Client stores tokens
└─────────────────┘

API Request with Token
    │
    ▼
┌─────────────────┐
│  JWT Middleware │  Verify token
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authorization  │  Check permissions
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Process Request │
└─────────────────┘
```

### Credential Encryption
- Credentials được mã hóa trước khi lưu database
- Encryption key được lưu riêng (local file hoặc AWS)
- Decrypt chỉ khi cần sử dụng

## Tiếp Theo

Đọc [03-CAU-TRUC-THU-MUC.md](./03-CAU-TRUC-THU-MUC.md) để hiểu chi tiết cấu trúc thư mục.
