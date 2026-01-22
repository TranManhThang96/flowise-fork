# Cấu Trúc Thư Mục Flowise

Tài liệu này giải thích chi tiết cấu trúc thư mục của dự án Flowise.

## 📋 Mục Lục

- [Cấu trúc tổng quan](#cấu-trúc-tổng-quan)
- [Cấu trúc Server Package](#cấu-trúc-server-package)
- [Cấu trúc UI Package](#cấu-trúc-ui-package)
- [Cấu trúc Components Package](#cấu-trúc-components-package)
- [Cấu trúc root](#cấu-trúc-root)

---

## Cấu trúc tổng quan

```
Flowise/
├── packages/               # Main packages
│   ├── server/            # Backend API
│   ├── ui/                # Frontend UI
│   ├── components/        # Custom nodes
│   └── api-documentation/ # Swagger docs
├── docker/                # Docker configs
├── metrics/               # Monitoring configs
├── ai-docs/              # 📚 Tài liệu nội bộ
├── AGENTS.md             # Agentic AI instructions
├── package.json          # Root package.json
├── pnpm-workspace.yaml   # pnpm workspace config
├── turbo.json            # Turbo build system
├── .eslintrc.js          # ESLint config
└── .gitignore            # Git ignore rules
```

---

## Cấu trúc Server Package

```
packages/server/
├── bin/                          # CLI executable
│   ├── run                        # Main CLI script
│   └── dev                        # Dev CLI script
├── src/                          # Source code
│   ├── commands/                  # CLI commands
│   │   ├── start.ts              # Start server command
│   │   ├── worker.ts             # Worker command
│   │   ├── user.ts               # User management command
│   │   └── base.ts               # Base command class
│   ├── controllers/               # API controllers
│   │   ├── chatflow/             # Chatflow endpoints
│   │   ├── prediction/           # Prediction endpoints
│   │   ├── credentials/          # Credential endpoints
│   │   ├── nodes/               # Node endpoints
│   │   ├── chatmessage/          # Chat message endpoints
│   │   ├── tools/               # Tool endpoints
│   │   ├── assistants/          # Assistant endpoints
│   │   ├── apikey/              # API key endpoints
│   │   ├── feedback/            # Feedback endpoints
│   │   ├── upload/              # File upload endpoints
│   │   ├── openai-realtime/     # OpenAI realtime endpoints
│   │   ├── public-chatflows/    # Public chatflow endpoints
│   │   ├── variable/            # Variable endpoints
│   │   ├── evaluator/           # Evaluator endpoints
│   │   ├── analytic/            # Analytics endpoints
│   │   ├── documentstore/       # Document store endpoints
│   │   ├── execution/           # Execution endpoints
│   │   ├── lead/                # Lead endpoints
│   │   └── ping/                # Health check endpoint
│   ├── database/                 # Database configuration
│   │   ├── entities/            # TypeORM entities
│   │   │   ├── ChatFlow.ts
│   │   │   ├── ChatMessage.ts
│   │   │   ├── Credential.ts
│   │   │   ├── Tool.ts
│   │   │   ├── Assistant.ts
│   │   │   ├── ApiKey.ts
│   │   │   ├── Variable.ts
│   │   │   ├── Lead.ts
│   │   │   ├── Evaluation.ts
│   │   │   ├── EvaluationRun.ts
│   │   │   ├── Dataset.ts
│   │   │   ├── DatasetRow.ts
│   │   │   ├── DocumentStore.ts
│   │   │   ├── DocumentStoreFileChunk.ts
│   │   │   ├── UpsertHistory.ts
│   │   │   ├── Execution.ts
│   │   │   ├── Feedback.ts
│   │   │   └── index.ts
│   │   └── migrations/          # Database migrations
│   │       ├── sqlite/          # SQLite migrations
│   │       └── mysql/           # MySQL migrations
│   ├── enterprise/               # Enterprise features
│   │   ├── api/                 # Enterprise API
│   │   ├── database/            # Enterprise entities
│   │   └── queue/               # Enterprise queue
│   ├── middlewares/              # Express middlewares
│   │   ├── api-key/             # API key validation
│   │   ├── auth/                # Authentication
│   │   ├── errors/              # Error handling
│   │   ├── rate-limit/          # Rate limiting
│   │   └── stripe-webhook/      # Stripe webhook
│   ├── queue/                    # BullMQ queue management
│   │   ├── queues/              # Queue definitions
│   │   ├── handlers/            # Job handlers
│   │   └── index.ts             # Queue manager
│   ├── routes/                   # API route definitions
│   │   ├── v1/                  # v1 API routes
│   │   │   ├── chatflow/
│   │   │   ├── prediction/
│   │   │   ├── credentials/
│   │   │   ├── nodes/
│   │   │   └── ...
│   │   ├── get-upload-file/
│   │   ├── openai-realtime/
│   │   ├── ping/
│   │   └── public-chatflows/
│   ├── services/                 # Business logic
│   │   ├── nodes/               # Node service
│   │   ├── chatflow/            # Chatflow service
│   │   ├── prediction/          # Prediction service
│   │   ├── credentials/         # Credential service
│   │   ├── tools/               # Tool service
│   │   ├── assistants/          # Assistant service
│   │   ├── apikey/              # API key service
│   │   ├── feedback/            # Feedback service
│   │   ├── variable/            # Variable service
│   │   ├── evaluator/           # Evaluator service
│   │   ├── analytic/            # Analytics service
│   │   ├── documentstore/       # Document store service
│   │   ├── execution/           # Execution service
│   │   ├── lead/                # Lead service
│   │   ├── evaluations/         # Evaluations
│   │   │   ├── EvaluatorRunner.ts
│   │   │   ├── LLMEvaluationRunner.ts
│   │   │   └── index.ts
│   │   ├── agentflowv2-generator/ # AgentFlow generator
│   │   ├── cache/               # Cache service
│   │   ├── telemetry/           # Telemetry service
│   │   └── index.ts             # Service exports
│   ├── utils/                    # Utility functions
│   │   ├── telemetry.ts         # Telemetry utils
│   │   ├── logger.ts            # Logger (Winston)
│   │   ├── getRunningExpressApp.ts
│   │   ├── typeormDataSource.ts # TypeORM data source
│   │   ├── constants.ts         # Constants
│   │   ├── executeFlow.ts       # Flow execution logic
│   │   ├── databaseEntities.ts  # Database entities export
│   │   └── ...
│   ├── errors/                   # Error handling
│   │   ├── internalFlowiseError/ # Custom error class
│   │   └── utils/                # Error utils
│   ├── metrics/                  # Metrics & monitoring
│   │   ├── OpenTelemetry.ts     # OpenTelemetry config
│   │   └── Prometheus.ts        # Prometheus metrics
│   ├── middlewares.ts             # Middleware registration
│   ├── routes.ts                 # Route registration
│   ├── index.ts                  # Main app entry point
│   ├── DataSource.ts             # Data source config
│   ├── CachePool.ts              # Cache pool
│   ├── UsageCacheManager.ts      # Usage cache manager
│   ├── NodesPool.ts              # Nodes pool
│   ├── IdentityManager.ts        # Identity management
│   ├── StripeManager.ts          # Stripe integration
│   ├── AbortControllerPool.ts   # Abort controller pool
│   ├── AppConfig.ts              # App configuration
│   └── Interface.ts              # TypeScript interfaces
├── test/                         # Tests
│   ├── routes/                   # Route tests
│   ├── utils/                    # Utility tests
│   └── index.test.ts             # Test entry point
├── .env.example                  # Environment variables example
├── .env                          # Environment variables (gitignored)
├── package.json                  # Package config
├── tsconfig.json                # TypeScript config
├── jest.config.js               # Jest config
├── oclif.manifest.json          # Oclif manifest
└── dist/                        # Build output (gitignored)
```

---

## Cấu trúc UI Package

```
packages/ui/
├── src/                         # Source code
│   ├── api/                      # API client functions
│   │   ├── nodes.js             # Node API calls
│   │   ├── credentials.js       # Credential API calls
│   │   ├── chatmessage.js       # Chat API calls
│   │   ├── tools.js             # Tool API calls
│   │   ├── assistants.js        # Assistant API calls
│   │   ├── apikey.js            # API key API calls
│   │   ├── evaluator.js         # Evaluator API calls
│   │   ├── documentstore.js     # Document store API calls
│   │   ├── execution.js         # Execution API calls
│   │   ├── variable.js          # Variable API calls
│   │   ├── feedback.js          # Feedback API calls
│   │   ├── analytic.js          # Analytics API calls
│   │   ├── loginmethod.js       # Login method API calls
│   │   ├── audit.js             # Audit API calls
│   │   ├── pricing.js           # Pricing API calls
│   │   ├── tts.js               # Text-to-speech API calls
│   │   ├── chatmessagefeedback.js # Chat message feedback API calls
│   │   ├── scraper.js           # Scraper API calls
│   │   ├── log.js               # Log API calls
│   │   ├── prompt.js            # Prompt API calls
│   │   ├── client.js            # Axios client instance
│   │   └── index.js            # API exports
│   ├── ui-component/             # Reusable components
│   │   ├── input/               # Input components
│   │   │   ├── Input.jsx
│   │   │   ├── RichInput.jsx
│   │   │   └── SuggestionList.jsx
│   │   ├── slider/              # Slider components
│   │   │   └── InputSlider.jsx
│   │   ├── table/               # Table components
│   │   │   ├── Table.jsx
│   │   │   ├── TableStyles.jsx
│   │   │   ├── FlowListTable.jsx
│   │   │   ├── ToolsListTable.jsx
│   │   │   ├── DocumentStoreTable.jsx
│   │   │   ├── FilesTable.jsx
│   │   │   ├── ExecutionsListTable.jsx
│   │   │   └── MarketplaceTable.jsx
│   │   ├── markdown/            # Markdown components
│   │   │   ├── CodeBlock.jsx
│   │   │   └── MemoizedReactMarkdown.jsx
│   │   ├── safe/                # Safe HTML renderer
│   │   │   └── SafeHTML.jsx
│   │   └── rbac/               # RBAC components
│   │       └── available.jsx
│   ├── views/                    # Page components
│   │   ├── chatbot/             # Chat interface
│   │   │   ├── index.jsx
│   │   │   └── ...
│   │   ├── canvas/              # Flow builder canvas
│   │   │   ├── Canvas.jsx
│   │   │   ├── NodeSelector.jsx
│   │   │   ├── NodeInputs.jsx
│   │   │   └── ...
│   │   ├── agent/               # Agent builder
│   │   │   └── ...
│   │   ├── settings/            # Settings pages
│   │   │   ├── index.jsx
│   │   │   ├── AccountSettings.jsx
│   │   │   ├── ApiKeySettings.jsx
│   │   │   ├── DatabaseSettings.jsx
│   │   │   └── ...
│   │   ├── assistant/           # Assistant pages
│   │   ├── api-reference/       # API reference
│   │   ├── marketplace/         # Marketplace
│   │   ├── evaluation/          # Evaluation pages
│   │   ├── documentstore/       # Document store pages
│   │   ├── variable/            # Variable pages
│   │   └── chatinput/           # Chat input pages
│   ├── layout/                  # Layout components
│   │   └── MainLayout/          # Main layout wrapper
│   │       ├── index.jsx
│   │       ├── Sidebar/         # Sidebar navigation
│   │       ├── HeaderBar/       # Header bar
│   │       └── ...
│   ├── store/                   # Redux store
│   │   ├── reducers/            # Redux reducers
│   │   │   ├── canvasReducer.js
│   │   │   ├── authSlice.js
│   │   │   ├── notifierReducer.js
│   │   │   ├── customizationReducer.js
│   │   │   └── dialogReducer.js
│   │   ├── context/             # React contexts
│   │   │   ├── ReactFlowContext.jsx
│   │   │   ├── ErrorContext.jsx
│   │   │   ├── ConfigContext.jsx
│   │   │   └── ConfirmContext.jsx
│   │   ├── index.jsx            # Store configuration
│   │   ├── reducer.jsx          # Root reducer
│   │   └── constant.js          # Constants
│   ├── routes/                  # Route definitions
│   │   ├── index.jsx            # Route config
│   │   ├── MainRoutes.jsx       # Main routes
│   │   ├── CanvasRoutes.jsx     # Canvas routes
│   │   ├── ChatbotRoutes.jsx    # Chatbot routes
│   │   ├── ExecutionRoutes.jsx  # Execution routes
│   │   ├── AuthRoutes.jsx       # Auth routes
│   │   ├── RequireAuth.jsx      # Auth wrapper
│   │   └── DefaultRedirect.jsx  # Default redirect
│   ├── hooks/                   # Custom React hooks
│   │   ├── useAuth.jsx          # Authentication hook
│   │   ├── useConfirm.jsx       # Confirmation dialog hook
│   │   ├── useSearchShortcut.jsx
│   │   ├── useScriptRef.jsx
│   │   └── useApi.jsx           # API hook
│   ├── utils/                   # Utility functions
│   │   ├── validation.js       # Validation functions
│   │   ├── customMention.js    # Custom mention
│   │   ├── useNotifier.js      # Notifier utility
│   │   ├── usePrompt.js        # Prompt utility
│   │   ├── authUtils.js        # Auth utilities
│   │   ├── genericHelper.js    # Generic helpers
│   │   ├── exportImport.js    # Export/Import utilities
│   │   └── errorHandler.js    # Error handler
│   ├── themes/                  # Material-UI themes
│   │   ├── index.js            # Theme configuration
│   │   ├── palette.js          # Color palette
│   │   ├── typography.js       # Typography
│   │   └── compStyleOverride.js
│   ├── menu-items/              # Sidebar menu items
│   │   ├── dashboard.js        # Dashboard menu
│   │   ├── settings.js         # Settings menu
│   │   ├── agentsettings.js    # Agent settings menu
│   │   ├── customassistant.js  # Custom assistant menu
│   │   └── index.js
│   ├── assets/                  # Static assets
│   ├── App.jsx                  # Root component
│   ├── index.jsx                # Entry point
│   ├── config.js                # App configuration
│   ├── ErrorBoundary.jsx        # Error boundary
│   └── serviceWorker.js         # Service worker
├── public/                      # Static files
│   ├── favicon.ico
│   ├── manifest.json
│   └── ...
├── .env.example                 # Environment variables example
├── .env                         # Environment variables (gitignored)
├── package.json                 # Package config
├── vite.config.js               # Vite config
└── build/                       # Build output (gitignored)
```

---

## Cấu trúc Components Package

```
packages/components/
├── src/                         # Source code
│   ├── nodes/                   # Custom nodes
│   │   ├── llms/                # Language Models
│   │   │   ├── OpenAI/
│   │   │   ├── Anthropic/
│   │   │   ├── Ollama/
│   │   │   ├── Cohere/
│   │   │   ├── HuggingFaceInference/
│   │   │   ├── Google/
│   │   │   ├── AzureOpenAI/
│   │   │   ├── AWSBedrock/
│   │   │   ├── SambaNova/
│   │   │   ├── IBMWatsonx/
│   │   │   ├── Fireworks/
│   │   │   ├── Groq/
│   │   │   ├── MistralAI/
│   │   │   ├── xAI/
│   │   │   └── ...
│   │   ├── chatmodels/          # Chat Models
│   │   │   ├── OpenAI/
│   │   │   ├── Anthropic/
│   │   │   ├── Google/
│   │   │   └── ...
│   │   ├── embeddings/          # Embedding models
│   │   │   ├── OpenAIEmbeddings/
│   │   │   ├── CohereEmbeddings/
│   │   │   ├── HuggingFaceEmbeddings/
│   │   │   ├── GoogleEmbeddings/
│   │   │   └── ...
│   │   ├── vectorstores/        # Vector databases
│   │   │   ├── Pinecone/
│   │   │   ├── Qdrant/
│   │   │   ├── Weaviate/
│   │   │   ├── Chroma/
│   │   │   ├── Elasticsearch/
│   │   │   ├── Milvus/
│   │   │   ├── MongoDBAtlas/
│   │   │   ├── Redis/
│   │   │   ├── Supabase/
│   │   │   ├── Upstash/
│   │   │   └── ...
│   │   ├── documentloaders/     # Document loaders
│   │   │   ├── PDFLoader/
│   │   │   ├── TextLoader/
│   │   │   ├── CSVLoader/
│   │   │   ├── JSONLoader/
│   │   │   ├── WebLoader/
│   │   │   ├── NotionLoader/
│   │   │   ├── GitHubLoader/
│   │   │   └── ...
│   │   ├── textsplitters/       # Text splitters
│   │   │   ├── CharacterTextSplitter/
│   │   │   ├── RecursiveCharacterTextSplitter/
│   │   │   └── ...
│   │   ├── prompts/             # Prompt templates
│   │   │   ├── PromptTemplate/
│   │   │   ├── ChatPromptTemplate/
│   │   │   ├── FewShotPromptTemplate/
│   │   │   └── ...
│   │   ├── chains/              # Chains
│   │   │   ├── SequentialChain/
│   │   │   ├── SimpleSequentialChain/
│   │   │   ├── RetrievalQAChain/
│   │   │   ├── ConversationChain/
│   │   │   ├── LLMChain/
│   │   │   └── ...
│   │   ├── tools/               # Tools
│   │   │   ├── GoogleSearch/
│   │   │   ├── SerpAPI/
│   │   │   ├── Calculator/
│   │   │   ├── Requests/
│   │   │   ├── PythonREPL/
│   │   │   ├── Shell/
│   │   │   ├── OpenAPI/
│   │   │   ├── Zapier/
│   │   │   └── ...
│   │   ├── memory/              # Memory types
│   │   │   ├── BufferMemory/
│   │   │   ├── ConversationBufferMemory/
│   │   │   ├── ConversationSummaryMemory/
│   │   │   ├── RedisChatMessageHistory/
│   │   │   └── ...
│   │   ├── retrievers/          # Retrievers
│   │   │   ├── VectorStoreRetriever/
│   │   │   ├── MultiQueryRetriever/
│   │   │   └── ...
│   │   ├── outputparsers/       # Output parsers
│   │   │   ├── StructuredOutputParser/
│   │   │   ├── JSONOutputParser/
│   │   │   └── ...
│   │   ├── agents/              # Agents
│   │   │   ├── ZeroShotAgent/
│   │   │   ├── ReActAgent/
│   │   │   ├── ConversationalAgent/
│   │   │   └── ...
│   │   ├── sequentialagents/     # Sequential agents
│   │   │   └── ...
│   │   ├── multiagents/         # Multi agents
│   │   │   └── ...
│   │   ├── agentflow/           # AgentFlow
│   │   │   └── ...
│   │   ├── engine/              # Engine components
│   │   │   ├── Tool/
│   │   │   ├── ToolNode/
│   │   │   └── ...
│   │   ├── cache/               # Cache
│   │   │   ├── RedisCache/
│   │   │   └── InMemoryCache/
│   │   ├── speechtotext/        # Speech-to-text
│   │   │   ├── OpenAIWhisper/
│   │   │   ├── AzureSpeech/
│   │   │   └── ...
│   │   ├── moderation/          # Moderation
│   │   │   └── ...
│   │   ├── recordmanager/       # Record manager
│   │   │   └── ...
│   │   ├── responsesynthesizer/ # Response synthesizer
│   │   │   └── ...
│   │   ├── analytic/            # Analytics
│   │   │   └── ...
│   │   ├── utilities/           # Utility nodes
│   │   │   ├── JsonAgentExecutor/
│   │   │   ├── ChatOutput/
│   │   │   ├── TextSplitter/
│   │   │   └── ...
│   │   └── graphs/              # Graphs
│   │       └── ...
│   ├── Interface.ts              # TypeScript interfaces
│   ├── index.ts                  # Main export
│   ├── validator.ts             # Validator functions
│   ├── handler.ts                # Handler functions
│   └── utils/                   # Utility functions
├── nodes/                       # Legacy nodes (deprecated)
├── src/
│   ├── __tests__/              # Tests
│   │   ├── validator.test.ts
│   │   └── handler.test.ts
├── package.json                # Package config
├── tsconfig.json               # TypeScript config
├── jest.config.js              # Jest config
└── dist/                       # Build output (gitignored)
```

---

## Cấu trúc Root

```
Flowise/
├── packages/                   # Main packages (xem ở trên)
├── docker/                      # Docker configs
│   ├── docker-compose.yml      # Docker Compose config
│   └── Dockerfile             # Docker image build
├── metrics/                    # Monitoring configs
│   ├── docker-compose-metrics.yml
│   └── grafana/               # Grafana dashboards
├── docs/                       # Additional docs
├── ai-docs/                   # 📚 Internal documentation
│   ├── README.md
│   ├── KIEN-TRUC.md
│   ├── CHAY-BACKEND.md
│   ├── CHAY-FRONTEND.md
│   ├── CAU-TRUC-THU-MUC.md
│   └── ...
├── AGENTS.md                   # Agentic AI instructions
├── README.md                   # Project README
├── CONTRIBUTING.md             # Contributing guide
├── LICENSE.md                  # License
├── SECURITY.md                 # Security policy
├── CODE_OF_CONDUCT.md          # Code of conduct
├── .github/                    # GitHub configs
│   ├── workflows/             # GitHub Actions workflows
│   ├── ISSUE_TEMPLATE/        # Issue templates
│   └── PULL_REQUEST_TEMPLATE.md
├── .husky/                     # Git hooks
├── .cursor/                    # Cursor AI configs (optional)
├── .gitignore                  # Git ignore rules
├── .eslintrc.js                # ESLint config
├── .npmrc                      # npm config
├── .dockerignore               # Docker ignore rules
├── package.json                # Root package.json
├── pnpm-workspace.yaml         # pnpm workspace config
├── turbo.json                  # Turbo build system config
├── pnpm-lock.yaml              # pnpm lockfile
└── artillery-load-test.yml     # Load testing config
```

---

## Các file quan trọng

### Root level

| File                  | Mục đích                     |
| --------------------- | ---------------------------- |
| `package.json`        | Root package config, scripts |
| `pnpm-workspace.yaml` | pnpm workspace definition    |
| `turbo.json`          | Turbo build system config    |
| `.eslintrc.js`        | ESLint rules                 |
| `.gitignore`          | Git ignore patterns          |
| `README.md`           | Project README               |

### Server package

| File                | Mục đích                   |
| ------------------- | -------------------------- |
| `src/index.ts`      | Main entry point           |
| `src/Interface.ts`  | Main TypeScript interfaces |
| `src/AppConfig.ts`  | App configuration          |
| `src/DataSource.ts` | Data source config         |
| `src/NodesPool.ts`  | Nodes pool management      |
| `package.json`      | Server package config      |

### UI package

| File             | Mục đích             |
| ---------------- | -------------------- |
| `src/index.jsx`  | Main entry point     |
| `src/App.jsx`    | Root React component |
| `src/config.js`  | App configuration    |
| `package.json`   | UI package config    |
| `vite.config.js` | Vite configuration   |

### Components package

| File               | Mục đích                  |
| ------------------ | ------------------------- |
| `src/Interface.ts` | TypeScript interfaces     |
| `src/index.ts`     | Main export point         |
| `src/validator.ts` | Validation functions      |
| `package.json`     | Components package config |

---

## Next Steps

- [CHAY-BACKEND.md](./CHAY-BACKEND.md) - Hướng dẫn chạy backend
- [CHAY-FRONTEND.md](./CHAY-FRONTEND.md) - Hướng dẫn chạy frontend
- [BACKEND-DEEP-DIVE.md](./BACKEND-DEEP-DIVE.md) - Deep dive backend
- [FRONTEND-DEEP-DIVE.md](./FRONTEND-DEEP-DIVE.md) - Deep dive frontend

---

_Bài viết cập nhật lần cuối: 2025-01-22_
