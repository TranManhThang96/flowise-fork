# Tài liệu kỹ thuật Flowise

Thư mục `docs/` chứa tài liệu kỹ thuật dành cho team phát triển khi fork và mở rộng dự án Flowise.

## Mục lục

| Tài liệu | Nội dung |
|----------|----------|
| [01-tong-quan-du-an.md](./01-tong-quan-du-an.md) | **Tổng quan dự án:** Công nghệ, cấu trúc monorepo, packages, lệnh chính, luồng chạy, file cấu hình |
| [02-kien-truc-phan-mem.md](./02-kien-truc-phan-mem.md) | **Kiến trúc phần mềm:** Sơ đồ tổng quan, phân tầng Backend (Express, routes, DB, queue, nodes), phân tầng Frontend (React, API, state, canvas), flowise-components, luồng dữ liệu |
| [03-backend-implementation.md](./03-backend-implementation.md) | **Backend – Implementation chi tiết:** Cấu trúc server, khởi động, Route → Controller → Service, Database, NodesPool, Prediction (buildChatflow/buildAgentflow), Queue, Auth/RBAC, utils, env, cách thêm route mới |
| [04-frontend-implementation.md](./04-frontend-implementation.md) | **Frontend – Implementation chi tiết:** Cấu trúc UI, entry & bootstrap, routing (Main, Canvas, Auth, Chatbot, Execution), API (client, useApi, các module api/*), Redux & Context, layout, views, Canvas & ReactFlow, Vite/build, cách thêm view/route/API |
| [05-pnpm-workspaces-turbo.md](./05-pnpm-workspaces-turbo.md) | **pnpm Workspaces + Turbo:** pnpm-workspace.yaml, packages, workspace:^, .npmrc, overrides, onlyBuiltDependencies, --filter; turbo.json (build, test, dev), thứ tự build, scripts từng package, thêm package mới |

## Đọc theo vai trò

- **Tech lead / Kiến trúc:** Bắt đầu từ [01-tong-quan-du-an.md](./01-tong-quan-du-an.md), [02-kien-truc-phan-mem.md](./02-kien-truc-phan-mem.md) và [05-pnpm-workspaces-turbo.md](./05-pnpm-workspaces-turbo.md).
- **Backend developer:** [02-kien-truc-phan-mem.md](./02-kien-truc-phan-mem.md) (phần Backend), [03-backend-implementation.md](./03-backend-implementation.md), [05-pnpm-workspaces-turbo.md](./05-pnpm-workspaces-turbo.md).
- **Frontend developer:** [02-kien-truc-phan-mem.md](./02-kien-truc-phan-mem.md) (phần Frontend), [04-frontend-implementation.md](./04-frontend-implementation.md), [05-pnpm-workspaces-turbo.md](./05-pnpm-workspaces-turbo.md).

## Ghi chú

- Tài liệu mô tả theo codebase tại thời điểm tạo; khi cập nhật cấu trúc hoặc flow, nên cập nhật lại docs.
- `packages/components` (flowise-components) được mô tả trong [02-kien-truc-phan-mem.md](./02-kien-truc-phan-mem.md); chi tiết từng node nằm trong source `packages/components/nodes/`.
