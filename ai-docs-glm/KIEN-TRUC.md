# Kiến Trúc Flowise - Tổng Quan

Tài liệu này giải thích kiến trúc tổng quan của dự án Flowise, giúp bạn hiểu cách các thành phần hoạt động cùng nhau.

## 📋 Mục Lục

- [Kiến trúc ở mức cao](#kiến-trúc-ở-mức-cao)
- [Sơ đồ kiến trúc](#sơ-đồ-kiến-trúc)
- [Các thành phần chính](#các-thành-phần-chính)
- [Data Flow](#data-flow)
- [Công nghệ stack](#công-nghệ-stack)
- [Principles & Patterns](#principles--patterns)

---

## Kiến trúc ở mức cao

Flowise là một **Monolithic Architecture** với **Monorepo** structure, được chia thành 3 packages chính:

```
┌─────────────────────────────────────────────────────────────┐
│                      Flowise Monorepo                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ │
│  │   Backend    │  │   Frontend   │  │   Components     │ │
│  │   (server)   │  │     (ui)     │  │                  │ │
│  │              │  │              │  │  Custom Nodes    │ │
│  │  - Express   │  │  - React     │  │  - LLMs          │ │
│  │  - TypeORM   │◄─┼──  - Redux   │──┼──  - Tools        │ │
│  │  - BullMQ    │  │  - Material-UI│  │  - Chains        │ │
│  │  - Winston   │  │  - ReactFlow │  │  - Memory        │ │
│  └──────────────┘  └──────────────┘  └──────────────────┘ │
│         │                 │                  │               │
│         └─────────────────┴──────────────────┘               │
│                            │                                 │
│                    ┌────────▼─────────┐                      │
│                    │   Database       │                      │
│                    │   (SQLite/      │                      │
│                    │   MySQL/PG)     │                      │
│                    └──────────────────┘                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Sơ đồ kiến trúc chi tiết

### 1. Backend Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Server Package                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────┐    ┌────────────┐    ┌────────────────────┐   │
│  │   Client   │────│   Routes   │────│   Controllers      │   │
│  │  (UI/API)  │    │  (Express) │    │                    │   │
│  └────────────┘    └────────────┘    └─────────┬──────────┘   │
│                                              │                  │
│                                      ┌───────▼────────┐        │
│                                      │    Services     │        │
│                                      │                │        │
│                                      │ - FlowService  │        │
│                                      │ - NodeService  │        │
│                                      │ - AuthService  │        │
│                                      └───────┬────────┘        │
│                                              │                  │
│                              ┌───────────────┴─────────────┐   │
│                              │                             │   │
│                   ┌──────────▼──────────┐    ┌─────────▼─────────┐
│                   │     NodesPool       │    │     QueueManager  │
│                   │                     │    │     (BullMQ)      │
│                   │ - ComponentNodes    │    │                    │
│                   │ - CredentialNodes  │    │ - Prediction Queue │
│                   └─────────────────────┘    │ - Worker Queue     │
│                                            └─────────────────────┘
│                              │                             │
│                   ┌──────────▼──────────┐    ┌─────────▼─────────┐
│                   │   TypeORM          │    │   Cache           │
│                   │   (SQLite/        │    │   (Redis/         │
│                   │    MySQL/PG)       │    │    Memory)        │
│                   └─────────────────────┘    └───────────────────┘
└─────────────────────────────────────────────────────────────────┘
```

### 2. Frontend Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        UI Package                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────┐    ┌────────────┐    ┌────────────────────┐   │
│  │   Browser  │────│   Routes   │────│   Views           │   │
│  │            │    │(React Router)│    │                    │   │
│  └────────────┘    └────────────┘    └─────────┬──────────┘   │
│                                              │                  │
│                                      ┌───────▼────────┐        │
│                                      │   Components  │        │
│                                      │                │        │
│                                      │ - Canvas       │        │
│                                      │ - Sidebar      │        │
│                                      │ - NodeEditor   │        │
│                                      └───────┬────────┘        │
│                                              │                  │
│                                      ┌───────▼────────┐        │
│                                      │     Store      │        │
│                                      │   (Redux)      │        │
│                                      └───────┬────────┘        │
│                                              │                  │
│                                      ┌───────▼────────┐        │
│                                      │     API        │        │
│                                      │   (Axios)      │        │
│                                      └───────┬────────┘        │
└───────────────────────────────────────────────┼────────────────┘
                                                │
                                    ┌───────────▼──────────┐
                                    │     Backend API      │
                                    └──────────────────────┘
```

### 3. Components Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Components Package                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Node Framework                        │    │
│  │                                                          │    │
│  │  ┌────────────────────────────────────────────────┐   │    │
│  │  │              INode Interface                    │   │    │
│  │  │  - label, name, version, type, icon, category  │   │    │
│  │  │  - inputs, outputs, credential                  │   │    │
│  │  │  - init() method                              │   │    │
│  │  └────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                           │                                       │
│        ┌──────────────────┼──────────────────┐                    │
│        │                  │                  │                    │
│  ┌─────▼─────┐    ┌─────▼─────┐    ┌──────▼──────┐             │
│  │  LLMs     │    │  Tools    │    │  Chains     │             │
│  │           │    │           │    │             │             │
│  │- OpenAI   │    │- Search   │    │- Sequential │             │
│  │- Anthropic│    │- Calculator│   │- Router     │             │
│  │- Ollama   │    │- HTTP     │    │- Agent      │             │
│  └───────────┘    └───────────┘    └──────────────┘             │
│        │                  │                  │                    │
│  ┌─────▼─────┐    ┌─────▼─────┐    ┌──────▼──────┐             │
│  │  Memory   │    │Embeddings │    │  VectorStore│             │
│  │           │    │           │    │             │             │
│  │- Buffer   │    │- OpenAI   │    │- Pinecone   │             │
│  │- Summary  │    │- Hugging  │    │- Qdrant     │             │
│  │- Redis    │    │- Cohere   │    │- Weaviate   │             │
│  └───────────┘    └───────────┘    └──────────────┘             │
└─────────────────────────────────────────────────────────────────┘
```

---

## Các thành phần chính

### 1. Server Package (Backend)

**Vị trí**: `packages/server/`

**Trách nhiệm**:

- Expose REST API cho frontend
- Execute chatflows và return kết quả
- Quản lý user authentication & authorization
- Lưu trữ dữ liệu (chatflows, credentials, chat messages, v.v.)
- Quản lý task queues với BullMQ
- File upload/download
- WebSocket support cho streaming responses

**Main modules**:

```
src/
├── controllers/     # Request handlers
├── routes/          # API route definitions
├── services/        # Business logic
├── database/        # TypeORM entities & migrations
├── middlewares/     # Express middlewares
├── utils/           # Utility functions
├── queue/           # BullMQ queue management
└── commands/        # CLI commands (start, worker, user)
```

### 2. UI Package (Frontend)

**Vị trí**: `packages/ui/`

**Trách nhiệm**:

- Visual builder cho chatflows
- Node editor với ReactFlow
- Chat interface
- User management interface
- Settings & configuration
- Analytics dashboard

**Main modules**:

```
src/
├── views/           # Page components
├── ui-component/    # Reusable UI components
├── store/           # Redux store
├── routes/          # Route definitions
├── api/             # API client functions
├── hooks/           # Custom React hooks
├── utils/           # Utility functions
├── layout/          # Layout components
└── themes/          # Material-UI themes
```

### 3. Components Package

**Vị trí**: `packages/components/`

**Trách nhiệm**:

- Cung cấp các custom nodes cho Flowise
- Integration với LangChain libraries
- Node definitions và implementations
- Shared types & interfaces

**Main categories**:

```
nodes/
├── llms/              # Language Models (OpenAI, Anthropic, v.v.)
├── tools/             # Tools (Search, Calculator, HTTP, v.v.)
├── chains/            # Chains (Sequential, Router, Agent, v.v.)
├── memory/            # Memory types (Buffer, Summary, Redis)
├── embeddings/        # Embedding models
├── vectorstores/      # Vector databases (Pinecone, Qdrant, v.v.)
├── documentloaders/   # Document loaders
├── prompts/           # Prompt templates
├── textsplitters/     # Text splitters
├── retrievers/        # Retrievers
├── outputparsers/     # Output parsers
├── agents/            # Agent types
└── utilities/         # Utility nodes
```

---

## Data Flow

### Flow khi tạo chatflow

```
User (Frontend)
  │
  │ 1. Drag & drop nodes
  │ 2. Connect nodes
  │ 3. Configure node parameters
  ▼
─────────────────────────────────────
│ ReactFlow State (Canvas)           │
│ - nodes: []                       │
│ - edges: []                       │
│ - viewport: {}                    │
─────────────────────────────────────
  │
  │ 4. Save chatflow
  │  POST /api/v1/chatflows/:id
  ▼
─────────────────────────────────────
│ Backend                            │
│ - Validate flow data              │
│ - Save to database                │
│ - Encrypt credentials             │
─────────────────────────────────────
  │
  │ 5. Save success
  ▼
Database (SQLite/MySQL/PostgreSQL)
```

### Flow khi execute chatflow

```
User (Frontend)
  │
  │ 1. Send message
  │  POST /api/v1/prediction/:chatflowId
  │  { question: "...", chatId: "..." }
  ▼
─────────────────────────────────────
│ Backend API                        │
│ - Load chatflow from DB            │
│ - Decrypt credentials              │
│ - Get component nodes from pool    │
─────────────────────────────────────
  │
  │ 2. Build execution graph
  ▼
─────────────────────────────────────
│ Flow Engine                        │
│ - Parse nodes & edges             │
│ - Build directed graph            │
│ - Topological sort                │
─────────────────────────────────────
  │
  │ 3. Execute nodes sequentially
  ▼
─────────────────────────────────────
│ Node Execution                     │
│ - Load node instance              │
│ - Call node.init()                │
│ - Pass input/output               │
│ - Handle errors                   │
─────────────────────────────────────
  │
  │ 4. LLM API call (via LangChain)
  ▼
─────────────────────────────────────
│ External API (OpenAI, Anthropic) │
│ - Stream response (SSE)           │
│ - Return generated text           │
─────────────────────────────────────
  │
  │ 5. Save chat message
  ▼
Database
  │
  │ 6. Stream response to client
  ▼
─────────────────────────────────────
│ Frontend                          │
│ - Display message                 │
│ - Update chat history            │
─────────────────────────────────────
```

---

## Công nghệ stack

### Backend

| Công nghệ  | Mục đích             |
| ---------- | -------------------- |
| Node.js    | Runtime environment  |
| TypeScript | Type-safe code       |
| Express    | Web framework        |
| TypeORM    | ORM for database     |
| BullMQ     | Job queue            |
| Winston    | Logging              |
| Multer     | File upload handling |
| Passport   | Authentication       |
| Socket.io  | WebSocket (optional) |

### Frontend

| Công nghệ     | Mục đích           |
| ------------- | ------------------ |
| React         | UI framework       |
| Material-UI   | Component library  |
| Redux Toolkit | State management   |
| ReactFlow     | Flow chart library |
| Axios         | HTTP client        |
| React Router  | Routing            |
| Formik        | Form handling      |

### Components

| Công nghệ       | Mục đích                  |
| --------------- | ------------------------- |
| TypeScript      | Type-safe code            |
| LangChain       | LLM framework             |
| Vector DB SDKs  | Vector store integrations |
| Various AI SDKs | LLM provider integrations |

### Database

| Database   | Mục đích              |
| ---------- | --------------------- |
| SQLite     | Default (local dev)   |
| MySQL      | Production (optional) |
| PostgreSQL | Production (optional) |
| Redis      | Caching (optional)    |

---

## Principles & Patterns

### 1. Separation of Concerns

- **Routes**: Define API endpoints only
- **Controllers**: Handle HTTP request/response
- **Services**: Contain business logic
- **Database**: Data persistence only

### 2. Dependency Injection

- Services receive dependencies as parameters
- Easy to test and mock

### 3. Error Handling

- Consistent error handling with `InternalFlowiseError`
- HTTP status codes for all responses
- Error logging with Winston

### 4. Async Processing

- Long-running tasks go through BullMQ queue
- Worker processes handle queue jobs
- Real-time updates via Server-Sent Events

### 5. Extensibility

- Plugin-based node system
- New nodes can be added without modifying core
- Community can create custom nodes

---

## Next Steps

Để hiểu sâu hơn:

- [BACKEND-DEEP-DIVE.md](./BACKEND-DEEP-DIVE.md) - Deep dive vào backend
- [FRONTEND-DEEP-DIVE.md](./FRONTEND-DEEP-DIVE.md) - Deep dive vào frontend
- [COMPONENTS-GUIDE.md](./COMPONENTS-GUIDE.md) - Hướng dẫn tạo custom nodes
- [CAU-TRUC-THU-MUC.md](./CAU-TRUC-THU-MUC.md) - Chi tiết cấu trúc thư mục

---

_Bài viết cập nhật lần cuối: 2025-01-22_
