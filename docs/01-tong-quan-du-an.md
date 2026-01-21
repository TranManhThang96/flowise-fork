# Tổng quan dự án Flowise

## Giới thiệu

Flowise là nền tảng low-code/no-code để xây dựng AI Agents và Chatflows trực quan. Dự án được fork để phát triển và tùy biến tiếp.

## Công nghệ chính

| Thành phần | Công nghệ |
|------------|-----------|
| Monorepo | pnpm workspaces + Turbo |
| Backend | Node.js, Express, TypeScript |
| Frontend | React 18, Vite, MUI, Redux, ReactFlow |
| Components/Nodes | TypeScript, LangChain, LlamaIndex |
| Database | TypeORM (SQLite, MySQL, MariaDB, PostgreSQL) |
| Queue (tùy chọn) | BullMQ, Redis |
| Build | Turbo, tsc, Gulp (server), Vite (ui) |

## Cấu trúc workspace (pnpm)

```
flowise (root)
├── packages/
│   ├── server          # flowise – Backend API
│   ├── ui              # flowise-ui – React SPA
│   ├── components      # flowise-components – Nodes, credentials, LangChain
│   └── api-documentation  # Swagger/OpenAPI docs
├── docker/
├── metrics/            # Prometheus, OpenTelemetry, Grafana
├── i18n/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
└── turbo.json
```

## Các package chính

### flowise (packages/server)

- **Mục đích:** API server, phục vụ REST, auth, DB, queue, phục vụ static UI.
- **Entry:** `bin/run` → `commands/start.ts` → `DataSource.init()` + `Server.start()` (từ `index.ts`).
- **Port mặc định:** 3000 (`PORT`).

### flowise-ui (packages/ui)

- **Mục đích:** Giao diện quản lý Chatflows, Agentflows, Credentials, Settings, v.v.
- **Stack:** React 18, Vite, MUI, Redux, ReactFlow, Formik, axios.
- **Port dev:** 8080 (`VITE_PORT`), proxy `/api` về server.

### flowise-components (packages/components)

- **Mục đích:** Thư viện nodes (chat models, embeddings, vector stores, tools, chains, agents, document loaders, v.v.) và credentials. Server load động từ `dist/nodes` qua `NodesPool`.
- **Phụ thuộc:** LangChain, LlamaIndex, nhiều LLM/vector DB (OpenAI, Anthropic, Pinecone, Chroma, v.v.).

### api-documentation

- Tự sinh Swagger/OpenAPI từ Express.

## Yêu cầu môi trường

- **Node.js:** >= 18.15.0 và < 19 **hoặc** ^20
- **pnpm:** >= 9
- **OS:** Linux, macOS, Windows (script `run-script-os` cho `start`/`start-worker`/`user`)

## Lệnh chính (root)

| Lệnh | Mô tả |
|------|-------|
| `pnpm install` | Cài toàn bộ dependencies (workspaces) |
| `pnpm build` | Build tất cả package (theo thứ tự phụ thuộc turbo) |
| `pnpm dev` | Chạy `dev` song song: server (nodemon) + ui (vite) |
| `pnpm start` | Chạy server (serve API + build UI) |
| `pnpm start-worker` | Chạy worker (khi `MODE=queue`) |
| `pnpm user` | Lệnh user (create/edit user) |
| `pnpm test` | Chạy test (turbo) |
| `pnpm clean` | Xóa output build của packages |
| `pnpm nuke` | clean + xóa `node_modules`, `.turbo` |

## Luồng chạy chính

1. **Production:** `pnpm start` → `packages/server/bin/run start` → `DataSource.init()` → `Server.start()` → Express listen, serve `/api/v1` và static UI từ `flowise-ui/build`.
2. **Development:** `pnpm dev` → server (nodemon, `pnpm start`) + ui (vite). UI gọi `/api` qua proxy tới server.
3. **Queue mode:** `MODE=queue` + Redis → server khởi tạo BullMQ, worker chạy `start-worker`.

## File cấu hình quan trọng

| File | Vai trò |
|------|---------|
| `package.json` (root) | Workspaces, scripts, turbo, pnpm overrides |
| `pnpm-workspace.yaml` | Định nghĩa `packages/*` |
| `turbo.json` | Pipeline `build`, `dev`, `test` |
| `packages/server/.env` | `PORT`, `DATABASE_*`, `MODE`, `FLOWISE_*`, v.v. |
| `packages/ui/.env` | `VITE_PORT`, `VITE_API_BASE_URL`, `VITE_UI_BASE_URL` |

## Tài liệu liên quan

- [02-kien-truc-phan-mem.md](./02-kien-truc-phan-mem.md) – Kiến trúc phần mềm
- [03-backend-implementation.md](./03-backend-implementation.md) – Chi tiết Backend
- [04-frontend-implementation.md](./04-frontend-implementation.md) – Chi tiết Frontend
- [05-pnpm-workspaces-turbo.md](./05-pnpm-workspaces-turbo.md) – pnpm Workspaces + Turbo
