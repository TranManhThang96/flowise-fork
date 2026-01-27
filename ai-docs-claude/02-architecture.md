# 02 - Kiến trúc hệ thống

## Tổng quan kiến trúc

Flowise sử dụng kiến trúc **Monorepo** với 4 packages chính, được quản lý bởi **pnpm workspaces** và **Turbo** cho build orchestration.

```
┌─────────────────────────────────────────────────────────────┐
│                        Client (Browser)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     UI Package (React)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  ReactFlow  │  │    Redux    │  │    Material-UI      │  │
│  │  (Canvas)   │  │   (State)   │  │    (Components)     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │ HTTP/WebSocket
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Server Package (Express)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Routes    │  │  Services   │  │     TypeORM         │  │
│  │   (API)     │  │  (Logic)    │  │    (Database)       │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Components Package (LangChain)               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Nodes     │  │  Handlers   │  │    Integrations     │  │
│  │ (26 types)  │  │  (Execute)  │  │   (LLMs, Tools)     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    External Services                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │    LLMs     │  │   Vector    │  │      Tools          │  │
│  │  (OpenAI,   │  │   Stores    │  │   (Search, API)     │  │
│  │  Anthropic) │  │ (Pinecone)  │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Chi tiết các Package

### 1. Server Package (`packages/server`)

**Vai trò**: Backend API server, xử lý business logic, quản lý database.

```
packages/server/
├── src/
│   ├── commands/          # CLI commands (oclif)
│   │   ├── start.ts       # Start server command
│   │   ├── worker.ts      # Worker for queue mode
│   │   └── user.ts        # User management
│   ├── controllers/       # Request handlers
│   ├── database/
│   │   ├── entities/      # TypeORM entities
│   │   └── migrations/    # Database migrations
│   ├── routes/            # API route definitions
│   ├── services/          # Business logic
│   ├── utils/             # Utility functions
│   ├── Interface.ts       # TypeScript interfaces
│   └── index.ts           # Main entry point
├── bin/
│   └── run                # CLI binary
└── package.json
```

**Entry Point**: `src/index.ts`
- Export `App` class
- Khởi tạo Express app, database, middleware, routes

### 2. UI Package (`packages/ui`)

**Vai trò**: Frontend React application với visual flow builder.

```
packages/ui/
├── src/
│   ├── api/               # API client functions
│   ├── assets/            # Static assets (images, icons)
│   ├── hooks/             # Custom React hooks
│   ├── layout/            # Layout components
│   ├── menu-items/        # Navigation menu config
│   ├── routes/            # React Router routes
│   ├── store/             # Redux store & slices
│   ├── themes/            # MUI theme configuration
│   ├── ui-component/      # Reusable UI components
│   ├── utils/             # Utility functions
│   ├── views/             # Page components
│   │   ├── canvas/        # Flow builder canvas
│   │   ├── chatflows/     # Chatflow management
│   │   ├── agentflows/    # Agent flow management
│   │   └── ...
│   ├── App.jsx            # Root App component
│   └── index.jsx          # Entry point
├── index.html             # HTML template
├── vite.config.js         # Vite configuration
└── package.json
```

**Entry Point**: `src/index.jsx`
- React root với providers (Redux, Router, Theme)

### 3. Components Package (`packages/components`)

**Vai trò**: Định nghĩa các node components và tích hợp với LangChain.

```
packages/components/
├── src/
│   ├── index.ts           # Main exports
│   └── ...
├── nodes/                 # Node definitions (26 categories)
│   ├── agents/            # AI agents
│   ├── chatmodels/        # LLM chat models
│   ├── chains/            # LangChain chains
│   ├── documentloaders/   # Document loaders
│   ├── embeddings/        # Text embeddings
│   ├── memory/            # Conversation memory
│   ├── prompts/           # Prompt templates
│   ├── tools/             # External tools
│   ├── vectorstores/      # Vector databases
│   └── ...
├── credentials/           # Credential definitions
└── package.json
```

**Entry Point**: `src/index.ts`
- Export tất cả node components, handlers, utilities

### 4. API Documentation Package (`packages/api-documentation`)

**Vai trò**: Auto-generated Swagger API documentation.

```
packages/api-documentation/
├── src/
│   └── index.ts           # Swagger setup
└── package.json
```

## Luồng dữ liệu (Data Flow)

### 1. Tạo Chatflow

```
User (Browser)
    │
    ▼ Drag & drop nodes
┌─────────────────┐
│   UI (Canvas)   │ ──── ReactFlow handles node/edge state
└─────────────────┘
    │
    ▼ Save chatflow
┌─────────────────┐
│  POST /api/v1/  │
│   chatflows     │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Server (Route)  │ ──── Validate & process request
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Server (Service)│ ──── Business logic
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ TypeORM (Entity)│ ──── Save to database
└─────────────────┘
```

### 2. Chạy Chatflow (Prediction)

```
User/API Client
    │
    ▼ Send message
┌─────────────────┐
│ POST /api/v1/   │
│ prediction/:id  │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│ Server (Route)  │
└─────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│           Server (Service)               │
│  1. Load chatflow from DB                │
│  2. Build node graph                     │
│  3. Initialize components                │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│        Components Package                │
│  1. Create LangChain instances           │
│  2. Execute chain/agent                  │
│  3. Call external LLMs/tools             │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────┐
│ External LLMs   │ ──── OpenAI, Anthropic, etc.
└─────────────────┘
    │
    ▼
Response back to user
```

## Communication Patterns

### REST API
- CRUD operations cho chatflows, credentials, API keys
- Synchronous request/response

### WebSocket
- Real-time streaming responses
- Chat interface updates

### Queue Mode (Optional)
- BullMQ với Redis
- Async job processing
- Worker processes

## Database Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      TypeORM                                 │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│    SQLite     │    │  PostgreSQL   │    │     MySQL     │
│   (Default)   │    │               │    │   (MariaDB)   │
└───────────────┘    └───────────────┘    └───────────────┘
```

## Tiếp theo

Đọc [03-tech-stack.md](./03-tech-stack.md) để hiểu chi tiết các công nghệ sử dụng.
