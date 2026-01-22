# 05-ARCHITECTURE - KIẾN TRÚC HỆ THỐNG CHI TIẾT

## 🎯 MỤC TIÊU

Sau khi hoàn thành phần này, bạn sẽ hiểu rõ kiến trúc của Flowise từ cao xuống thấp.

**Thời gian ước tính: 20 phút**

---

## 🏗️ TỔNG QUAN KIẾN TRÚC

Flowise sử dụng **3-tier architecture** với **monorepo structure**:

```
┌─────────────────────────────────────────────────────────────────────┐
│                           FLOWISE ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │                     PRESENTATION TIER                        │   │
│   │   ┌─────────────────────────────────────────────────────┐   │   │
│   │   │                 Frontend (React)                     │   │   │
│   │   │  • Canvas Builder    • Chat Interface    • Dashboard │   │   │
│   │   └─────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                    │                                   │
│                                    ▼                                   │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │                   APPLICATION TIER                          │   │
│   │   ┌─────────────────────────────────────────────────────┐   │   │
│   │   │                Backend (Node.js)                     │   │   │
│   │   │  • REST API    • Chatflow Engine    • Auth & Auth   │   │   │
│   │   └─────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                    │                                   │
│                                    ▼                                   │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │                      DATA TIER                              │   │
│   │   ┌─────────────────────────────────────────────────────┐   │   │
│   │   │           Database + External Services              │   │   │
│   │   │  • SQLite/MySQL    • Redis Cache    • LLM APIs      │   │   │
│   │   └─────────────────────────────────────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🎨 FRONTEND ARCHITECTURE

### Component Hierarchy

```
App.jsx (Root)
├── ErrorBoundary (Error handling)
├── ConfigProvider (Theme & Config)
├── Router (React Router)
├── RequireAuth (Authentication wrapper)
│   └── MainLayout (Main app layout)
│       ├── HeaderBar (Top navigation)
│       ├── Sidebar (Left navigation)
│       │   └── MenuList (Navigation items)
│       └── Content (Main content area)
│           ├── Dashboard (Home page)
│           ├── Chatflows (Chatflow list)
│           │   └── ChatflowDetail (Canvas builder)
│           │       └── Canvas (React Flow)
│           │           ├── NodeSelector (Node picker)
│           │           ├── NodeInputs (Node config)
│           │           └── NodeRenderer (Node display)
│           ├── Settings (Settings pages)
│           └── Chatbot (Chat interface)
```

### State Management (Redux)

```
Redux Store Structure:
{
  canvas: {           // Chatflow canvas state
    nodes: [],        // ReactFlow nodes
    edges: [],        // ReactFlow edges
    selectedNode: null,
    viewport: {x, y, zoom},
    chatflow: null,
    isDirty: false
  },

  chatflows: {        // Chatflow data
    allChatflows: [],
    currentChatflow: null,
    loading: false
  },

  auth: {             // Authentication
    isAuthenticated: false,
    user: {},
    token: null,
    loading: false
  },

  customization: {    // UI customization
    theme: 'light',
    language: 'en'
  },

  notifier: {         // Notifications
    messages: []
  }
}
```

### React Flow Integration

Canvas sử dụng React Flow để render nodes và connections:

```
Canvas Component
├── ReactFlow (Main canvas)
│   ├── Background (Grid background)
│   ├── Controls (Zoom, pan controls)
│   ├── MiniMap (Canvas overview)
│   └── NodeRenderer (Custom node components)
│
├── Sidebar (Node picker)
│   ├── NodeCategory (LLMs, Tools, etc.)
│   └── NodeItem (Draggable node)
│
└── NodeEditor (Configuration panel)
    ├── NodeInputs (Dynamic form)
    └── NodeOutputs (Output preview)
```

---

## ⚙️ BACKEND ARCHITECTURE

### Request Flow

```
1. HTTP Request → Express Server
2. CORS Middleware → Validate origin
3. Body Parser → Parse JSON/form data
4. Auth Middleware → Validate JWT token
5. Route Matching → Find controller
6. Controller → Handle business logic
7. Service Layer → Execute operations
8. Database/External APIs → Data operations
9. Response → Send back to client
```

### Core Components

```
Backend Structure:
├── index.ts (Entry point)
├── App.ts (App configuration)
├── routes/ (API routes)
│   ├── v1/
│   │   ├── chatflow.ts
│   │   ├── prediction.ts
│   │   ├── nodes.ts
│   │   └── ...
│   └── index.ts
├── controllers/ (Request handlers)
│   ├── chatflowController.ts
│   ├── predictionController.ts
│   └── ...
├── services/ (Business logic)
│   ├── chatflowService.ts
│   ├── predictionService.ts
│   └── ...
├── database/ (Data layer)
│   ├── entities/ (TypeORM entities)
│   └── migrations/
├── utils/ (Utilities)
│   ├── logger.ts
│   ├── telemetry.ts
│   └── ...
└── errors/ (Error handling)
```

### Service Layer Pattern

```
Controller (HTTP layer)
├── Validate request
├── Call service
├── Handle errors
└── Send response

Service (Business logic)
├── Validate business rules
├── Coordinate operations
├── Handle transactions
└── Return results

Repository (Data access)
├── Query database
├── Map to entities
├── Cache operations
└── Return data
```

---

## 🔧 COMPONENTS ARCHITECTURE

### Node Framework

Mọi node trong Flowise đều implement INode interface:

```typescript
interface INode {
    // Metadata
    label: string // Display name
    name: string // Unique identifier
    version: number // Node version
    type: string // Node type
    icon: string // Icon filename
    category: string // Category (LLMs, Tools, etc.)
    description: string // Description

    // Configuration
    inputs?: INodeParams[] // Input parameters
    outputs?: INodeParams[] // Output parameters
    credential?: INodeParams // Credential config

    // Functionality
    loadMethods?: Record<string, Function> // Dynamic options
    init(nodeData: INodeData): Promise<any> // Initialization
}
```

### Node Categories

```
Node Categories:
├── LLMs (Language Models)
│   ├── OpenAI, Anthropic, Claude
│   ├── Ollama, Groq, Mistral
│   └── Local models
├── Chat Models
│   ├── ChatGPT, Claude Chat
│   └── Specialized chat models
├── Embeddings
│   ├── OpenAI, Cohere, HuggingFace
│   └── Custom embeddings
├── Vector Stores
│   ├── Pinecone, Qdrant, Weaviate
│   ├── Chroma, Elasticsearch
│   └── Custom vector stores
├── Document Loaders
│   ├── PDF, Text, CSV, JSON
│   ├── Web, Notion, GitHub
│   └── Custom loaders
├── Text Splitters
│   ├── Character, Recursive
│   └── Token-based
├── Prompts
│   ├── Prompt Templates
│   ├── Chat Prompts
│   └── Few-shot prompts
├── Chains
│   ├── Sequential, Router
│   ├── RetrievalQA, Agent
│   └── Custom chains
├── Tools
│   ├── Search, Calculator
│   ├── HTTP, API calls
│   └── Custom tools
├── Memory
│   ├── Buffer, Summary
│   ├── Redis, Database
│   └── Custom memory
├── Agents
│   ├── Zero-shot, ReAct
│   ├── Conversational
│   └── Custom agents
└── Utilities
    ├── JSON, Text processing
    ├── Data transformation
    └── Custom utilities
```

### Node Execution Flow

```
1. User triggers prediction
2. Backend loads chatflow configuration
3. Parse nodes and edges from JSON
4. Build directed acyclic graph (DAG)
5. Topological sort to determine execution order
6. For each node in order:
   ├── Load node instance from pool
   ├── Prepare input data from previous nodes
   ├── Call node.init() with configuration
   ├── Execute node logic (API calls, processing)
   ├── Collect output data
   └── Pass output to next nodes
7. Return final result to user
```

---

## 💾 DATABASE ARCHITECTURE

### Entity Relationships

```
Core Entities:
├── User (Authentication)
│   ├── id, email, password
│   └── role (admin/user)
├── ChatFlow (Main workflows)
│   ├── id, name, flowData
│   ├── deployed, isPublic
│   └── apikeyid, category
├── ChatMessage (Conversations)
│   ├── id, role, content
│   ├── chatflowid, chatId
│   └── sourceDocuments, usedTools
├── Credential (API keys)
│   ├── id, name, encryptedData
│   └── workspaceId
├── Tool (Custom tools)
│   ├── id, name, description
│   └── schema, func
├── Variable (Environment variables)
│   ├── id, name, value, type
│   └── workspaceId
└── Execution (Run history)
    ├── id, executionData, state
    ├── sessionId, agentflowId
    └── createdDate, stoppedDate
```

### Database Schema

```sql
-- Main tables
CREATE TABLE chatflow (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  flowData TEXT,
  deployed BOOLEAN DEFAULT 0,
  isPublic BOOLEAN DEFAULT 0,
  apikeyid TEXT,
  category TEXT,
  workspaceId TEXT,
  createdDate DATETIME DEFAULT CURRENT_TIMESTAMP,
  updatedDate DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE chatmessage (
  id TEXT PRIMARY KEY,
  role TEXT NOT NULL,
  content TEXT,
  chatflowid TEXT,
  chatId TEXT,
  sessionId TEXT,
  createdDate DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (chatflowid) REFERENCES chatflow(id)
);

CREATE TABLE credential (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  encryptedData TEXT,
  workspaceId TEXT,
  createdDate DATETIME DEFAULT CURRENT_TIMESTAMP,
  updatedDate DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔄 DATA FLOW

### Chatflow Creation Flow

```
Frontend (React)          Backend (Express)         Database (TypeORM)
     │                           │                         │
     │ 1. User drags nodes       │                         │
     │    on canvas              │                         │
     │                           │                         │
     │ 2. User clicks Save       │                         │
     │                           │                         │
     │ 3. Serialize canvas       │                         │
     │    to JSON                │                         │
     │                           │                         │
     │ 4. POST /api/v1/chatflows │                         │
     │    {name, flowData}       │                         │
     │                           │                         │
     │                           │ 5. Validate request     │
     │                           │                         │
     │                           │ 6. Encrypt credentials  │
     │                           │                         │
     │                           │ 7. Create ChatFlow      │
     │                           │    entity               │
     │                           │                         │
     │                           │ 8. Save to database     │
     │                           │                         │
     │                           │ 9. Return chatflow      │
     │ 10. Update UI             │                         │
     │                           │                         │
     │ 11. Show success          │                         │
```

### Prediction Execution Flow

```
Frontend (React)          Backend (Express)         External APIs
     │                           │                         │
     │ 1. User sends message     │                         │
     │    "Hello AI"             │                         │
     │                           │                         │
     │ 2. POST /api/prediction   │                         │
     │    {question, chatId}     │                         │
     │                           │                         │
     │                           │ 3. Load chatflow        │
     │                           │                         │
     │                           │ 4. Decrypt credentials  │
     │                           │                         │
     │                           │ 5. Parse flowData       │
     │                           │                         │
     │                           │ 6. Build execution graph│
     │                           │                         │
     │                           │ 7. Execute nodes:       │
     │                           │    ├── Load LLM node    │
     │                           │    ├── Call OpenAI API  │
     │                           │    ├── Get response     │
     │                           │    └── Return result    │
     │                           │                         │
     │ 8. Display response       │                         │
     │                           │                         │
     │ 9. Save to chat history   │                         │
```

---

## 🔐 SECURITY ARCHITECTURE

### Authentication Flow

```
1. User submits login form
   ↓
2. POST /api/v1/login
   ↓
3. Backend validates credentials
   ↓
4. Generate JWT token
   ↓
5. Return token to client
   ↓
6. Client stores token (localStorage)
   ↓
7. Subsequent requests include token
   Authorization: Bearer <token>
   ↓
8. Auth middleware validates token
   ├── Verify signature
   ├── Check expiration
   └── Extract user info
   ↓
9. Allow or deny access
```

### Credential Encryption

```
User Input → Frontend
     ↓
Encrypt (optional) → Frontend
     ↓
POST /api/credentials → Backend
     ↓
Decrypt → Backend
     ↓
Encrypt with master key → Backend
     ↓
Store in database → Database
     ↓
Decrypt with master key → Backend (when used)
     ↓
Use in API calls → External APIs
```

### Authorization

```
Role-Based Access Control:
├── Admin
│   ├── Create/edit/delete all chatflows
│   ├── Manage users
│   └── View all analytics
├── User
│   ├── Create/edit own chatflows
│   ├── View own analytics
│   └── Use shared chatflows
└── Public (no login)
    ├── Use public chatflows
    └── Limited API access
```

---

## 🚀 SCALABILITY & PERFORMANCE

### Horizontal Scaling

```
Load Balancer (Nginx/Cloud)
        │
    ┌───┼───┐
    │   │   │
┌───▼───▼───▼───┐
│ Flowise Node 1 │
│ Port 3000      │
└───────────────┘
        │
    ┌───┼───┐
    │   │   │
┌───▼───▼───▼───┐
│ Flowise Node 2 │
│ Port 3001      │
└───────────────┘
        │
        ▼
    Shared Database
  (MySQL/PostgreSQL)
```

### Caching Strategy

```
Layer 1: In-Memory Cache
├── Node instances (singleton)
├── Configuration cache
├── API responses (short-lived)

Layer 2: Redis Cache
├── Session storage
├── User data
├── API response cache (longer-lived)

Layer 3: Database Cache
├── Query result cache
├── Entity cache
├── Metadata cache

Layer 4: External Cache
├── LLM response cache
├── Embedding cache
├── Vector store cache
```

### Queue Processing

```
BullMQ Queue System:
├── Prediction Queue (high priority)
│   ├── User chat requests
│   ├── Immediate responses needed
│   └── Rate limited
├── Background Queue (low priority)
│   ├── Data processing
│   ├── Report generation
│   └── Maintenance tasks
└── Worker Processes
    ├── Multiple worker instances
    ├── Auto-scaling
    └── Error recovery
```

---

## 📊 MONITORING & OBSERVABILITY

### Application Metrics

```
Prometheus Metrics:
├── HTTP Request Count
│   ├── By endpoint (/api/v1/chatflows)
│   ├── By method (GET, POST)
│   └── By status (2xx, 4xx, 5xx)
├── Response Time
│   ├── Average latency
│   ├── 95th percentile
│   └── 99th percentile
├── Database Queries
│   ├── Query count
│   ├── Query duration
│   └── Connection pool usage
├── Queue Metrics
│   ├── Jobs waiting
│   ├── Jobs processing
│   └── Jobs failed
└── System Metrics
    ├── CPU usage
    ├── Memory usage
    ├── Disk I/O
    └── Network I/O
```

### Logging Strategy

```
Winston Logger Configuration:
├── Console Transport (development)
│   ├── Colorized output
│   ├── Detailed stack traces
│   └── All log levels
├── File Transport (production)
│   ├── error.log (ERROR level)
│   ├── combined.log (INFO+)
│   └── Rotation (daily, size-based)
└── Structured JSON format
    ├── Timestamp
    ├── Log level
    ├── Message
    ├── Context data
    └── Request ID (correlation)
```

### Error Tracking

```
Error Handling:
├── Application Errors
│   ├── Validation errors (4xx)
│   ├── System errors (5xx)
│   └── Custom error classes
├── Monitoring
│   ├── Error rates
│   ├── Error trends
│   └── Alerting
└── Debugging
    ├── Stack traces
    ├── Request context
    └── User information
```

---

## 🔧 DEPLOYMENT ARCHITECTURE

### Development Environment

```
Local Development:
├── Frontend: http://localhost:8080
├── Backend: http://localhost:3000
├── Database: SQLite (~/.flowise/flowise.db)
├── Hot reload: Enabled
└── Debugging: Full access
```

### Production Environment

```
Production Deployment:
├── Load Balancer (nginx/cloud)
├── Application Servers (3+ instances)
├── Database (MySQL/PostgreSQL)
├── Redis Cache (optional)
├── File Storage (S3/local)
├── Monitoring (Prometheus/Grafana)
└── Logging (ELK stack)
```

### Docker Deployment

```
Docker Compose Stack:
├── flowise-app (Node.js app)
├── flowise-db (PostgreSQL/MySQL)
├── redis (cache)
├── nginx (reverse proxy)
└── prometheus (monitoring)
```

---

## 🎯 ARCHITECTURE PRINCIPLES

### 1. Separation of Concerns

```
├── Routes: API endpoints only
├── Controllers: HTTP request/response
├── Services: Business logic
├── Repositories: Data access
└── Utils: Helper functions
```

### 2. Dependency Injection

```
Services receive dependencies:
├── Database connection
├── External API clients
├── Configuration
└── Other services
```

### 3. Error Boundaries

```
Error handling at multiple levels:
├── Controller level (HTTP errors)
├── Service level (business errors)
├── Global level (uncaught exceptions)
└── Client level (UI error boundaries)
```

### 4. Configuration Management

```
Environment-based configuration:
├── .env files (local)
├── Environment variables (production)
├── Config validation
└── Hot reloading (development)
```

### 5. API Design

```
REST API principles:
├── Resource-based URLs
├── HTTP methods (GET, POST, PUT, DELETE)
├── Status codes
├── JSON responses
└── Pagination for lists
```

---

## 📋 CHECKLIST ARCHITECTURE

- [ ] Hiểu 3-tier architecture (Presentation, Application, Data)
- [ ] Hiểu monorepo structure với pnpm workspaces
- [ ] Hiểu React component hierarchy và Redux state
- [ ] Hiểu Express request flow và service layer
- [ ] Hiểu node framework và execution flow
- [ ] Hiểu database schema và relationships
- [ ] Hiểu authentication và authorization flow
- [ ] Hiểu caching strategy và scalability
- [ ] Hiểu monitoring và error tracking
- [ ] Hiểu deployment architectures

---

## 🎯 NEXT STEPS

1. **Create your first chatflow** (practice what you learned)
2. **Make your first contribution** (06-FIRST-PULL-REQUEST.md)
3. **Deep dive into specific areas** (choose your interest)

---

## 📚 FURTHER READING

- [React Documentation](https://react.dev/)
- [Node.js Best Practices](https://nodejs.org/en/docs/guides/)
- [TypeORM Documentation](https://typeorm.io/)
- [LangChain Documentation](https://js.langchain.com/)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)

---

**🎉 Architecture understood! Ready to build amazing things!**

---

_Tài liệu này được cập nhật liên tục. Last updated: 2025-01-22_
