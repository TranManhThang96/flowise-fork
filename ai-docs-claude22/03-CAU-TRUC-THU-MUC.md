# 03. Cấu Trúc Thư Mục

## Tổng Quan Cấu Trúc

```
flowise/
├── packages/                    # Monorepo packages
│   ├── server/                  # Backend API
│   ├── ui/                      # Frontend React
│   ├── components/              # AI nodes
│   └── api-documentation/       # Swagger docs
├── docker/                      # Docker configs
├── .github/                     # GitHub workflows
├── package.json                 # Root package.json
├── pnpm-workspace.yaml          # PNPM workspace config
├── turbo.json                   # Turbo build config
├── .npmrc                       # NPM/PNPM config
├── Dockerfile                   # Production Docker image
└── CONTRIBUTING.md              # Contribution guide
```

## Chi Tiết packages/server (Backend)

```
packages/server/
├── src/
│   ├── commands/               # CLI commands (oclif)
│   │   ├── start.ts            # Start server command
│   │   ├── worker.ts           # Start worker command
│   │   └── user.ts             # User management command
│   │
│   ├── controllers/            # API controllers (46 files)
│   │   ├── chatflows/          # Chatflow CRUD
│   │   ├── predictions/        # AI predictions
│   │   ├── credentials/        # Credential management
│   │   ├── chatmessage/        # Chat history
│   │   ├── documentstore/      # Document management
│   │   ├── tools/              # Custom tools
│   │   ├── assistants/         # AI assistants
│   │   ├── vectors/            # Vector operations
│   │   └── ...
│   │
│   ├── database/
│   │   ├── entities/           # TypeORM entities (21 files)
│   │   │   ├── ChatFlow.ts
│   │   │   ├── ChatMessage.ts
│   │   │   ├── Credential.ts
│   │   │   ├── Tool.ts
│   │   │   ├── Assistant.ts
│   │   │   └── ...
│   │   └── migrations/         # Database migrations
│   │       ├── sqlite/
│   │       ├── postgres/
│   │       ├── mysql/
│   │       └── mariadb/
│   │
│   ├── enterprise/             # Enterprise features
│   │   ├── license/            # License management
│   │   └── workspaces/         # Multi-tenant workspaces
│   │
│   ├── middlewares/            # Express middlewares
│   │   ├── auth/               # Authentication
│   │   ├── errors/             # Error handling
│   │   └── ...
│   │
│   ├── routes/                 # API routes (58 files)
│   │   ├── chatflows/
│   │   ├── predictions/
│   │   ├── credentials/
│   │   └── ...
│   │
│   ├── services/               # Business logic (39 files)
│   │   ├── chatflows/
│   │   ├── predictions/
│   │   ├── credentials/
│   │   └── ...
│   │
│   ├── queue/                  # BullMQ queue
│   │   ├── QueueManager.ts
│   │   └── workers/
│   │
│   ├── metrics/                # Observability
│   │   ├── prometheus/
│   │   └── opentelemetry/
│   │
│   ├── utils/                  # Utility functions
│   │   ├── buildChatflow.ts    # Build chatflow graph
│   │   ├── getChatMessage.ts
│   │   ├── logger.ts           # Winston logger
│   │   └── ...
│   │
│   └── index.ts                # Entry point
│
├── bin/
│   └── run                     # CLI entry script
│
├── cypress/                    # E2E tests
├── .env.example                # Environment template
├── package.json
└── tsconfig.json
```

### Các File Quan Trọng trong Server

| File/Folder | Mô tả |
|-------------|-------|
| `src/index.ts` | Entry point, khởi tạo Express app |
| `src/commands/start.ts` | Logic khởi động server |
| `src/routes/` | Định nghĩa API endpoints |
| `src/controllers/` | Xử lý request/response |
| `src/services/` | Business logic chính |
| `src/database/entities/` | TypeORM entity definitions |
| `src/utils/buildChatflow.ts` | Core logic build và execute chatflow |

## Chi Tiết packages/ui (Frontend)

```
packages/ui/
├── src/
│   ├── api/                    # API client functions
│   │   ├── chatflows.js        # Chatflow API calls
│   │   ├── predictions.js      # Prediction API calls
│   │   ├── credentials.js      # Credential API calls
│   │   └── ...
│   │
│   ├── assets/                 # Static assets
│   │   ├── images/
│   │   └── scss/
│   │
│   ├── hooks/                  # React custom hooks
│   │   ├── useApi.js
│   │   └── ...
│   │
│   ├── layout/                 # Layout components
│   │   ├── MainLayout/
│   │   ├── MinimalLayout/
│   │   └── Customization/
│   │
│   ├── menu-items/             # Navigation menu config
│   │   ├── chatflows.js
│   │   ├── agentflows.js
│   │   ├── tools.js
│   │   └── ...
│   │
│   ├── routes/                 # React Router config
│   │   ├── index.jsx
│   │   ├── MainRoutes.jsx
│   │   └── AuthRoutes.jsx
│   │
│   ├── store/                  # Redux store
│   │   ├── index.js            # Store configuration
│   │   ├── reducer.js          # Root reducer
│   │   ├── context/            # React contexts
│   │   └── slices/             # Redux slices
│   │
│   ├── themes/                 # MUI theme config
│   │   ├── index.js
│   │   ├── palette.js
│   │   └── typography.js
│   │
│   ├── ui-component/           # Reusable components (27)
│   │   ├── button/
│   │   ├── cards/
│   │   ├── dialog/
│   │   ├── editor/             # Code editors
│   │   ├── extended/
│   │   └── ...
│   │
│   ├── views/                  # Page components (29)
│   │   ├── canvas/             # Flow editor canvas
│   │   ├── chatflows/          # Chatflow list/detail
│   │   ├── agentflows/         # Agentflow pages
│   │   ├── credentials/        # Credential management
│   │   ├── tools/              # Tools management
│   │   ├── assistants/         # Assistants pages
│   │   ├── docstore/           # Document store
│   │   ├── chatmessage/        # Chat interface
│   │   └── ...
│   │
│   ├── App.jsx                 # Root component
│   ├── index.jsx               # Entry point
│   └── config.js               # App configuration
│
├── public/                     # Static public files
├── .env.example                # Environment template
├── package.json
├── vite.config.js              # Vite configuration
└── index.html                  # HTML template
```

### Các File Quan Trọng trong UI

| File/Folder | Mô tả |
|-------------|-------|
| `src/views/canvas/` | Flow editor - nơi user kéo thả nodes |
| `src/views/chatflows/` | Quản lý danh sách chatflows |
| `src/api/` | Tất cả API calls đến backend |
| `src/store/` | Redux state management |
| `src/ui-component/` | Reusable UI components |
| `vite.config.js` | Cấu hình Vite, proxy settings |

## Chi Tiết packages/components (AI Nodes)

```
packages/components/
├── src/
│   └── index.ts                # Export all components
│
├── nodes/                      # Node definitions (27 categories)
│   ├── agents/                 # AI agents (14 types)
│   │   ├── ConversationalAgent/
│   │   ├── OpenAIAssistant/
│   │   ├── ToolAgent/
│   │   └── ...
│   │
│   ├── chains/                 # LangChain chains
│   │   ├── ConversationChain/
│   │   ├── LLMChain/
│   │   ├── RetrievalQAChain/
│   │   └── ...
│   │
│   ├── chatmodels/             # Chat models (31 providers)
│   │   ├── ChatOpenAI/
│   │   ├── ChatAnthropic/
│   │   ├── ChatGoogleGenerativeAI/
│   │   ├── ChatMistralAI/
│   │   └── ...
│   │
│   ├── documentloaders/        # Document loaders (41 types)
│   │   ├── pdfFile/
│   │   ├── docxFile/
│   │   ├── csvFile/
│   │   ├── webCrawler/
│   │   └── ...
│   │
│   ├── embeddings/             # Embedding models (17 types)
│   │   ├── OpenAIEmbedding/
│   │   ├── CohereEmbedding/
│   │   └── ...
│   │
│   ├── llms/                   # Language models (14 types)
│   │   ├── OpenAI/
│   │   ├── Replicate/
│   │   └── ...
│   │
│   ├── memory/                 # Memory systems (14 types)
│   │   ├── BufferMemory/
│   │   ├── ConversationSummaryMemory/
│   │   ├── RedisBackedChatMemory/
│   │   └── ...
│   │
│   ├── retrievers/             # Retrieval systems (17 types)
│   │   ├── vectorStoreRetriever/
│   │   ├── multiQueryRetriever/
│   │   └── ...
│   │
│   ├── textsplitters/          # Text splitters
│   │   ├── recursiveCharacterTextSplitter/
│   │   ├── tokenTextSplitter/
│   │   └── ...
│   │
│   ├── tools/                  # Tools (42 types)
│   │   ├── calculator/
│   │   ├── googleSearch/
│   │   ├── webBrowser/
│   │   ├── customTool/
│   │   └── ...
│   │
│   ├── vectorstores/           # Vector databases (26 types)
│   │   ├── Pinecone/
│   │   ├── Qdrant/
│   │   ├── Chroma/
│   │   ├── Weaviate/
│   │   ├── Milvus/
│   │   └── ...
│   │
│   └── ...
│
├── credentials/                # Credential definitions
│   ├── OpenAIApi.credential.ts
│   ├── AnthropicApi.credential.ts
│   └── ...
│
├── dist/                       # Compiled output
├── package.json
└── tsconfig.json
```

### Cấu Trúc Một Node

Mỗi node có cấu trúc:
```
nodes/chatmodels/ChatOpenAI/
├── ChatOpenAI.ts               # Node implementation
├── openai.svg                  # Node icon
└── FlowiseChatOpenAI.ts        # Extended class (optional)
```

## Các File Config Quan Trọng

### Root Level

| File | Mô tả |
|------|-------|
| `package.json` | Monorepo scripts và dependencies |
| `pnpm-workspace.yaml` | Định nghĩa workspace packages |
| `turbo.json` | Turbo build pipeline config |
| `.npmrc` | PNPM configuration |
| `Dockerfile` | Production Docker image |

### packages/server

| File | Mô tả |
|------|-------|
| `.env.example` | Template biến môi trường |
| `package.json` | Server dependencies |
| `tsconfig.json` | TypeScript config |
| `ormconfig.ts` | TypeORM configuration |

### packages/ui

| File | Mô tả |
|------|-------|
| `.env.example` | Template biến môi trường |
| `vite.config.js` | Vite build config |
| `package.json` | UI dependencies |

## Tiếp Theo

Đọc [04-HUONG-DAN-CAI-DAT.md](./04-HUONG-DAN-CAI-DAT.md) để bắt đầu cài đặt môi trường.
