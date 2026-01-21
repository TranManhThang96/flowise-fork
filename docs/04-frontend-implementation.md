# Frontend Implementation (packages/ui)

## Tổng quan

Frontend là **SPA React 18** build bằng **Vite**, dùng **MUI (Material-UI)**, **Redux**, **React Router v6**, **ReactFlow** cho canvas. Giao tiếp với backend qua **REST API** (`/api/v1`) với axios, header `x-request-from: internal` và `withCredentials: true` (JWT cookie).

---

## 1. Cấu trúc thư mục

```
packages/ui/
├── public/           # favicon, manifest, static
├── src/
│   ├── api/          # 40 file: client.js, chatflows.js, credentials.js, prediction.js, nodes.js, auth.js, ...
│   ├── assets/       # images/, scss/ (style.scss, _themes-vars.module.scss)
│   ├── hooks/        # useApi, useAuth, useConfirm, useScriptRef, useSearchShortcut
│   ├── layout/       # MainLayout, AuthLayout, MinimalLayout, NavigationScroll
│   ├── menu-items/   # Cấu hình menu sidebar (theo quyền, feature)
│   ├── routes/       # MainRoutes, CanvasRoutes, ChatbotRoutes, AuthRoutes, ExecutionRoutes, RequireAuth, DefaultRedirect
│   ├── store/        # Redux: actions, constant, reducer, reducers/*; context: Config, Confirm, Error, ReactFlow
│   ├── themes/       # MUI theme (themes.js, palette, typography)
│   ├── ui-component/ # Card, Dialog, Table, Button, Loadable, pagination, ...
│   ├── utils/        # authUtils, ...
│   ├── views/        # Trang: chatflows, agentflows, canvas, credentials, chatbot, docstore, evaluations, ...
│   ├── App.jsx
│   ├── config.js     # basename, defaultPath, fontFamily, borderRadius
│   ├── ErrorBoundary.jsx
│   ├── index.jsx     # Entry: createRoot, Provider, BrowserRouter, SnackbarProvider, Config, Error, Confirm, ReactFlow, App
│   └── serviceWorker.js
├── index.html
├── vite.config.js
└── package.json
```

---

## 2. Entry & bootstrap

### 2.1 index.html

- `div#root`, `div#portal`; `script type="module" src="src/index.jsx"`.
- Meta, fonts (Inter, Poppins, Roboto), manifest, Rewardful (tùy chọn).

### 2.2 index.jsx

```jsx
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <Provider store={store}>
      <BrowserRouter>
        <SnackbarProvider>        {/* notistack */}
          <ConfigProvider>        {/* ConfigContext: app config từ API */}
            <ErrorProvider>       {/* ErrorContext: setError, handleError */}
              <ConfirmContextProvider>  {/* Confirm dialog */}
                <ReactFlowContext>      {/* State ReactFlow dùng chung */}
                  <App />
                </ReactFlowContext>
              </ConfirmContextProvider>
            </ErrorProvider>
          </ConfigProvider>
        </SnackbarProvider>
      </BrowserRouter>
    </Provider>
  </StrictMode>
)
```

- **Không** dùng `basename` trong `BrowserRouter`; `config.basename` được dùng trong `useRoutes(..., config.basename)`.

### 2.3 App.jsx

- `useSelector(state => state.customization)` → theme.
- `ThemeProvider` (MUI) + `CssBaseline` + `NavigationScroll` + `Routes` (component routing từ `routes/index.jsx`).

### 2.4 config.js

- `basename: ''`
- `defaultPath: '/chatflows'`
- `fontFamily`, `borderRadius`

---

## 3. Routing

### 3.1 routes/index.jsx (ThemeRoutes)

- `useRoutes([ MainRoutes, AuthRoutes, CanvasRoutes, ChatbotRoutes, ExecutionRoutes ], config.basename)`.

### 3.2 Các nhóm route

**MainRoutes** (`path: '/'`, `element: <MainLayout />`)

- `/` → `DefaultRedirect` (redirect về `defaultPath` hoặc dựa theo quyền).
- `/chatflows`, `/agentflows`, `/executions`, `/marketplaces`, `/apikey`, `/tools`, `/assistants`, `/assistants/custom`, `/assistants/custom/:id`, `/assistants/openai`
- `/credentials`, `/variables`
- `/document-stores`, `/document-stores/:storeId`, `/document-stores/chunks/:storeId/:fileId`, `/document-stores/:storeId/:name`, `/document-stores/vector/:storeId`, `/document-stores/vector/:storeId/:docId`, `/document-stores/query/:storeId`
- `/datasets`, `/dataset_rows/:id`, `/evaluations`, `/evaluation_results/:id`, `/evaluators`
- `/logs`, `/files`, `/account`
- `/users`, `/roles`, `/login-activity`, `/workspaces`, `/workspace-users/:id`, `/sso-config`, `/sso-success`

Các route được bọc bởi **RequireAuth** với `permission` và/hoặc `display` (feature-flag). Ví dụ: `RequireAuth permission="chatflows:view"`, `RequireAuth permission="datasets:view" display="feat:datasets"`.

**CanvasRoutes** (`element: <MinimalLayout />`)

- `/canvas`, `/canvas/:id` – Chatflow canvas (ReactFlow).
- `/agentcanvas`, `/agentcanvas/:id` – Agentflow canvas.
- `/v2/agentcanvas`, `/v2/agentcanvas/:id` – Agentflow v2 (CanvasV2).
- `/marketplace/:id`, `/v2/marketplace/:id` – Canvas từ marketplace.

**ChatbotRoutes**

- Route cho trang chatbot (embed, share).

**AuthRoutes**

- `/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify-email`, `/expired`, `/rate-limited`, `/unauthorized`, `/sso-success`, v.v.

**ExecutionRoutes**

- Route cho execution (xem chi tiết chạy flow).

### 3.3 RequireAuth

- Kiểm tra đăng nhập (JWT/cookie, `useAuth` hoặc tương đương); kiểm tra `permission` (RBAC) và `display` (feature) nếu truyền.
- Nếu không đủ: redirect về login hoặc trang unauthorized/expired.

### 3.4 Lazy & Loadable

- Trong MainRoutes/CanvasRoutes: `const Chatflows = Loadable(lazy(() => import('@/views/chatflows')))`.
- **Loadable** – component wrapper hiển thị loading khi `Suspense` đang load lazy module.

---

## 4. API layer

### 4.1 api/client.js

- **axios.create**
  - `baseURL: baseURL + '/api/v1'` với `baseURL = import.meta.env.VITE_API_BASE_URL || window.location.origin`
  - `headers: { 'Content-Type': 'application/json', 'x-request-from': 'internal' }`
  - `withCredentials: true`
- **Interceptor response:**
  - 401 + `error.response.data.message === ErrorMessage.TOKEN_EXPIRED` và `retry === true` → `POST /api/v1/auth/refreshToken` (withCredentials) → nếu có `response.data.id` thì `apiClient.request(originalRequest)`.
  - Ngược lại 401: xóa `username`, `password` trong localStorage, `AuthUtils.removeCurrentUser()`.
  - Mọi lỗi: `Promise.reject(error)`.

### 4.2 api/*.js (theo resource)

Mỗi file export object chứa các hàm gọi `client.get/post/put/delete` tới `/api/v1/<path>`.

Ví dụ **api/chatflows.js**:

- `getAllChatflows(params)` → `client.get('/chatflows?type=CHATFLOW', { params })`
- `getAllAgentflows(type, params)` → `client.get('/chatflows?type='+type, { params })`
- `getSpecificChatflow(id)` → `client.get('/chatflows/'+id)`
- `getSpecificChatflowFromPublicEndpoint(id)` → `client.get('/public-chatflows/'+id)`
- `createNewChatflow(body)` → `client.post('/chatflows', body)`
- `updateChatflow(id, body)` → `client.put('/chatflows/'+id, body)`
- `deleteChatflow(id)` → `client.delete('/chatflows/'+id)`
- `getIsChatflowStreaming(id)`, `getAllowChatflowUploads(id)`, `getHasChatflowChanged(id, lastUpdatedDateTime)`
- `generateAgentflow(body)` → `client.post('/agentflowv2-generator/generate', body)`

Các file khác: `auth.js`, `credentials.js`, `nodes.js`, `prediction.js`, `documentstore.js`, `variables.js`, `apikey.js`, `assistants.js`, `tools.js`, `evaluations.js`, `evaluators.js`, `dataset.js`, `chatmessage.js`, `chatmessagefeedback.js`, `platformsettings.js`, `lead.js`, `log.js`, `user.js`, `workspace.js`, `role.js`, `audit.js`, `account.js`, `loginmethod.js`, `sso.js`, `oauth2.js`, `exportimport.js`, `validation.js`, `vectorstore.js`, `files.js`, `tts.js`, `pricing.js`, `config.js`, `scraper.js`, v.v.

---

## 5. Gọi API trong View: useApi

### 5.1 hooks/useApi.jsx

- Nhận một hàm API (vd: `chatflowsApi.getAllChatflows`).
- Trả `{ data, loading, error, request }`.
- `request(...args)`:
  - `setLoading(true)` → `await apiFunc(...args)` → `setData(result.data)`, `setError(null)` (ErrorContext), `setApiError(null)`.
  - Catch: `handleError(err)`, `setApiError(err)`.
  - Finally: `setLoading(false)`.

### 5.2 Ví dụ trong views/chatflows/index.jsx

```jsx
import chatflowsApi from '@/api/chatflows'
import useApi from '@/hooks/useApi'

const getAllChatflowsApi = useApi(chatflowsApi.getAllChatflows)

// Gọi: getAllChatflowsApi.request({ page, limit })
// Trạng thái: getAllChatflowsApi.loading, getAllChatflowsApi.data, getAllChatflowsApi.error
```

- `applyFilters(page, limit)` → `getAllChatflowsApi.request({ page, limit })`.
- `useEffect` khi mount: `applyFilters(currentPage, pageLimit)`.
- `useEffect` đồng bộ `getAllChatflowsApi.loading` → `setLoading(...)` (hoặc dùng trực tiếp `getAllChatflowsApi.loading`).

---

## 6. State: Redux & Context

### 6.1 Redux (store/)

- **createStore(reducer)** – reducer gộp từ `reducer.jsx` (combineReducers: `customization`, `auth`, `canvas`, `dialog`, `notifier`).
- **customization**: theme, font, layout (customizationReducer).
- **auth**: user, token, permissions (authSlice).
- **canvas**: trạng thái canvas (canvasReducer) – có thể dùng chung với ReactFlowContext tùy implementation.
- **dialog**, **notifier**: UI chung.

### 6.2 Context

- **ConfigContext (ConfigProvider)**: config app từ API (flow-config, platform settings).
- **ErrorContext (ErrorProvider)**: `setError`, `handleError` – dùng trong useApi và các view.
- **ConfirmContext (ConfirmContextProvider)**: confirm dialog (useConfirm).
- **ReactFlowContext**: state ReactFlow dùng chung (nodes, edges, hoặc tham chiếu) giữa các component canvas.

### 6.3 store/constant.js

- `baseURL`, `uiBaseURL` (từ `import.meta.env.VITE_*` hoặc `window.location.origin`).
- `ErrorMessage`: `TOKEN_EXPIRED`, `INVALID_MISSING_TOKEN`, `REFRESH_TOKEN_EXPIRED`, `FORBIDDEN`, `UNKNOWN_USER`, ...
- `FLOWISE_CREDENTIAL_ID`, `REDACTED_CREDENTIAL_VALUE`.
- `gridSpacing`, `drawerWidth`, `appDrawerWidth`, `headerHeight`, `maxScroll`.
- `AGENTFLOW_ICONS` (cho agentflow UI).

---

## 7. Layout

### 7.1 MainLayout

- Header (ViewHeader), sidebar (menu từ menu-items, theo quyền/feature), vùng nội dung (Outlet cho children của MainRoutes).
- Có thể đổi workspace, org, logout.

### 7.2 MinimalLayout

- Layout tối giản (header nhỏ, không sidebar đầy đủ) cho Canvas, Marketplace canvas.

### 7.3 AuthLayout

- Layout cho login, register, forgot-password, ...

### 7.4 NavigationScroll

- Scroll to top khi đổi route (React Router).

---

## 8. Views chính

| View | Route | Mô tả ngắn |
|------|-------|-------------|
| chatflows | /chatflows | Danh sách Chatflow, card/table, tạo mới, vào canvas |
| agentflows | /agentflows | Danh sách Agentflow |
| canvas | /canvas, /canvas/:id | ReactFlow canvas: kéo thả node, cấu hình, chạy thử (Chatflow) |
| agentflowsv2/Canvas | /v2/agentcanvas, /v2/agentcanvas/:id | Canvas Agentflow v2 |
| chatbot | (ChatbotRoutes) | Embed, share chatbot |
| credentials | /credentials | CRUD credentials |
| variables | /variables | Biến môi trường |
| docstore | /document-stores, ... | Document store, loader, chunk, vector config, query |
| evaluations | /evaluations | Tạo chạy evaluation, xem kết quả |
| evaluators | /evaluators | Quản lý evaluator |
| datasets | /datasets, /dataset_rows/:id | Dataset, rows |
| apikey | /apikey | API keys |
| tools | /tools | Tools |
| assistants | /assistants, /assistants/custom, /assistants/openai | OpenAI Assistants, custom |
| marketplaces | /marketplaces, /marketplace/:id | Marketplace, canvas từ template |
| settings | (trong MainLayout/header) | Cài đặt |
| account | /account | Tài khoản user |
| users, roles, workspaces | /users, /roles, /workspaces, /workspace-users/:id | Enterprise |
| auth/* | /login, /register, ... | Login, register, forgot, reset, verify, sso-success, expired, rate-limited, unauthorized |
| serverlogs | /logs | Logs |
| files | /files | Files |
| agentexecutions | /executions | Executions |

---

## 9. Canvas & ReactFlow

### 9.1 views/canvas

- **ReactFlow**: `nodes`, `edges`; `onNodesChange`, `onEdgesChange`; `onConnect`; `onDrop`, `onDragOver` (kéo node từ sidebar).
- **CanvasNode**: render từng node (icon, label, input/output handle); cấu hình qua dialog (NodeInputHandler, CredentialInputHandler).
- **CanvasHeader**: Save, Run, Chat, cấu hình chatbot, embed, …
- **AddNodes**: sidebar danh sách node (từ API `nodes` hoặc store); kéo thả vào canvas.
- **StickyNote**: node ghi chú.

### 9.2 Luồng lưu / chạy

- **Lưu:** `chatflowsApi.createNewChatflow(body)` hoặc `updateChatflow(id, body)` với `flowData: JSON.stringify({ nodes, edges })`, `name`, `type`, `chatbotConfig`, ...
- **Chạy / Chat:** gọi `prediction` API (vd: `prediction.js`) với `id`, `question`, `chatId`, `streaming`, `overrideConfig`; nhận JSON hoặc SSE. View chat (trong canvas hoặc chatbot) hiển thị tin nhắn, có thể dùng `flowise-embed` / `flowise-embed-react`.

### 9.3 Agentflow v2 (views/agentflowsv2)

- Canvas riêng: `AgentFlowNode`, `AgentFlowEdge`, `IterationNode`, `StickyNote`, `EditNodeDialog`, `ConnectionLine`; logic cạnh và nút đặc thù agentflow.

---

## 10. Biến môi trường (Vite)

- **VITE_API_BASE_URL**: base URL cho API (mặc định `window.location.origin`). Dev: thường dùng proxy nên có thể không cần; production hoặc chạy UI tách server thì set.
- **VITE_UI_BASE_URL**: base URL của UI (embed, link).
- **VITE_PORT**: port dev server (mặc định 8080).
- **VITE_HOST**: host dev.

---

## 11. Vite & Build

### 11.1 vite.config.js

- **Plugin:** `@vitejs/plugin-react`.
- **resolve.alias:** `@` → `src`; một số `@codemirror/*`, `@uiw/*`, `@lezer/*` trỏ tới `node_modules` (tránh trùng bản khi dùng chung với flowise-embed hoặc thư viện khác).
- **root:** `packages/ui`.
- **build.outDir:** `build`.
- **server:** `port: VITE_PORT || 8080`, `open: true`; **proxy** (chỉ dev): `'^/api(/|$).*'` → `http://${HOST}:${PORT}` (đọc từ `../server/.env`).

### 11.2 Chạy

- **Dev:** `pnpm dev` (vite) – chạy cùng `pnpm dev` ở root (server + ui). UI tại `http://localhost:8080`, `/api` proxy tới server.
- **Production:** `pnpm build` (vite build) → `build/`; server serve `flowise-ui/build` qua `express.static` và fallback `index.html`.

---

## 12. Thêm View / Route / API mới

1. **API:** Thêm hàm trong `api/<tên>.js` (hoặc tạo file mới) dùng `client.get/post/put/delete` tới `/api/v1/...` tương ứng backend.
2. **View:** Tạo thư mục trong `views/<tên>/`, component chính `index.jsx`; dùng `useApi(api.xxx)` hoặc gọi `client` trực tiếp; dùng `useError`, `useAuth`, `RequireAuth` nếu cần.
3. **Route:** Trong `MainRoutes` (hoặc Canvas/Auth/Chatbot/Execution): thêm `{ path: '...', element: <RequireAuth permission="..."><View /></RequireAuth> }`.
4. **Menu:** Cập nhật `menu-items/` để hiện link tới route mới (và ẩn theo quyền/feature nếu cần).

---

## 13. Một số dependency chính

- **react**, **react-dom** 18
- **react-router-dom** ~6.3
- **@mui/material**, **@mui/icons-material**, **@mui/lab**, **@mui/x-data-grid**, **@mui/x-tree-view**
- **@reduxjs/toolkit**, **react-redux**, **redux**
- **axios**
- **reactflow**
- **formik**, **yup**
- **notistack**
- **@tabler/icons-react**
- **framer-motion**
- **react-markdown**, **remark-gfm**, **rehype-raw**, **rehype-mathjax**, **remark-math**
- **@tiptap/react**, **@tiptap/starter-kit**, **@tiptap/extension-mention**, **@tiptap/extension-placeholder**, **@tiptap/extension-code-block-lowlight**
- **@uiw/react-codemirror**, **@codemirror/*** (code editor)
- **flowise-embed**, **flowise-embed-react**
- **@microsoft/fetch-event-source** (SSE)
- **recharts**
- **moment**
- **dompurify**, **html-react-parser**, **showdown**
- **vite**, **@vitejs/plugin-react**, **vite-plugin-pwa** (tùy chọn)

---

Tài liệu Backend: [03-backend-implementation.md](./03-backend-implementation.md).
