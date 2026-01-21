# Kiến trúc phần mềm Flowise

## Sơ đồ tổng quan

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT (Browser)                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  flowise-ui (React + Vite + MUI + Redux + ReactFlow)                 │   │
│  │  - Canvas (Chatflow / Agentflow)   - Credentials   - Settings        │   │
│  │  - Chatbot / Embed   - Evaluations - Datasets      - API Keys        │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
                                        │
                          HTTP/HTTPS, /api/v1/*, x-request-from: internal
                                        │
┌─────────────────────────────────────────────────────────────────────────────┐
│                         flowise (Express Server)                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ CORS, XSS,   │  │ JWT/Cookie   │  │ API Key /    │  │ Routes       │    │
│  │ trust proxy  │  │ SSO (Auth0,  │  │ Whitelist    │  │ /api/v1/*    │    │
│  │ body limit   │  │ Google, ...) │  │ RBAC         │  │              │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │ Controllers → Services → Repositories / TypeORM                       │  │
│  │ buildChatflow / buildAgentflow → flowise-components (nodes)           │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ NodesPool    │  │ QueueManager │  │ SSEStreamer  │  │ RateLimiter  │    │
│  │ (components) │  │ BullMQ       │  │ (streaming)  │  │ CachePool    │    │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘    │
└─────────────────────────────────────────────────────────────────────────────┘
         │                      │                    │
         │ require('.../nodes/  │    Redis           │
         │   Xxx/Xxx.js')       │                    │
         ▼                      ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────────────────┐
│ flowise-components│  │ Redis            │  │ DB (TypeORM)                 │
│ - nodes/         │  │ - BullMQ queues  │  │ SQLite / MySQL / MariaDB /    │
│ - credentials    │  │ - Rate limit     │  │ PostgreSQL                    │
│ - LangChain,     │  │ - Session (opt)  │  │ - Entities, migrations        │
│   LlamaIndex     │  │ - Cache (opt)    │  │ - enterprise entities         │
└──────────────────┘  └──────────────────┘  └──────────────────────────────┘
```

## Phân tầng Backend (packages/server)

### 1. Entry & khởi tạo

```
bin/run (CLI)
  → commands/start.ts
      → DataSource.init()        # TypeORM, migrations
      → Server.start() (index.ts)
          → new App()
          → initDatabase()       # DB, Identity, NodesPool, Cache, Queue, SSE, Telemetry, RateLimit
          → config()             # middleware, routes, static UI
          → http.createServer(app).listen(PORT)
```

### 2. Middleware (thứ tự điển hình)

1. `express.json`, `express.urlencoded` (limit: `FLOWISE_FILE_SIZE_LIMIT` hoặc 50mb)
2. `trust proxy`
3. `cors(getCorsOptions())`
4. `cookieParser`
5. `frame-ancestors` (CSP, nếu `ALLOWED_IFRAME_ORIGINS` ≠ `*`)
6. `expressRequestLogger`, `sanitizeMiddleware` (XSS)
7. `Access-Control-Allow-Credentials: true`
8. `initializeJwtCookieMiddleware` (passport, JWT, cookie)
9. **Auth cho /api/v1:**
   - path không chứa `/api/v1` → next
   - path ` /api/v1` nhưng không đúng chữ hoa/thường → 401
   - whitelist → next
   - `x-request-from: internal` → `verifyToken` (JWT)
   - API Key blacklist → 401
   - `validateAPIKey` → gán `req.user` (workspace, org, features) → next
10. SSO (Auth0, Google, GitHub, OIDC, …) – `identityManager.initializeSSO`
11. Metrics: Prometheus hoặc OpenTelemetry (nếu `ENABLE_METRICS=true`)
12. `app.use('/api/v1', flowiseApiV1Router)`
13. Static UI: `express.static(flowise-ui/build)` + fallback `index.html`
14. `errorHandlerMiddleware`

### 3. Routes (/api/v1)

| Prefix | Mô tả ngắn |
|--------|------------|
| `/ping` | Health |
| `/apikey` | API keys |
| `/assistants` | OpenAI Assistants |
| `/attachments` | File đính kèm chat |
| `/chatflows` | CRUD Chatflow |
| `/chatflows-streaming`, `/chatflows-uploads` | Metadata streaming/upload |
| `/chatmessage` | Lịch sử chat |
| `/components-credentials`, `/components-credentials-icon` | Credentials của components |
| `/credentials` | Credentials chung |
| `/datasets` | Datasets (feature-flag) |
| `/document-store` | Document store |
| `/evaluations`, `/evaluators` | Đánh giá (feature-flag) |
| `/export-import` | Export/Import flow |
| `/feedback` | Feedback tin nhắn |
| `/fetch-links` | Fetch link |
| `/flow-config` | Cấu hình flow |
| `/internal-chatmessage`, `/internal-prediction` | Nội bộ |
| `/get-upload-file` | Lấy file upload |
| `/leads` | Leads |
| `/load-prompt` | Load prompt |
| `/marketplaces` | Marketplace (chatflows, tools, agentflows) |
| `/node-config`, `/node-custom-function`, `/node-load-method`, `/node-icon` | Node config |
| `/nodes` | Danh sách nodes |
| `/oauth2-credential` | OAuth2 credential |
| `/openai-assistants*` | Assistants, files, vector store |
| `/openai-realtime` | Realtime API |
| `/prediction` | Chạy prediction (chat) |
| `/prompts-list` | Danh sách prompts |
| `/public-chatbotConfig`, `/public-chatflows`, `/public-executions` | Public |
| `/stats` | Thống kê |
| `/tools` | Tools |
| `/variables` | Biến môi trường |
| `/vector` | Vector store |
| `/verify` | Verify |
| `/version` | Phiên bản |
| `/upsert-history` | Lịch sử upsert |
| `/settings` | Cài đặt |
| `/pricing` | Pricing |
| `/nvidia-nim` | NVIDIA NIM |
| `/executions` | Executions |
| `/validation` | Validation |
| `/agentflowv2-generator` | Sinh Agentflow |
| `/text-to-speech` | TTS |
| `/auth`, `/audit`, `/user`, `/organization`, `/role`, `/organizationuser`, `/workspace`, `/workspaceuser`, `/account`, `/loginmethod` | Enterprise (SSO, RBAC, org, workspace) |
| `/logs`, `/files` | Logs, Files (feature-flag) |

### 4. Chuẩn xử lý: Route → Controller → Service → DB/Components

- **Route:** `routes/<domain>/index.ts` – định nghĩa `express.Router()`, middleware RBAC (`checkAnyPermission`), map HTTP → controller.
- **Controller:** `controllers/<domain>/index.ts` – parse `req`/`res`, gọi service, trả JSON hoặc `next(error)`.
- **Service:** `services/<domain>/index.ts` – logic nghiệp vụ, gọi TypeORM repository, `NodesPool`, `buildChatflow`/`buildAgentflow`, queue, v.v.

### 5. Database (TypeORM)

- **DataSource:** `DataSource.ts` – cấu hình theo `DATABASE_TYPE` (sqlite|mysql|mariadb|postgres), migrations tương ứng.
- **Entities:** `database/entities/` + `enterprise/database/entities/` (User, Organization, Workspace, Role, ApiKey, ChatFlow, ChatMessage, Credential, Tool, Variable, DocumentStore, …).
- **Migrations:** `database/migrations/{sqlite,mysql,mariadb,postgres}/*.ts`.

### 6. Flow thực thi Chatflow / Agentflow

- **buildChatflow** (`utils/buildChatflow.ts`): đồ thị LangChain từ `flowData` + `NodesPool.componentNodes`.
- **buildAgentflow** (`utils/buildAgentflow.ts`), **buildAgentGraph** (`utils/buildAgentGraph.ts`): đồ thị agent (LangGraph/Agentflow) từ `flowise-components`.
- **Prediction:** controller `predictions` nhận input, gọi service → build graph → `graph.invoke()` hoặc stream; có thể đẩy vào **BullMQ** nếu `MODE=queue`.

### 7. Queue (MODE=queue)

- **QueueManager:** khởi tạo BullMQ queues (prediction, upsert, …), Bull Board (`/admin/queues`).
- **RedisEventSubscriber:** subscribe Redis, push event lên **SSEStreamer** cho client.
- **Worker:** `commands/worker.ts` – xử lý job từ queue.

### 8. Các module hỗ trợ

- **NodesPool:** load tất cả `*.js` trong `flowise-components/dist/nodes`, lọc `DISABLED_NODES`, `showCommunityNodes` → `componentNodes`, `componentCredentials`.
- **AbortControllerPool:** hủy chạy flow.
- **CachePool:** cache (memory/redis).
- **UsageCacheManager:** usage/quota.
- **RateLimiterManager:** rate limit theo chatflow hoặc global, backend Redis hoặc memory.
- **IdentityManager:** license, SSO, feature flags.
- **SSEStreamer:** server-sent events cho streaming.
- **Telemetry:** PostHog (tùy cấu hình).

---

## Phân tầng Frontend (packages/ui)

### 1. Entry

```
index.jsx
  → <StrictMode>
      <Provider store={store}>
        <ConfirmContextProvider>
          <ErrorBoundary>
            <BrowserRouter basename={config.basename}>
              <App />
            </BrowserRouter>
          </ErrorBoundary>
        </ConfirmContextProvider>
      </Provider>
```

### 2. App & Routing

- **App.jsx:** `ThemeProvider` (MUI) + `NavigationScroll` + `Routes`.
- **Routes (useRoutes):** `MainRoutes`, `AuthRoutes`, `CanvasRoutes`, `ChatbotRoutes`, `ExecutionRoutes`; `config.basename`, `defaultPath: '/chatflows'`.

### 3. Cấu trúc thư mục UI

```
src/
├── api/           # Gọi REST: client.js (axios /api/v1, x-request-from: internal, withCredentials)
│                  # Các file: auth, chatflows, chatmessage, credentials, nodes, prediction, ...
├── assets/        # images, scss
├── hooks/         # useApi, useAuth, useConfirm, useScriptRef, useSearchShortcut
├── layout/        # AuthLayout, MainLayout, MinimalLayout, NavigationScroll
├── menu-items/    # Cấu hình menu sidebar
├── routes/        # AuthRoutes, MainRoutes, CanvasRoutes, ChatbotRoutes, ExecutionRoutes, RequireAuth
├── store/         # Redux: actions, constant, reducer, reducers/*, context (Config, Confirm, Error, ReactFlow)
├── themes/        # MUI theme
├── ui-component/  # Component UI dùng chung
├── utils/         # Tiện ích
├── views/         # Trang: Chatflows, Agentflows, Credentials, Settings, Evaluations, ...
├── App.jsx
├── config.js
├── index.jsx
└── serviceWorker.js
```

### 4. Giao tiếp với Backend

- **baseURL:** `import.meta.env.VITE_API_BASE_URL || window.location.origin`.
- **api client:** `api/client.js` – `axios.create({ baseURL: baseURL + '/api/v1', headers: { 'x-request-from': 'internal' }, withCredentials: true })`.
- **Interceptor:** 401 + `TOKEN_EXPIRED` + `retry` → `POST /api/v1/auth/refreshToken` → retry request; nếu không, clear localStorage và `AuthUtils.removeCurrentUser()`.
- **Các module api/*:** wrap `client.get/post/put/delete` cho từng resource (chatflows, credentials, nodes, prediction, …).

### 5. State

- **Redux:** `customization`, `auth` (authSlice), `canvas` (canvasReducer), `dialog`, `notifier`.
- **Context:** Config, Confirm, Error, ReactFlow (trạng thái canvas).
- **constant.js:** `baseURL`, `uiBaseURL`, `ErrorMessage`, `FLOWISE_CREDENTIAL_ID`, `REDACTED_CREDENTIAL_VALUE`, v.v.

### 6. Canvas (Chatflow / Agentflow)

- **ReactFlow:** nodes, edges, layout.
- **Views:** màn hình canvas kéo thả, cấu hình node, chạy thử; tích hợp `flowise-embed`, `flowise-embed-react` cho chatbot nhúng.

---

## Phân tầng flowise-components

### 1. Vai trò

- Cung cấp **nodes** (LLM, Embedding, VectorStore, Tool, Chain, Agent, Document Loader, …) và **credentials**.
- Server **không** import trực tiếp từng node; **NodesPool** quét `dist/nodes` và `require()` từng file.

### 2. Cấu trúc nodes

```
nodes/
├── agentflow/        # Agent flow: Agent, Iteration, Start, End, ...
├── agents/           # Các loại agent
├── analytic/         # Phân tích (có thể bị ẩn ở UI)
├── cache/
├── chains/
├── chatmodels/
├── documentloaders/
├── embeddings/
├── engine/
├── graphs/
├── llms/
├── memory/
├── moderation/
├── multiagents/
├── outputparsers/
├── prompts/
├── recordmanager/
├── responsesynthesizer/
├── retrievers/
├── sequentialagents/ # Start, Agent, Condition, Loop, End, ExecuteFlow, ...
├── speechtotext/
├── textsplitters/
├── tools/
├── utilities/
└── vectorstores/
```

Mỗi node: class kế thừa interface chung, có `name`, `category`, `credential`, `icon`, `inputs`/`outputs`, v.v. Gulp/build copy và biên dịch xuống `dist/nodes`.

### 3. Phụ thuộc

- LangChain, LangGraph, LlamaIndex.
- Các SDK: OpenAI, Anthropic, AWS, Google, Pinecone, Chroma, Qdrant, Weaviate, Elasticsearch, v.v.

---

## Luồng dữ liệu điển hình

### Tạo và chạy Chatflow

1. User tạo/sửa flow trên Canvas (ReactFlow) → `views/` gọi `api/chatflows.js` (create/update).
2. Backend: `routes/chatflows` → `controllers/chatflows` → `services/chatflows` (TypeORM CRUD ChatFlow).
3. User bấm Run/Chat: `api/prediction.js` → `POST /api/v1/prediction` (hoặc streaming).
4. Backend: `controllers/predictions` → service → `buildChatflow(flowData, nodesPool)` → `graph.invoke()` hoặc stream qua SSE.
5. `flowise-components` thực thi từng node (LLM, retriever, …); có thể dùng queue nếu `MODE=queue`.

### Xác thực

- **UI:** login → `auth` api → JWT lưu cookie (và có thể memory). Mọi request: `withCredentials: true`, `x-request-from: internal` → backend `verifyToken`.
- **API bên ngoài:** API Key trong header/query → `validateAPIKey` → `req.user` từ workspace/org.

---

## Tài liệu chi tiết

- [03-backend-implementation.md](./03-backend-implementation.md)
- [04-frontend-implementation.md](./04-frontend-implementation.md)
