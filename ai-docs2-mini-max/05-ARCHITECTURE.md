# 05-ARCHITECTURE.md - Kiến Trúc Hệ Thống Chi Tiết

## Mục lục

- [Tổng quan kiến trúc](#tổng-quan-kiến-trúc)
- [Frontend Architecture](#frontend-architecture)
- [Backend Architecture](#backend-architecture)
- [Components Architecture](#components-architecture)
- [Database Layer](#database-layer)
- [Data Flow](#data-flow)
- [Security Architecture](#security-architecture)
- [Scalability & Performance](#scalability--performance)
- [Deployment Architecture](#deployment-architecture)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

---

## Tổng quan kiến trúc

Flowise sử dụng kiến trúc **3-tier** với **monorepo structure**:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           FLOWISE ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                      PRESENTATION TIER                           │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │                   Frontend (React)                       │   │   │
│   │   │                                                        │   │   │
│   │   │   ┌────────────┐ ┌────────────┐ ┌────────────────────┐ │   │   │
│   │   │   │  Canvas    │ │   Chat     │ │   Dashboard        │ │   │   │
│   │   │   │  Builder   │ │  Interface │ │   & Settings       │ │   │   │
│   │   │   └────────────┘ └────────────┘ └────────────────────┘ │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                     APPLICATION TIER                             │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │                  Backend (Node.js)                       │   │   │
│   │   │                                                        │   │   │
│   │   │   ┌────────────┐ ┌────────────┐ ┌────────────────────┐ │   │   │
│   │   │   │   REST     │ │  Services  │ │   Queue           │ │   │   │
│   │   │   │   API      │ │  Layer     │ │   (BullMQ)        │ │   │   │
│   │   │   └────────────┘ └────────────┘ └────────────────────┘ │   │   │
│   │   │                                                        │   │   │
│   │   │   ┌────────────┐ ┌────────────┐ ┌────────────────────┐ │   │   │
│   │   │   │ Middleware │ │  Errors    │ │   Nodes           │ │   │   │
│   │   │   │  (Auth)    │ │  Handling  │ │   Pool            │ │   │   │
│   │   │   └────────────┘ └────────────┘ └────────────────────┘ │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                        DATA TIER                                 │   │
│   │   ┌────────────┐ ┌────────────┐ ┌────────────────────┐         │   │
│   │   │  Database  │ │   Cache    │ │   External APIs    │         │   │
│   │   │  (TypeORM) │ │   (Redis)  │ │   (OpenAI, etc)    │         │   │
│   │   └────────────┘ └────────────┘ └────────────────────┘         │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└────────────────────────────────────────────
```

### Tech Stack Overview

| Layer          | Technology                   | Purpose             |
| -------------- | ---------------------------- | ------------------- |
| **Frontend**   | React 18, MUI, Redux         | User interface      |
| **Backend**    | Node.js, Express, TypeScript | API server          |
| **Components** | TypeScript, LangChain.js     | Custom nodes        |
| **Database**   | SQLite/MySQL/PostgreSQL      | Data persistence    |
| **Queue**      | BullMQ                       | Job processing      |
| **Build**      | Vite, Turbo, pnpm            | Development & build |

---

## Frontend Architecture

### Component Hierarchy

```
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND COMPONENT HIERARCHY                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  App.jsx                                                         │
│  └── ErrorBoundary                                               │
│      └── ConfigProvider                                          │
│          └── ThemeProvider                                       │
│              └── Router                                          │
│                  ├── RequireAuth                                 │
│                  │   └── MainLayout                              │
│                  │       ├── HeaderBar                           │
│                  │       ├── Sidebar                             │
│                  │       │   └── MenuList                        │
│                  │       └── Content                             │
│                  │           ├── DefaultRedirect                 │
│                  │           ├── MainRoutes                      │
│                  │           │   ├── Dashboard                   │
│                  │           │   ├── Chatflows                   │
│                  │           │   │   └── ChatflowDetail          │
│                  │           │   │       └── Canvas              │
│                  │           │   │           ├── ReactFlow       │
│                  │           │   │           ├── NodeSelector    │
│                  │           │   │           └── NodeInputs      │
│                  │           │   ├── Settings                    │
│                  │           │   └── ...                         │
│                  │           ├── AuthRoutes                      │
│                  │           │   ├── Login                       │
│                  │           │   └── Register                    │
│                  │           └── ...                             │
│                  └── ...                                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### State Management

```
┌─────────────────────────────────────────────────────────────────┐
│                       REDUX STORE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  {                                                             │
│    canvas: {                     // Chatflow canvas state       │
│      nodes: [],                  // ReactFlow nodes             │
│      edges: [],                  // ReactFlow edges             │
│      selectedNode: null,         // Currently selected node     │
│      viewport: {...}             // Zoom/pan position           │
│    },                                                            │
│                                                                  │
│    chatflows: {                  // Chatflow data               │
│      allChatflows: [],           // List of chatflows           │
│      currentChatflow: null,      // Currently editing           │
│      isDirty: false              // Unsaved changes             │
│    },                                                            │
│                                                                  │
│    auth: {                       // Authentication state        │
│      isAuthenticated: false,     // Login status                │
│      user: {},                   // User data                   │
│      token: null                 // JWT token                   │
│    },                                                            │
│                                                                  │
│    customization: {              // UI customization            │
│      theme: 'light',             // Theme mode                  │
│      language: 'en'              // Language                    │
│    },                                                            │
│                                                                  │
│    notifier: {                   // Notification state          │
│      messages: []                // Toast notifications          │
│    }                                                             │
│  }                                                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### React Flow Integration

```
┌─────────────────────────────────────────────────────────────────┐
│                    REACT FLOW INTEGRATION                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Canvas Component                                              │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                         │   │
│   │   ┌─────────────────────────────────────────────────┐   │   │
│   │   │              React Flow Instance                 │   │   │
│   │   │                                               │   │   │
│   │   │   ┌──────┐        ┌──────┐        ┌──────┐    │   │   │
│   │   │   │Node A│───────▶│Node B│───────▶│Node C│    │   │   │
│   │   │   └──────┘        └──────┘        └──────┘    │   │   │
│   │   │      │                                         │   │   │
│   │   │   ┌──┴──┐                                    │   │   │
│   │   │   │Edge │                                    │   │   │
│   │   │   └──┬──┘                                    │   │   │
│   │   │      │                                        │   │   │
│   │   │   ┌──▼──┐                                    │   │   │
│   │   │   │Node D│                                   │   │   │
│   │   │   └──────┘                                    │   │   │
│   │   │                                               │   │   │
│   │   └─────────────────────────────────────────────────┘   │   │
│   │                                                         │   │
│   │   Sidebar Panel          Configuration Panel            │   │
│   │   ┌─────────────┐        ┌───────────────────┐         │   │
│   │   │LLMs         │        │ Selected Node     │         │   │
│   │   │  ├─OpenAI   │        │ Configuration     │         │   │
│   │   │  ├─Claude   │        │                   │         │   │
│   │   │  └─Ollama   │        │ [Inputs]          │         │   │
│   │   │Tools        │        │ [Outputs]         │         │   │
│   │   │  ├─Search   │        │ [Advanced]        │         │   │
│   │   │  └─...      │        │                   │         │   │
│   │   └─────────────┘        └───────────────────┘         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Backend Architecture

### Request Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                      REQUEST FLOW                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   1. Client sends HTTP request                                   │
│      │                                                          │
│      ▼                                                          │
│   2. Express Server receives request                             │
│      │                                                          │
│      ▼                                                          │
│   3. CORS Middleware validates origin                            │
│      │                                                          │
│      ▼                                                          │
│   4. Body Parser parses request body                             │
│      │                                                          │
│      ▼                                                          │
│   5. Auth Middleware validates token                             │
│      │                                                          │
│      │  ┌─────────────────────────────────────────────────┐     │
│      │  │  If authenticated:                              │     │
│      │  │    Continue to next middleware                  │     │
│      │  └─────────────────────────────────────────────────┘     │
│      │  ┌─────────────────────────────────────────────────┐     │
│      │  │  If NOT authenticated:                          │     │
│      │  │    Return 401 Unauthorized                      │     │
│      │  └─────────────────────────────────────────────────┘     │
│      │                                                          │
│      ▼                                                          │
│   6. Rate Limiting checks request count                          │
│      │                                                          │
│      ▼                                                          │
│   7. Route matching                                             │
│      │                                                          │
│      ▼                                                          │
│   8. Controller handles request                                  │
│      │                                                          │
│      ▼                                                          │
│   9. Service layer processes business logic                     │
│      │                                                          │
│      ▼                                                          │
│   10. Database operations (if needed)                            │
│      │                                                          │
│      ▼                                                          │
│   11. Response sent back to client                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Directory Structure

```
packages/server/src/
├── index.ts                    # App entry point
├── App.ts                      # App configuration
│
├── commands/                   # CLI commands
│   ├── start.ts
│   ├── worker.ts
│   └── user.ts
│
├── controllers/                # Request handlers
│   ├── chatflow/
│   │   ├── index.ts
│   │   ├── chatflowController.ts
│   │   └── ...
│   ├── prediction/
│   ├── chatmessage/
│   ├── credentials/
│   ├── nodes/
│   └── ...
│
├── routes/                     # Route definitions
│   ├── v1/
│   │   ├── chatflow.ts
│   │   ├── prediction.ts
│   │   ├── nodes.ts
│   │   └── ...
│   ├── get-upload-file/
│   └── index.ts
│
├── services/                   # Business logic
│   ├── chatflow/
│   │   ├── index.ts
│   │   ├── getChatflows.ts
│   │   ├── createChatflow.ts
│   │   └── ...
│   ├── prediction/
│   ├── nodes/
│   └── ...
│
├── database/                   # Database layer
│   ├── entities/              # TypeORM entities
│   │   ├── ChatFlow.ts
│   │   ├── ChatMessage.ts
│   │   ├── Credential.ts
│   │   └── ...
│   └── migrations/
│
├── queue/                      # BullMQ queue
│   ├── queues/
│   │   ├── prediction.ts
│   │   └── ...
│   └── handlers/
│
├── middlewares/                # Express middlewares
│   ├── auth/
│   ├── errors/
│   └── ...
│
├── utils/                      # Utility functions
│   ├── logger.ts
│   ├── telemetry.ts
│   └── ...
│
└── errors/                     # Error handling
    ├── internalFlowiseError/
    └── utils/
```

### Service Layer Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                      SERVICE LAYER PATTERN                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Controller                                                       │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                         │   │
│   │   const createChatflow = async (req, res) => {          │   │
│   │     try {                                               │   │
│   │       const result = await chatflowService.create(...)  │   │
│   │       res.status(201).json(result)                      │   │
│   │     } catch (error) {                                   │   │
│   │       handleError(error, res)                           │   │
│   │     }                                                   │   │
│   │   }                                                     │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   Service                                                     │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                         │   │
│   │   const createChatflow = async (data) => {              │   │
│   │     // Validation                                       │   │
│   │     if (!data.name) throw new ValidationError(...)      │   │
│   │                                                         │   │
│   │     // Business logic                                   │   │
│   │     const chatflow = new ChatFlow(data)                 │   │
│   │                                                         │   │
│   │     // Database operation                               │   │
│   │     await repository.save(chatflow)                     │   │
│   │                                                         │   │
│   │     return chatflow                                     │   │
│   │   }                                                     │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   Repository/Entity                                              │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                         │   │
│   │   @Entity()                                             │   │
│   │   class ChatFlow {                                      │   │
│   │     @PrimaryGeneratedColumn()                           │   │
│   │     id: string                                          │   │
│   │                                                         │   │
│   │     @Column()                                           │   │
│   │     name: string                                        │   │
│   │   }                                                     │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Components Architecture

### Node Framework

```
┌─────────────────────────────────────────────────────────────────┐
│                       NODE FRAMEWORK                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   INode Interface                                                │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                         │   │
│   │   interface INode {                                      │   │
│   │     label: string              // Display name           │   │
│   │     name: string               // Unique identifier      │   │
│   │     version: number            // Node version           │   │
│   │     type: string               // Node type              │   │
│   │     icon: string               // Icon filename          │   │
│   │     category: string           // Category               │   │
│   │     description: string        // Description            │   │
│   │     baseClasses: string[]      // LangChain base         │   │
│   │     inputs?: INodeParams[]     // Input configuration    │   │
│   │     outputs?: INodeParams[]    // Output configuration   │   │
│   │     credential?: INodeParams   // Credential config      │   │
│   │     loadMethods?: {...}        // Dynamic options        │   │
│   │     init(nodeData): Promise    // Initialization         │   │
│   │   }                                                     │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Node Categories

```
┌─────────────────────────────────────────────────────────────────┐
│                     NODE CATEGORIES                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │   LLMs   │  │  Tools   │  │  Chains  │  │  Memory  │        │
│  │          │  │          │  │          │  │          │        │
│  │- OpenAI  │  │- Search  │  │- Sequential│ │- Buffer │        │
│  │- Claude  │  │- Calculator│ │- Router  │  │- Summary │        │
│  │- Ollama  │  │- HTTP    │  │- Agent   │  │- Redis  │        │
│  │- Groq    │  │- Python  │  │- Retrieval│ │- MongoDB│        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
│                                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │Embedding │  │Vector    │  │Document  │  │ Text     │        │
│  │          │  │Stores    │  │Loaders   │  │Splitters │        │
│  │- OpenAI  │  │- Pinecone│  │- PDF     │  │- Character│        │
│  │- Cohere  │  │- Qdrant  │  │- Text    │  │- Recursive│        │
│  │- Hugging │  │- Weaviate│  │- CSV     │  │- Token   │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Node Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    NODE EXECUTION FLOW                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   1. Load chatflow configuration                                 │
│      │                                                          │
│      ▼                                                          │
│   2. Parse nodes and edges                                       │
│      │                                                          │
│      ▼                                                          │
│   3. Topological sort (order of execution)                       │
│      │                                                          │
│      ▼                                                          │
│   4. For each node in order:                                     │
│      │                                                          │
│      │  ┌─────────────────────────────────────────────────┐     │
│      │  │  a. Get node instance from pool                 │     │
│      │  │  b. Prepare input data                          │     │
│      │  │  c. Call node.init()                            │     │
│      │  │  d. Execute node logic                          │     │
│      │  │  e. Collect output                              │     │
│      │  │  f. Pass output to next nodes                   │     │
│      │  └─────────────────────────────────────────────────┘     │
│      │                                                          │
│      ▼                                                          │
│   5. Return final result                                         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Database Layer

### Entity Relationships

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATABASE ENTITIES                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────┐                                               │
│   │  ChatFlow   │                                               │
│   ├─────────────┤                                               │
│   │ id          │───┐                                           │
│   │ name        │   │                                           │
│   │ flowData    │   │                                           │
│   │ deployed    │   │                                           │
│   └─────────────┘   │                                           │
│                     │                                           │
│                     │ 1:N                                       │
│                     ▼                                           │
│   ┌─────────────┐   ┌─────────────────────────────────┐         │
│   │   User      │   │  ChatMessage                    │         │
│   ├─────────────┤   ├─────────────────────────────────┤         │
│   │ id          │   │ id          │◄───────────────────┤         │
│   │ name        │   │ chatflowId  │                   │         │
│   │ email       │   │ content     │                   │         │
│   │ password    │   │ role        │                   │         │
│   └─────────────┘   │ chatId      │                   │         │
│                     │ createdDate │                   │         │
│                     └─────────────────────────────────┘         │
│                                                                   │
│   ┌─────────────┐     ┌─────────────┐                           │
│   │  Credential │     │   Tool      │                           │
│   ├─────────────┤     ├─────────────┤                           │
│   │ id          │     │ id          │                           │
│   │ name        │     │ name        │                           │
│   │ encryptedData│    │ description │                           │
│   │ workspaceId │     │ func        │                           │
│   └─────────────┘     └─────────────┘                           │
│                            │                                    │
│                            │ 1:N                                │
│                            ▼                                    │
│                     ┌─────────────┐                             │
│                     │   Variable  │                             │
│                     ├─────────────┤                             │
│                     │ id          │                             │
│                     │ name        │                             │
│                     │ value       │                             │
│                     │ type        │                             │
│                     └─────────────┘                             │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### TypeORM Configuration

```typescript
// DataSource.ts
import { DataSource } from 'typeorm'

export const AppDataSource = new DataSource({
    type: (process.env.DATABASE_TYPE as any) || 'sqlite',
    database: process.env.DATABASE_PATH || './flowise.db',
    synchronize: true, // Auto-create tables (dev only)
    logging: process.env.LOG_LEVEL === 'debug',
    entities: [__dirname + '/entity/*.ts'],
    migrations: [__dirname + '/migration/*.ts']
    // MySQL/PostgreSQL options
    // host: process.env.DATABASE_HOST,
    // port: parseInt(process.env.DATABASE_PORT || '3306'),
    // username: process.env.DATABASE_USER,
    // password: process.env.DATABASE_PASSWORD,
    // database: process.env.DATABASE_NAME,
})
```

---

## Data Flow

### Chatflow Creation Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                 CHATFLOW CREATION FLOW                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   User (Frontend)                                               │
│   │                                                            │
│   │ 1. Drag & drop nodes onto canvas                           │
│   │ 2. Configure node parameters                               │
│   │ 3. Connect nodes with edges                                │
│   │ 4. Click "Save"                                            │
│   │                                                            │
│   ▼                                                            │
│   React Flow State (Redux)                                      │
│   │                                                            │
│   │ 5. Serialize canvas state to JSON                          │
│   │ 6. Include node configs                                    │
│   │                                                            │
│   ▼                                                            │
│   Frontend API Call                                             │
│   │                                                            │
│   │ 7. POST /api/v1/chatflows                                  │
│   │ 8. Body: { name, flowData, ... }                           │
│   │                                                            │
│   ▼                                                            │
│   Backend Controller                                            │
│   │                                                            │
│   │ 9. Validate request body                                    │
│   │ 10. Parse flowData JSON                                    │
│   │                                                            │
│   ▼                                                            │
│   Service Layer                                                 │
│   │                                                            │
│   │ 11. Encrypt sensitive data (credentials)                   │
│   │ 12. Create ChatFlow entity                                 │
│   │                                                            │
│   ▼                                                            │
│   TypeORM (Database)                                            │
│   │                                                            │
│   │ 13. INSERT INTO chatflows (...)                            │
│   │                                                            │
│   ▼                                                            │
│   Response                                                      │
│   │                                                            │
│   │ 14. Return created chatflow                                │
│   │                                                            │
│   ▼                                                            │
│   Frontend                                                      │
│   │                                                            │
│   │ 15. Update chatflow list                                   │
│   │ 16. Show success message                                   │
│   │                                                            │
└─────────────────────────────────────────────────────────────────┘
```

### Prediction Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                 PREDICTION EXECUTION FLOW                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   User Input                                                    │
│   │                                                            │
│   │ 1. User types message in chat interface                    │
│   │ 2. Frontend sends POST /api/v1/prediction/:chatflowId      │
│   │ 3. Body: { question, chatId, ... }                         │
│   │                                                            │
│   ▼                                                            │
│   Backend Controller                                            │
│   │                                                            │
│   │ 4. Validate request                                        │
│   │ 5. Load chatflow from database                             │
│   │ 6. Decrypt credentials                                     │
│   │                                                            │
│   ▼                                                            │
│   Flow Executor                                                 │
│   │                                                            │
│   │ 7. Parse flowData (nodes & edges)                          │
│   │ 8. Build execution graph                                   │
│   │ 9. Topological sort                                        │
│   │ 10. For each node in order:                                │
│   │     ├── Initialize node                                    │
│   │     ├── Execute node logic                                 │
│   │     ├── Collect output                                     │
│   │     └── Pass to next nodes                                 │
│   │                                                            │
│   ▼                                                            │
│   LLM Calls (if applicable)                                     │
│   │                                                            │
│   │ 11. For LLM nodes:                                         │
│   │     ├── Prepare prompt                                     │
│   │     ├── Call external API (OpenAI, etc.)                   │
│   │     ├── Stream response (if requested)                     │
│   │     └── Collect output                                     │
│   │                                                            │
│   ▼                                                            │
│   Response                                                      │
│   │                                                            │
│   │ 12. Send response back to client                           │
│   │     ├── Server-Sent Events (SSE) for streaming             │
│   │     └── JSON response for non-streaming                    │
│   │                                                            │
│   ▼                                                            │
│   Frontend                                                      │
│   │                                                            │
│   │ 13. Display message in chat interface                      │
│   │ 14. Save message to local state                            │
│   │                                                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Security Architecture

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                 AUTHENTICATION FLOW                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   1. User submits login form                                     │
│      │                                                          │
│      ▼                                                          │
│   2. POST /api/v1/login                                          │
│      │                                                          │
│      ▼                                                          │
│   3. Backend validates credentials                               │
│      │                                                          │
│      ▼                                                          │
│   4. Generate JWT token                                          │
│      │                                                          │
│      ▼                                                          │
│   5. Return token to client                                      │
│      │                                                          │
│      ▼                                                          │
│   6. Client stores token (localStorage)                          │
│      │                                                          │
│      ▼                                                          │
│   7. Subsequent requests include token                          │
│      │   Authorization: Bearer <token>                          │
│      │                                                          │
│      ▼                                                          │
│   8. Auth middleware validates token                             │
│      │   ├── Verify token signature                             │
│      │   ├── Check token expiration                             │
│      │   └── Extract user info                                  │
│      │                                                          │
│      │  ┌─────────────────────────────────────────────────┐     │
│      │  │  If valid:                                      │     │
│      │  │    Add user to request object                   │     │
│      │  │    Continue to next middleware                 │     │
│      │  └─────────────────────────────────────────────────┘     │
│      │  ┌─────────────────────────────────────────────────┐     │
│      │  │  If invalid:                                    │     │
│      │  │    Return 401 Unauthorized                     │     │
│      │  └─────────────────────────────────────────────────┘     │
│      │                                                          │
└─────────────────────────────────────────────────────────────────┘
```

### Credential Encryption

```
┌─────────────────────────────────────────────────────────────────┐
│                 CREDENTIAL ENCRYPTION                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   User Input (Frontend)                                          │
│   │                                                            │
│   │ 1. User enters API key                                      │
│   │ 2. Frontend encrypts (optional)                             │
│   │ 3. POST /api/v1/credentials                                 │
│   │                                                            │
│   ▼                                                            │
│   Backend (Credential Service)                                   │
│   │                                                            │
│   │ 4. Decrypt frontend encryption (if any)                     │
│   │ 5. Encrypt with master key                                  │
│   │ 6. Store in database                                        │
│   │                                                            │
│   ▼                                                            │
│   Database                                                       │
│   │                                                            │
│   │ 7. Stored as: ENCRYPTED_DATA                                │
│   │                                                            │
│   ▼                                                            │
│   Usage (when executing chatflow)                                │
│   │                                                            │
│   │ 8. Decrypt with master key                                  │
│   │ 9. Use in API calls                                         │
│   │ 10. Never expose to frontend                                │
│   │                                                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## Scalability & Performance

### Horizontal Scaling

```
┌─────────────────────────────────────────────────────────────────┐
│                 HORIZONTAL SCALING                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                        ┌─────────────────────┐                  │
│                        │    Load Balancer    │                  │
│                        │    (Nginx/Cloud)    │                  │
│                        └──────────┬──────────┘                  │
│                                   │                             │
│              ┌────────────────────┼────────────────────┐        │
│              │                    │                    │        │
│              ▼                    ▼                    ▼        │
│    ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐  │
│    │  Flowise Node 1 │  │  Flowise Node 2 │  │ Flowise Node│  │
│    │  (Port 3000)    │  │  (Port 3001)    │  │ N (Port 30..│  │
│    └────────┬────────┘  └────────┬────────┘  └──────┬───────┘  │
│             │                    │                    │          │
│             └────────────────────┼────────────────────┘          │
│                                  │                               │
│                                  ▼                               │
│                        ┌──────────────────┐                     │
│                        │  Shared Database │                     │
│                        │  (MySQL/PG)      │                     │
│                        └──────────────────┘                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Caching Strategy

```
┌─────────────────────────────────────────────────────────────────┐
│                    CACHING STRATEGY                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                    LAYER 1: In-Memory                   │   │
│   │                                                         │   │
│   │   - Node pool (singleton instances)                     │   │
│   │   - Configuration cache                                 │   │
│   │   - LRU cache cho embeddings                            │   │
│   │                                                         │   │
│   │   Lifetime: Application restart                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                    LAYER 2: Redis                       │   │
│   │                                                         │   │
│   │   - Session storage                                     │   │
│   │   - Rate limiting counters                              │   │
│   │   - API response caching                                │   │
│   │   - Chat history (optional)                             │   │
│   │                                                         │   │
│   │   Lifetime: Configurable (1h - 24h)                     │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                 LAYER 3: Database Cache                 │   │
│   │                                                         │   │
│   │   - TypeORM query cache                                 │   │
│   │   - Entity caching                                      │   │
│   │   - Metadata caching                                    │   │
│   │                                                         │   │
│   │   Lifetime: Query duration                              │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              │                                  │
│                              ▼                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                 LAYER 4: External Cache                 │   │
│   │                                                         │   │
│   │   - LLM response caching (n8n, LangChain)               │   │
│   │   - Vector store cache (Pinecone, Qdrant)               │   │
│   │   - Embedding cache                                     │   │
│   │                                                         │   │
│   │   Lifetime: Until data changes                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Deployment Architecture

### Docker Deployment

```
┌─────────────────────────────────────────────────────────────────┐
│                  DOCKER DEPLOYMENT                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   docker-compose.yml                                             │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                         │   │
│   │   version: '3.8'                                        │   │
│   │                                                         │   │
│   │   services:                                             │   │
│   │     flowise:                                            │   │
│   │       build: .                                          │   │
│   │       ports:                                            │   │
│   │         - "3000:3000"                                   │   │
│   │       environment:                                      │   │
│   │         - DATABASE_TYPE=sqlite                          │   │
│   │         - SECRETKEY_PATH=/root/.flowise                 │   │
│   │       volumes:                                          │   │
│   │         - flowise_data:/root/.flowise                   │   │
│   │                                                         │   │
│   │     redis:                                              │   │
│   │       image: redis:alpine                               │   │
│   │       ports:                                            │   │
│   │         - "6379:6379"                                   │   │
│   │                                                         │   │
│   │   volumes:                                              │   │
│   │     flowise_data:                                       │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Kubernetes Deployment

```
┌─────────────────────────────────────────────────────────────────┐
│                KUBERNETES DEPLOYMENT                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                    Namespace: flowise                   │   │
│   │                                                         │   │
│   │   ┌─────────────────────────────────────────────────┐   │   │
│   │   │              Deployment: flowise                │   │   │
│   │   │  ┌─────────────────────────────────────────┐   │   │   │
│   │   │  │         Pod: flowise-xxx               │   │   │   │
│   │   │  │  ┌─────────────────────────────────┐   │   │   │   │
│   │   │  │  │       Container: flowise       │   │   │   │   │
│   │   │  │  └─────────────────────────────────┘   │   │   │   │
│   │   │  └─────────────────────────────────────────┘   │   │   │
│   │   │  Replicas: 3 (configurable)                    │   │   │
│   │   └─────────────────────────────────────────────────┘   │   │
│   │                                                         │   │
│   │   ┌─────────────────────────────────────────────────┐   │   │
│   │   │              Service: flowise                   │   │   │
│   │   │  Type: LoadBalancer                             │   │   │
│   │   │  Port: 3000                                     │   │   │
│   │   └─────────────────────────────────────────────────┘   │   │
│   │                                                         │   │
│   │   ┌─────────────────────────────────────────────────┐   │   │
│   │   │              Ingress: flowise                   │   │   │
│   │   │  - host: flowise.example.com                    │   │   │
│   │   │  - tls: secret-name                             │   │   │
│   │   └─────────────────────────────────────────────────┘   │   │
│   │                                                         │   │
│   │   ┌─────────────────────────────────────────────────┐   │   │
│   │   │              ConfigMap: flowise-config         │   │   │
│   │   │  - DATABASE_TYPE=mysql                          │   │   │
│   │   │  - LOG_LEVEL=info                               │   │   │
│   │   └─────────────────────────────────────────────────┘   │   │
│   │                                                         │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Tài liệu liên quan

### Tài liệu trong ai-docs2s

| File                                           | Mô tả              |
| ---------------------------------------------- | ------------------ |
| [01-OVERVIEW.md](./01-OVERVIEW.md)             | Tổng quan dự án    |
| [02-INSTALLATION.md](./02-INSTALLATION.md)     | Cài đặt môi trường |
| [03-BACKEND-SETUP.md](./03-BACKEND-SETUP.md)   | Chạy Backend       |
| [04-FRONTEND-SETUP.md](./04-FRONTEND-SETUP.md) | Chạy Frontend      |
| [06-FIRST-TASK.md](./06-FIRST-TASK.md)         | Task đầu tiên      |

### Tài liệu bên ngoài

- [React Flow Documentation](https://reactflow.dev/)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [Express.js Documentation](https://expressjs.com/)
- [TypeORM Documentation](https://typeorm.io/)
- [LangChain.js Documentation](https://js.langchain.com/)

---

## ✅ Checklist Architecture

- [ ] Hiểu kiến trúc 3-tier
- [ ] Hiểu Frontend component hierarchy
- [ ] Hiểu Redux store structure
- [ ] Hiểu Backend request flow
- [ ] Hiểu Service layer pattern
- [ ] Hiểu Node framework
- [ ] Hiểu Database entities
- [ ] Hiểu Data flow (creation & execution)
- [ ] Hiểu Security architecture
- [ ] Hiểu Scaling & Caching strategy

---

## 🔜 Bước tiếp theo

Tiếp tục với tài liệu tiếp theo:

**[06-FIRST-TASK.md](./06-FIRST-TASK.md)** → Hướng dẫn hoàn thành task đầu tiên

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
