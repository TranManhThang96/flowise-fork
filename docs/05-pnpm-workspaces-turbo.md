# pnpm Workspaces + Turbo

## Tổng quan

Flowise dùng **pnpm workspaces** để quản lý monorepo và **Turbo** (turbo 1.10.16) để chạy build/test/dev có cache và đúng thứ tự phụ thuộc.

---

## 1. pnpm Workspaces

### 1.1 Định nghĩa workspace

**pnpm-workspace.yaml** (ở root):

```yaml
packages:
    - 'packages/*'
```

- Chỉ **pnpm-workspace.yaml** quyết định workspace; pnpm **không** dùng `package.json` "workspaces" (trường đó có thể để tương thích npm/yarn).
- `packages/*` khớp: `packages/api-documentation`, `packages/components`, `packages/server`, `packages/ui`.

### 1.2 Packages trong workspace

| Đường dẫn | name | Mô tả |
|-----------|------|-------|
| packages/api-documentation | flowise-api | Swagger/OpenAPI docs |
| packages/components | flowise-components | Nodes, credentials, LangChain/LlamaIndex |
| packages/server | flowise | Backend Express, API, CLI |
| packages/ui | flowise-ui | React SPA (Vite, MUI, ReactFlow) |

### 1.3 Phụ thuộc giữa các package

- **flowise (server)** phụ thuộc workspace:
  - `"flowise-components": "workspace:^"`
  - `"flowise-ui": "workspace:^"`
- **flowise-components**, **flowise-ui**, **flowise-api**: không phụ thuộc package workspace nào (chỉ npm).

`workspace:^` = dùng bản trong workspace, tương đương `*` trong khoảng version đang có; khi publish sẽ được đổi thành version thật.

### 1.4 .npmrc (root)

```
auto-install-peers = true
strict-peer-dependencies = false
prefer-workspace-packages = true
link-workspace-packages = deep
hoist = true
shamefully-hoist = true
```

- **prefer-workspace-packages**: ưu tiên bản trong workspace khi có thể.
- **link-workspace-packages = deep**: link sâu (cả transitive workspace deps).
- **hoist / shamefully-hoist**: đưa dependencies lên node_modules gốc để giảm trùng lặp, dễ tương thích module native (faiss-node, sqlite3, …).

### 1.5 pnpm.overrides (root package.json)

Dùng để ghim version trên toàn monorepo, tránh lỗi bảo mật hoặc tương thích:

```json
"pnpm": {
    "overrides": {
        "axios": "1.12.0",
        "body-parser": "2.0.2",
        "braces": "3.0.3",
        "cross-spawn": "7.0.6",
        "form-data": "4.0.4",
        "glob-parent": "6.0.2",
        "http-proxy-middleware": "3.0.3",
        "json5": "2.2.3",
        "nth-check": "2.1.1",
        "path-to-regexp": "0.1.12",
        "prismjs": "1.29.0",
        "rollup": "4.45.0",
        "semver": "7.7.1",
        "set-value": "4.1.0",
        "solid-js": "1.9.7",
        "tar-fs": "3.1.0",
        "unset-value": "2.0.1",
        "webpack-dev-middleware": "7.4.2",
        "ws": "8.18.3",
        "xlsx": "https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz"
    }
}
```

`resolutions` trong root `package.json` (Yarn) không được pnpm dùng; pnpm chỉ đọc `pnpm.overrides`.

### 1.6 pnpm.onlyBuiltDependencies

```json
"pnpm": {
    "onlyBuiltDependencies": ["faiss-node", "sqlite3"]
}
```

- Chỉ **faiss-node** và **sqlite3** được build (install scripts) khi `pnpm install`; package khác có `install`/`postinstall` sẽ bỏ qua (trừ khi tự gọi).
- Giúp `pnpm install` nhanh hơn, tránh build không cần thiết.

### 1.7 pnpm --filter (root scripts)

- **clean:**  
  `pnpm --filter "./packages/**" clean`  
  → Chạy script `clean` trong mọi package con của `packages/`.

- **nuke:**  
  `pnpm --filter "./packages/**" nuke && rimraf node_modules .turbo`  
  → Chạy `nuke` trong từng package rồi xóa `node_modules` và `.turbo` ở root.

Cú pháp thêm: `pnpm --filter flowise build`, `pnpm --filter flowise-ui dev`, `pnpm --filter "./packages/server" ...`.

---

## 2. Turbo

### 2.1 turbo.json

```json
{
    "$schema": "https://turbo.build/schema.json",
    "pipeline": {
        "build": {
            "dependsOn": ["^build"],
            "outputs": ["dist/**"]
        },
        "test": {},
        "dev": {
            "cache": false
        }
    }
}
```

### 2.2 Ý nghĩa từng task

**build**

- `dependsOn: ["^build"]`: build **tất cả package phụ thuộc** (trong workspace) trước.  
  - `flowise` phụ thuộc `flowise-components`, `flowise-ui` → Turbo build `flowise-components` và `flowise-ui` trước, rồi mới `flowise`.
- `outputs: ["dist/**"]`: thư mục output dùng cho **cache**.  
  - Khớp: `flowise-components/dist`, `flowise/dist`, `flowise-api/dist`.  
  - **flowise-ui** build ra `build/` (Vite `outDir: 'build'`) → **không** khớp `dist/**`; task `build` vẫn chạy nhưng cache output của UI có thể không dùng đúng. Nếu muốn cache UI, có thể thêm `"build/**"` vào `outputs` hoặc đổi `outDir` của Vite sang `dist`.

**test**

- `{}`: không `dependsOn`, không `outputs`.  
- Chỉ chạy ở package có script `test` (flowise, flowise-components). flowise-ui, flowise-api không có `test` nên Turbo bỏ qua.

**dev**

- `cache: false`: không cache (dev thường cần chạy mỗi lần, output không tái sử dụng).  
- Chạy ở package có script `dev`: **flowise** (`nodemon`), **flowise-ui** (`vite`). flowise-components, flowise-api không có `dev`.

### 2.3 Cách Turbo chạy

- **turbo run build**:  
  1) Tính đồ thị phụ thuộc workspace;  
  2) Chạy `build` ở package không phụ thuộc workspace build trước (flowise-api, flowise-components, flowise-ui);  
  3) Chạy `build` ở flowise (sau flowise-components, flowise-ui).  
  Nếu input (source, deps) không đổi, Turbo dùng cache và bỏ qua bước chạy.

- **turbo run dev --parallel --no-cache**:  
  Chạy `dev` ở flowise và flowise-ui **song song**; `--no-cache` tắt cache (đã có `cache: false` trong pipeline).

- **turbo run test**:  
  Chạy `test` ở flowise và flowise-components (package có script `test`).

---

## 3. Scripts root và Turbo

| Script root | Lệnh | Ý nghĩa |
|-------------|------|---------|
| build | `turbo run build` | Build toàn bộ theo thứ tự phụ thuộc, dùng cache |
| build-force | `pnpm clean && turbo run build --force` | Xóa output rồi build lại, bỏ cache |
| dev | `turbo run dev --parallel --no-cache` | Chạy `dev` của server + ui song song |
| test | `turbo run test` | Chạy `test` ở các package có script |
| clean | `pnpm --filter "./packages/**" clean` | Chạy `clean` trong từng package |
| nuke | `pnpm --filter "./packages/**" nuke && rimraf node_modules .turbo` | clean + xóa node_modules, .turbo |

`start`, `start-worker`, `user` **không** dùng Turbo; chạy trực tiếp `packages/server/bin` (run/run.cmd).

---

## 4. Scripts từng package

### 4.1 flowise-components

| Script | Lệnh | Ghi chú |
|--------|------|---------|
| build | `tsc && gulp` | tsc → `dist/`; gulp copy `nodes/**/*.{jpg,png,svg}` → `dist/nodes` |
| clean | `rimraf dist` | |
| nuke | `rimraf dist node_modules .turbo` | |
| test | `jest` | |
| test:watch | `jest --watch` | |
| test:coverage | `jest --coverage` | |

Không có `dev`.

### 4.2 flowise (server)

| Script | Lệnh | Ghi chú |
|--------|------|---------|
| build | `tsc && rimraf dist/enterprise/emails && gulp` | tsc → `dist/`; gulp copy `src/enterprise/emails/*.hbs` → `dist/enterprise/emails` |
| dev | `nodemon` | nodemon.json: watch `commands`, `index.ts`, `src`; exec `pnpm start` |
| clean | `rimraf dist` | |
| nuke | `rimraf dist node_modules .turbo` | |
| test | `jest --runInBand --detectOpenHandles --forceExit` | |

Phụ thuộc `flowise-components`, `flowise-ui` → build sau hai package đó.

### 4.3 flowise-ui

| Script | Lệnh | Ghi chú |
|--------|------|---------|
| build | `vite build` | outDir: `build/` |
| dev | `vite` | Dev server, proxy /api |
| start | `vite` | Giống dev |
| clean | `rimraf build` | |
| nuke | `rimraf build node_modules .turbo` | |

Không phụ thuộc workspace package; build ra `build/` (khác `dist/**` trong turbo `outputs`).

### 4.4 flowise-api (api-documentation)

| Script | Lệnh | Ghi chú |
|--------|------|---------|
| build | `tsc` | → `dist/` |

Không có `dev`, `clean`, `nuke`, `test`.  
`pnpm --filter "./packages/**" clean` / `nuke` sẽ không gọi gì ở flowise-api vì không có các script đó.

---

## 5. Thứ tự build (Turbo)

Với `dependsOn: ["^build"]`:

1. **flowise-components** (không phụ thuộc workspace)  
2. **flowise-ui** (không phụ thuộc workspace)  
3. **flowise-api** (không phụ thuộc workspace)  
4. **flowise** (sau flowise-components, flowise-ui)

flowise-api không được flowise phụ thuộc nên có thể chạy song song với 1–3. Turbo tự sắp theo DAG.

---

## 6. Thêm package workspace mới

1. **Tạo thư mục** `packages/<tên>/` với `package.json` (có `name` rõ ràng).
2. **pnpm-workspace.yaml** đã có `packages/*` nên package mới tự nằm trong workspace, không cần sửa.
3. **Phụ thuộc workspace:** trong `package.json` của package cần dùng:
   ```json
   "dependencies": {
       "flowise-components": "workspace:^"
   }
   ```
4. **Turbo:**  
   - Nếu có `build`: thêm `outputs` nếu thư mục khác `dist/**` (vd. `"build/**"`).  
   - Nếu cần chạy sau package khác: dùng `dependsOn: ["^build"]` (đã mặc định cho `build`).  
   - Nếu có `dev`/`test`: Turbo tự chạy khi có script tương ứng.
5. **Chạy:**  
   - `pnpm install` (root).  
   - `pnpm build` hoặc `pnpm --filter <name> build`; `pnpm dev` nếu package có `dev`.

---

## 7. Lưu ý

- **Turbo outputs `dist/**` và flowise-ui `build/`:** Để cache đúng output UI, có thể:
  - Thêm `"build/**"` vào `pipeline.build.outputs`, hoặc
  - Đổi `vite.config.js` `build.outDir` sang `dist` (cần đảm bảo server vẫn serve đúng đường dẫn `flowise-ui/build` hoặc cấu hình lại).
- **Turbo 1.x:** Đang dùng turbo 1.10.16; cú pháp `pipeline` khác với Turbo 2.x (trong Turbo 2 dùng `tasks`).
- **Engines (root):** `"node": ">=18.15.0 <19.0.0 || ^20"`, `"pnpm": ">=9"`; nên dùng đúng phiên bản khi chạy lệnh.
- **.turbo:** Thư mục cache của Turbo; xóa khi cần build sạch (đã gộp trong `pnpm nuke`).

---

## Tài liệu liên quan

- [01-tong-quan-du-an.md](./01-tong-quan-du-an.md) – Tổng quan, lệnh root
- [03-backend-implementation.md](./03-backend-implementation.md) – Build server
- [04-frontend-implementation.md](./04-frontend-implementation.md) – Build UI, Vite
