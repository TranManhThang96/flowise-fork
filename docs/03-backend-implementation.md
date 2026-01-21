# Backend Implementation (packages/server)

## Tổng quan

Backend là ứng dụng **Express** viết bằng **TypeScript**, dùng **OCLIF** làm CLI (`bin/run`). Chịu trách nhiệm: REST API `/api/v1`, xác thực, DB (TypeORM), load và thực thi nodes từ **flowise-components**, queue (BullMQ khi `MODE=queue`), streaming (SSE), phục vụ static UI.

---

## 1. Cấu trúc thư mục

```
packages/server/
├── bin/
│   ├── run              # CLI entry (flowise)
│   ├── run.cmd          # Windows
│   └── dev, dev.cmd     # Dev
├── src/
│   ├── index.ts         # App class, start(), getInstance()
│   ├── DataSource.ts    # TypeORM DataSource (sqlite/mysql/mariadb/postgres)
│   ├── AbortControllerPool.ts
│   ├── AppConfig.ts
│   ├── CachePool.ts
│   ├── IdentityManager.ts
│   ├── Interface.ts     # ChatflowType, MODE, Platform, ...
│   ├── Interface.DocumentStore.ts
│   ├── Interface.Evaluation.ts
│   ├── Interface.Metrics.ts
│   ├── NodesPool.ts     # Load flowise-components nodes & credentials
│   ├── UsageCacheManager.ts
│   ├── StripeManager.ts
│   ├── commands/        # OCLIF: base, start, user, worker
│   ├── controllers/     # 44+ controller (chatflows, predictions, credentials, ...)
│   ├── database/
│   │   ├── entities/    # ChatFlow, ChatMessage, Credential, ...
│   │   ├── migrations/  # sqlite, mysql, mariadb, postgres
│   │   └── ...
│   ├── enterprise/      # SSO, RBAC, org, workspace, user, audit, emails
│   ├── errors/          # InternalFlowiseError, utils
│   ├── metrics/         # Prometheus, OpenTelemetry
│   ├── middlewares/     # error handler
│   ├── queue/           # BaseQueue, PredictionQueue, UpsertQueue, QueueManager, RedisEvent*
│   ├── routes/          # 50+ router (chatflows, predictions, ...)
│   ├── services/        # 42+ service
│   └── utils/           # buildChatflow, buildAgentflow, logger, rateLimit, ...
├── marketplaces/        # JSON: chatflows, agentflows, tools
├── cypress/             # E2E
├── test/
├── gulpfile.ts          # Copy enterprise/emails/*.hbs → dist
├── nodemon.json         # dev: watch src, exec pnpm start
├── tsconfig.json
└── package.json
```

---

## 2. Khởi động

### 2.1 Chuỗi khởi động

```
bin/run start
  → commands/start.ts  (BaseCommand)
      → DataSource.init()
      → Server.start()  (import từ src/index.ts)
```

### 2.2 DataSource.init() (DataSource.ts)

- Đọc `DATABASE_TYPE` (mặc định sqlite).
- **SQLite:** `DATABASE_PATH` hoặc `~/.flowise` → `database.sqlite`.
- **MySQL/MariaDB/Postgres:** `DATABASE_HOST`, `PORT`, `USER`, `PASSWORD`, `NAME`, `DATABASE_SSL*`.
- Tạo `DataSource` với `entities`, `migrations` tương ứng; **không** gọi `initialize()` ở đây – `getDataSource()` trả instance, `initialize()` chạy trong `App.initDatabase()`.

### 2.3 App.initDatabase() (index.ts)

Thực hiện lần lượt:

1. **AppDataSource.initialize()** – kết nối DB.
2. **runMigrations({ transaction: 'each' })**.
3. **IdentityManager.getInstance()** – license, feature, SSO config.
4. **NodesPool** – `initialize()` → quét `flowise-components/dist/nodes`, `require()` từng `*.js`, lọc `DISABLED_NODES`, `showCommunityNodes` → `componentNodes`, `componentCredentials`.
5. **AbortControllerPool**.
6. **getEncryptionKey()** – encrypt credentials.
7. **RateLimiterManager.initializeRateLimiters** – từ danh sách ChatFlow (và env).
8. **CachePool**.
9. **UsageCacheManager.getInstance()**.
10. **Telemetry** (PostHog nếu bật).
11. **SSEStreamer**.
12. Nếu **MODE=queue**: **QueueManager.setupAllQueues** (BullMQ, Bull Board `/admin/queues`), **RedisEventSubscriber.connect()**.

### 2.4 App.config() (index.ts)

- `express.json`, `urlencoded` (limit `FLOWISE_FILE_SIZE_LIMIT` || `50mb`).
- `trust proxy` từ `TRUST_PROXY`.
- `cors(getCorsOptions())`, `cookieParser`, CSP `frame-ancestors`, `sanitizeMiddleware`, `Access-Control-Allow-Credentials`.
- **initializeJwtCookieMiddleware** (passport, JWT, cookie).
- Middleware **auth cho /api/v1**:
  - Path không có `/api/v1` → `next`.
  - Có `/api/v1` nhưng viết hoa/thường sai → 401.
  - **WHITELIST_URLS** (trừ DENYLIST) → `next`.
  - Header `x-request-from: internal` → `verifyToken` (JWT).
  - Còn lại: kiểm tra license (nếu không open-source), **validateAPIKey**; gán `req.user` (workspace, org, features) từ ApiKey/Workspace/Organization.
- **identityManager.initializeSSO** (Auth0, Google, GitHub, OIDC, …).
- Metrics: `ENABLE_METRICS=true` → Prometheus hoặc OpenTelemetry.
- **app.use('/api/v1', flowiseApiV1Router)**.
- Route `/api/v1/ip` (debug proxy).
- Nếu queue + Bull Board: `/admin/queues` + rate limit + `verifyTokenForBullMQDashboard`.
- **express.static(flowise-ui/build)**; fallback `index.html`.
- **errorHandlerMiddleware**.

---

## 3. Route → Controller → Service

### 3.1 Quy ước

- **Route:** `routes/<tên>/index.ts` – `express.Router()`, `checkAnyPermission('...')` (RBAC), map HTTP method + path → controller hàm.
- **Controller:** `controllers/<tên>/index.ts` – nhận `(req, res, next)`, parse `params/query/body`, gọi **service**, `res.json()` hoặc `next(error)`.
- **Service:** `services/<tên>/index.ts` – logic nghiệp vụ, TypeORM `getRepository(Entity)`, `getRunningExpressApp().nodesPool`, `utilBuildChatflow`, queue, v.v.

### 3.2 Ví dụ: Chatflows

**routes/chatflows/index.ts**

- `POST /` → `chatflowsController.saveChatflow` (permission: chatflows:create|update, agentflows:create|update).
- `GET /` → `chatflowsController.getAllChatflows`.
- `GET /`, `GET /:id` → `chatflowsController.getChatflowById`.
- `GET /apikey`, `GET /apikey/:apikey` → `chatflowsController.getChatflowByApiKey`.
- `PUT /`, `PUT /:id` → `chatflowsController.updateChatflow`.
- `DELETE /`, `DELETE /:id` → `chatflowsController.deleteChatflow`.
- `GET /has-changed/:id/:lastUpdatedDateTime` → `chatflowsController.checkIfChatflowHasChanged`.

**controllers/chatflows/index.ts**

- `saveChatflow`: `req.body`, `req.user.activeOrganizationId`, `activeWorkspaceId`, `activeOrganizationSubscriptionId` → `chatflowsService.saveChatflow`; `checkUsageLimit('flows', ...)` trước khi tạo.
- `getAllChatflows`: `req.query.type`, `req.user.activeWorkspaceId` + `getPageAndLimitParams(req)` → `chatflowsService.getAllChatflows`.
- `getChatflowById`: `req.params.id`, `req.user.activeWorkspaceId` → `chatflowsService.getChatflowById`.
- `updateChatflow`: đọc chatflow cũ, `RateLimiterManager.updateRateLimiter(updateChatFlow)`, rồi `chatflowsService.updateChatflow`.
- `deleteChatflow`: `chatflowsService.deleteChatflow(id, orgId, workspaceId)`.

**services/chatflows/index.ts**

- `getChatflowById`: `AppDataSource.getRepository(ChatFlow).findOne({ where: { id, workspaceId } })` (có thể dùng `getWorkspaceSearchOptions` cho enterprise).
- `saveChatflow`: `repository.insert` hoặc `save` (ChatFlow với `workspaceId`, `organizationId`); cập nhật `documentStore`, `updateStorageUsage`, v.v.
- `getAllChatflows`: `repository.find` với `where`, `skip`, `take`, `order`.
- `updateChatflow`: `repository.update` hoặc `save`; đồng bộ rate limiter.
- `deleteChatflow`: `repository.delete`; xóa ChatMessage, DocumentStore, cập nhật usage; `removeFolderFromStorage` (flowise-components).
- `checkIfChatflowIsValidForStreaming`: parse `flowData` → `constructGraphs`, `getEndingNodes`, `isFlowValidForStream`; trả `{ isStreaming }`.

---

## 4. Prediction (chạy Chatflow / Agentflow)

### 4.1 Controller (controllers/predictions)

- **createPrediction** (external): `req.params.id`, `req.body` (question, chatId, streaming, overrideConfig, …).
  - Lấy chatflow, kiểm tra `allowedOrigins` (chatbotConfig).
  - `chatflowsService.checkIfChatflowIsValidForStreaming(id)`.
  - Nếu **streaming**:
    - Thêm client vào `sseStreamer` với `chatId`.
    - Set header SSE, (queue mode) `redisSubscriber.subscribe(chatId)`.
    - Gọi `predictionsServices.buildChatflow(req)` → trả về đối tượng có `chatId`; `sseStreamer.streamMetadataEvent(chatId, apiResponse)`.
    - Trong `buildChatflow`, khi chạy flow, output stream gửi qua `sseStreamer` (hoặc Redis → worker → subscriber → `sseStreamer`).
  - Nếu **không streaming**: `predictionsServices.buildChatflow(req)` → `res.json(apiResponse)`.

### 4.2 Service (services/predictions)

- **buildChatflow(req)**:
  - Lấy chatflow, parse `flowData`, `chatbotConfig`, `overrideConfig`.
  - Nếu `MODE=queue`: đẩy job vào **PredictionQueue**; worker sẽ gọi `executeFlow` (từ `utils/buildChatflow`).
  - Nếu chạy trực tiếp: gọi **utilBuildChatflow** (hoặc **buildAgentflow** nếu type AGENTFLOW).

### 4.3 utils/buildChatflow & buildAgentflow

- **buildChatflow.ts**: `utilBuildChatflow` – từ `flowData` + `NodesPool.componentNodes` dựng đồ thị LangChain; có thể gọi `executeAgentFlow` (buildAgentflow) cho sub-graph agent. Xử lý stream, TTS, post-processing.
- **buildAgentflow.ts**: đồ thị agent (LangGraph/Agentflow) từ `flowise-components`; `executeAgentFlow` trả chuỗi thực thi.
- **buildAgentGraph.ts**: dựng cấu trúc graph cho agentflow.

Cả hai dùng `getRunningExpressApp().nodesPool` để lấy node class và khởi tạo instance với `flowData` và credentials đã decrypt.

---

## 5. Database

### 5.1 Entities (database/entities)

- **ChatFlow**: id, name, flowData, type (CHATFLOW/AGENTFLOW), chatbotConfig, workspaceId, organizationId, isPublic, rateLimit, ...
- **ChatMessage**, **ChatMessageFeedback**
- **Credential**, **Tool**, **Assistant**, **Variable**
- **DocumentStore**, **DocumentStoreFileChunk**
- **Dataset**, **DatasetRow**
- **Evaluation**, **EvaluationRun**, **Evaluator**
- **ApiKey**, **Lead**, **UpsertHistory**, **CustomTemplate**, **Execution**
- **Enterprise:** User, Organization, Workspace, Role, OrganizationUser, WorkspaceUser, LoginMethod, LoginSession, LoginActivity, WorkspaceShared (import trong `entities/index.ts`).

### 5.2 Migrations

- `database/migrations/{sqlite,mysql,mariadb,postgres}/*.ts`.
- Chạy qua `AppDataSource.runMigrations({ transaction: 'each' })`.

### 5.3 TypeORM DataSource

- `getDataSource()` trả singleton; `init()` chỉ gán `appDataSource`, còn `initialize()` gọi trong `App.initDatabase()`.

---

## 6. NodesPool & flowise-components

### 6.1 NodesPool.initialize()

- Đường dẫn: `getNodeModulesPackagePath('flowise-components')` → `dist/nodes`.
- `getFiles(nodesPath)` đệ quy lấy tất cả `*.js`.
- Với mỗi file: `require(file)` → nếu có `nodeModule.nodeClass`:
  - `new nodeModule.nodeClass()`.
  - Chuẩn hóa `icon` (đường dẫn tuyệt đối), lưu `credentialIconPath` nếu node có `credential`.
  - Bỏ qua category `Analytic`, `SpeechToText` (tùy chọn).
  - Ẩn “community” node nếu `!appConfig.showCommunityNodes` và node có `author`.
  - Bỏ qua nếu `name` nằm trong `DISABLED_NODES`.
- Gán `componentNodes[name] = instance`.
- **initializeCredentials()**: từ `componentNodes` thu thập `credential.credentialNames` → `componentCredentials`.

### 6.2 Dùng trong buildChatflow/buildAgentflow

- Duyệt `flowData.nodes`; với mỗi node, lấy `componentNodes[node.data.name]` (hoặc `label`), khởi tạo với `node.data`, credentials, biến môi trường, overrideConfig.
- Nối các node theo `edges` để tạo chuỗi/đồ thị.

---

## 7. Queue (MODE=queue)

### 7.1 QueueManager

- Khởi tạo các queue BullMQ: **PredictionQueue**, **UpsertQueue**, (và có thể khác).
- **Bull Board** mount tại `/admin/queues` (ExpressAdapter), bảo vệ bởi `verifyTokenForBullMQDashboard` và rate limit.

### 7.2 Worker (commands/worker.ts)

- Kết nối Redis, đăng ký worker cho từng queue.
- **PredictionQueue**: job chạy `executeFlow` (utils/buildChatflow) hoặc tương đương; kết quả/stream gửi qua **RedisEventPublisher** → **RedisEventSubscriber** → **SSEStreamer** để client nhận SSE.

### 7.3 RedisEventSubscriber / SSEStreamer

- Subscriber subscribe channel theo `chatId`; khi worker publish event → gọi `sseStreamer.stream*Event(chatId, ...)` để đẩy tới các client SSE đã đăng ký với `chatId`.

---

## 8. Xác thực & RBAC

### 8.1 JWT / Cookie (x-request-from: internal)

- **initializeJwtCookieMiddleware**: Passport JWT + cookie; strategy dùng `IdentityManager`, secret từ env.
- `verifyToken`: middleware gán `req.user` (LoggedInUser: id, permissions, features, activeOrganizationId, activeWorkspaceId, …).

### 8.2 API Key (request ngoài, không có x-request-from: internal)

- **validateAPIKey**: đọc API key từ header hoặc query → tìm ApiKey → Workspace → Organization; kiểm tra license/feature → gán `req.user` (permissions, features, activeWorkspaceId, ...).

### 8.3 RBAC

- **checkAnyPermission('chatflows:create,chatflows:update,...')**: so `req.user.permissions` với danh sách permission; 403 nếu không đủ.

---

## 9. Các utils quan trọng

| File | Chức năng |
|------|-----------|
| `utils/buildChatflow.ts` | Dựng và chạy LangChain flow từ flowData |
| `utils/buildAgentflow.ts` | Dựng và chạy Agentflow (LangGraph) |
| `utils/buildAgentGraph.ts` | Dựng cấu trúc graph agent |
| `utils/constructGraphs` (trong index hoặc buildChatflow) | Đồ thị phụ thuộc nodes/edges |
| `utils/getRunningExpressApp` | Trả `App` instance (nodesPool, AppDataSource, sseStreamer, ...) |
| `utils/rateLimit` | RateLimiterManager |
| `utils/validateKey` | validateAPIKey |
| `utils/logger` | Winston |
| `utils/typeormDataSource` | Config cho CLI typeorm migration |

---

## 10. Biến môi trường (chọn lọc)

- **PORT**, **HOST**
- **DATABASE_TYPE**, **DATABASE_PATH** (sqlite) hoặc **DATABASE_HOST**, **DATABASE_PORT**, **DATABASE_USER**, **DATABASE_PASSWORD**, **DATABASE_NAME**, **DATABASE_SSL**, **DATABASE_SSL_KEY_BASE64**, **DATABASE_REJECT_UNAUTHORIZED**
- **MODE**: `queue` để bật BullMQ + worker
- **FLOWISE_FILE_SIZE_LIMIT**, **TRUST_PROXY**
- **DISABLED_NODES** (comma-separated)
- **ENABLE_METRICS**, **METRICS_PROVIDER** (prometheus | open_telemetry)
- **REDIS_*** (queue, cache, rate limit, session)
- **CORS_*****, **ALLOWED_IFRAME_ORIGINS**, **DENYLIST_URLS**
- Các biến cho **IdentityManager**, SSO (Auth0, Google, GitHub, OIDC), Stripe, encryption, v.v.

---

## 11. Thêm Route / Controller / Service mới

1. **Service:** `services/<tên>/index.ts` – hàm async, nhận tham số rõ ràng, dùng `getRunningExpressApp().AppDataSource`, `nodesPool`, ...
2. **Controller:** `controllers/<tên>/index.ts` – hàm `(req, res, next)`, gọi service, `res.json(...)` hoặc `next(error)`; dùng `InternalFlowiseError` nếu cần.
3. **Route:** `routes/<tên>/index.ts` – `express.Router()`, `checkAnyPermission` nếu cần, map method/path → controller.
4. **Đăng ký route:** trong `routes/index.ts`: `import ... from './<tên>'` và `router.use('/<prefix>', ...)`.

---

## 12. Build & chạy

- **Build:** `tsc` (tsconfig.json) + `gulp` (copy email templates) → `dist/`.
- **Dev:** `nodemon` (nodemon.json) chạy `pnpm start` khi đổi file trong `src`, `commands`.
- **Production:** từ root `pnpm start` → `packages/server/bin/run start`.

---

Tài liệu Frontend: [04-frontend-implementation.md](./04-frontend-implementation.md).
