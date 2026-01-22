# Cách Chạy Frontend Flowise

Tài liệu này hướng dẫn bạn cách setup và chạy frontend của Flowise trên máy local.

## 📋 Mục Lục

- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cấu trúc frontend](#cấu-trúc-frontend)
- [Cấu hình môi trường](#cấu-hình-môi-trường)
- [Cách chạy frontend](#cách-chạy-frontend)
- [Tìm hiểu về UI](#tìm-hiểu-về-ui)
- [Debugging](#debugging)
- [Vấn đề thường gặp](#vấn-đề-thường-gặp)

---

## Yêu cầu hệ thống

### Minimum Requirements

| Yêu cầu        | Version                       | Kiểm tra         |
| -------------- | ----------------------------- | ---------------- |
| Node.js        | >=18.15.0 <19.0.0 hoặc ^20    | `node --version` |
| pnpm           | >=9                           | `pnpm --version` |
| Modern Browser | Chrome, Firefox, Safari, Edge | Latest version   |

### Browser Requirements

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+

---

## Cấu trúc frontend

```
packages/ui/
├── src/
│   ├── api/                 # API client functions
│   │   ├── nodes.js        # Node API calls
│   │   ├── credentials.js  # Credential API calls
│   │   ├── chatmessage.js  # Chat API calls
│   │   └── ...
│   ├── ui-component/       # Reusable components
│   │   ├── input/         # Input components
│   │   ├── slider/        # Slider components
│   │   ├── table/         # Table components
│   │   ├── markdown/      # Markdown components
│   │   └── ...
│   ├── views/             # Page components
│   │   ├── chatbot/       # Chat interface
│   │   ├── canvas/        # Flow builder
│   │   ├── agent/         # Agent builder
│   │   ├── settings/      # Settings pages
│   │   └── ...
│   ├── layout/            # Layout components
│   │   └── MainLayout/   # Main layout wrapper
│   ├── store/             # Redux store
│   │   ├── reducers/      # Redux reducers
│   │   ├── context/       # React contexts
│   │   └── constant.js    # Constants
│   ├── routes/            # Route definitions
│   │   ├── index.jsx      # Route config
│   │   ├── CanvasRoutes.jsx
│   │   └── ...
│   ├── hooks/             # Custom React hooks
│   ├── utils/             # Utility functions
│   ├── themes/            # Material-UI themes
│   └── App.jsx            # Root component
├── public/                # Static assets
├── config.js             # App configuration
└── package.json
```

---

## Cấu hình môi trường

### Step 1: Backend phải đang chạy

Frontend cần backend API để hoạt động. Đảm bảo bạn đã chạy backend:

```bash
# Terminal 1: Chạy backend
cd Flowise
pnpm start
# Backend sẽ chạy tại http://localhost:3000
```

### Step 2: Tạo file .env cho UI

```bash
# Di chuyển vào thư mục UI
cd packages/ui

# Tạo file .env
touch .env
```

### Step 3: Cấu hình biến môi trường

Edit file `.env`:

```bash
# Port cho frontend dev server
VITE_PORT=8080

# Backend API URL (dev mode)
VITE_API_BASE_URL=http://localhost:3000

# Enable/disable features
# VITE_DISABLE_TELEMETRY=false
```

### Step 4: Install dependencies (nếu chưa)

```bash
# Từ root directory
pnpm install

# Hoặc chỉ cho UI package
cd packages/ui
pnpm install
```

---

## Cách chạy frontend

### Mode 1: Development Mode (Recommended for development)

Mode này sử dụng **Vite dev server** với hot module replacement (HMR):

```bash
# Từ root directory (chạy cả backend và frontend)
pnpm dev

# Hoặc chỉ chạy frontend
cd packages/ui
pnpm dev
```

🔥 **Frontend dev server**: `http://localhost:8080`

**Tính năng của dev mode**:

- ✅ Hot Module Replacement (HMR) - code thay đổi, UI tự reload
- ✅ Fast Refresh - giữ state khi reload
- ✅ Source maps - dễ debug
- ✅ Fast initial load

### Mode 2: Production Mode

Mode này chạy production build:

```bash
# Build UI
cd packages/ui
pnpm build

# Preview production build
cd packages/ui
pnpm preview
```

🚀 **Frontend prod server**: `http://localhost:4173`

### Mode 3: Chạy với Backend Production

Để chạy cả backend và frontend trong mode production:

```bash
# Terminal 1: Chạy backend
cd Flowise
pnpm start

# Terminal 2: Build và preview UI
cd packages/ui
pnpm build && pnpm preview
```

---

## Kiểm tra frontend đã chạy thành công

### Test 1: Mở browser

Mở browser tại: `http://localhost:8080`

Bạn sẽ thấy:

- Login page (nếu chưa đăng nhập)
- Hoặc dashboard (nếu đã đăng nhập)

### Test 2: Check network requests

1. Mở browser DevTools (F12)
2. Tab Network
3. Refresh page
4. Kiểm tra các requests:
    - `GET /api/v1/ping` - Health check
    - `GET /api/v1/ping` - User authentication

### Test 3: Tạo chatflow mới

1. Login vào hệ thống
2. Click vào "Chatflows" trong sidebar
3. Click "Create New Chatflow"
4. Kéo thả một node (ví dụ: OpenAI LLM)
5. Save chatflow

---

## Tìm hiểu về UI

### 1. Chatflow Canvas (Flow Builder)

Đây là **core feature** của Flowise, nơi bạn xây dựng chatflows.

**Components chính**:

- **Canvas**: Khu vực kéo thả nodes
- **Sidebar**: Danh sách tất cả nodes
- **Node Editor**: Panel edit khi click vào node
- **Toolbar**: Các actions (Save, Clear, Deploy, v.v.)

**ReactFlow library**:

- Canvas sử dụng [ReactFlow](https://reactflow.dev/) library
- Nodes và edges được quản lý trong Redux store
- Drag & drop, connecting nodes, zoom/pan đều do ReactFlow handle

### 2. Node Types

Frontend hiển thị các nodes được loaded từ backend API:

```javascript
// API endpoint
GET /api/v1/nodes

// Response
[
  {
    "name": "openai",
    "label": "OpenAI",
    "category": "LLMs",
    "icon": "OpenAI.svg",
    "inputs": [...],
    "outputs": [...]
  },
  // ... nhiều nodes khác
]
```

### 3. Redux Store

Frontend sử dụng **Redux Toolkit** cho state management:

```javascript
// Store structure
{
  canvas: {
    nodes: [],      // Danh sách nodes trên canvas
    edges: [],      // Danh sách edges kết nối nodes
    viewport: {}    // Zoom, pan state
  },
  chatflaws: {
    allChatflows: [], // Danh sách tất cả chatflows
    currentChatflow: {} // Chatflow hiện tại đang edit
  },
  auth: {
    isAuthenticated: false,
    user: {}
  }
  // ... các reducers khác
}
```

### 4. Routing

Frontend sử dụng **React Router**:

```javascript
// Main routes
/                           -> Redirect /chatflows
/chatflows                  -> Danh sách chatflows
/chatflows/:id              -> Edit chatflow (canvas)
/agent                      -> Agent builder
/api-reference              -> API documentation
/settings                  -> Settings pages
/login                      -> Login page
```

---

## Debugging

### Debug với Browser DevTools

1. **Console Logs**:
    - Mở DevTools > Console
    - Xem logs và errors

2. **React Developer Tools**:
    - Install Chrome extension: [React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/)
    - Inspect React components, props, state

3. **Redux DevTools**:
    - Install Chrome extension: [Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/)
    - Inspect Redux store, dispatch actions, time travel

### Debug với VS Code

Debug React components trực tiếp từ VS Code:

`.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Debug React in Chrome",
            "url": "http://localhost:8080",
            "webRoot": "${workspaceFolder}/packages/ui/src",
            "sourceMaps": true
        }
    ]
}
```

### Debug Redux Actions

```javascript
// Trong Redux DevTools, bạn có thể:
// 1. Xem tất cả actions đã dispatch
// 2. Inspect state changes
// 3. Dispatch actions manually
// 4. Time travel debugging (undo/redo state)
```

### Common debugging commands

```bash
# Xóa cache Vite
rm -rf node_modules/.vite

# Xóa build artifacts
rm -rf build dist

# Reinstall dependencies
rm -rf node_modules
pnpm install

# Build production mode
pnpm build

# Preview production build
pnpm preview
```

---

## Vấn đề thường gặp

### Issue 1: Cannot connect to backend API

**Lỗi**:

```
Network Error: Failed to fetch
```

**Giải pháp**:

1. Đảm bảo backend đang chạy: `curl http://localhost:3000/api/v1/ping`
2. Check `VITE_API_BASE_URL` trong `.env`
3. Check CORS config trong backend `.env`:

```bash
CORS_ORIGINS=http://localhost:8080
```

### Issue 2: HMR not working

**Lỗi**:
Code thay đổi nhưng UI không reload

**Giải pháp**:

```bash
# Stop dev server (Ctrl+C)
# Clear Vite cache
rm -rf node_modules/.vite
# Start lại
pnpm dev
```

### Issue 3: Build errors

**Lỗi**:

```
Build failed with errors
```

**Giải pháp**:

```bash
# Check TypeScript errors
cd packages/ui
npx tsc --noEmit

# Run linter
pnpm lint

# Fix linting issues
pnpm lint-fix
```

### Issue 4: White screen / Blank page

**Lỗi**:
Mở http://localhost:8080 nhưng chỉ thấy màn hình trắng

**Giải pháp**:

1. Check console errors (F12 > Console)
2. Check React DevTools errors
3. Clear browser cache
4. Reinstall dependencies:

```bash
rm -rf node_modules
pnpm install
pnpm dev
```

### Issue 5: Cannot drag/drop nodes

**Lỗi**:
Không thể kéo thả nodes trên canvas

**Giải pháp**:

1. Check ReactFlow version
2. Check node data structure
3. Inspect React DevTools xem `nodes` và `edges` state có đúng không

### Issue 6: Node Editor không hiển thị

**Lỗi**:
Click vào node nhưng không thấy editor panel

**Giải pháp**:

1. Check Redux state `canvas.selectedNode`
2. Check `NodeSelector` component
3. Inspect browser console

### Issue 7: Save chatflow fails

**Lỗi**:
Click Save nhưng không lưu được

**Giải pháp**:

1. Check backend logs
2. Check network tab trong DevTools
3. Đảm bảo bạn đã authenticate (login)
4. Check chatflow data structure

---

## Commands hữu ích

```bash
# Run dev server
pnpm dev

# Build production
pnpm build

# Preview production build
pnpm preview

# Lint code
pnpm lint

# Format code (from root)
pnpm format

# Check TypeScript types
npx tsc --noEmit

# Clean build artifacts
pnpm clean

# Full clean (remove node_modules)
pnpm nuke
```

---

## Tips cho development

### 1. Hot Reload

Dev mode có HMR, nhưng đôi khi cần full reload:

- **HMR**: Code thay đổi, UI tự reload nhưng giữ state
- **Full Reload**: Reload toàn bộ trang, mất state
- Để force full reload: Ctrl+Shift+R (Chrome) hoặc Cmd+Shift+R (Mac)

### 2. Source Maps

Dev mode có source maps enabled, giúp debug dễ dàng:

- Browser console hiển thị file và line number chính xác
- Click vào error để mở file trong DevTools

### 3. Environment Variables

Để thêm biến môi trường mới:

1. Add vào `.env` file
2. Import trong code:

```javascript
const myVar = import.meta.env.VITE_MY_VAR
```

3. Restart dev server

### 4. Performance Tips

- Chỉ import components cần thiết (lazy loading)
- Use React.memo để avoid unnecessary re-renders
- Debounce search inputs
- Virtualize long lists (ví dụ: table với nhiều rows)

---

## Next Steps

- [FRONTEND-DEEP-DIVE.md](./FRONTEND-DEEP-DIVE.md) - Deep dive vào frontend architecture
- [CHAY-BACKEND.md](./CHAY-BACKEND.md) - Hướng dẫn chạy backend
- [QUY-TRINH-DEV.md](./QUY-TRINH-DEV.md) - Quy trình development

---

## Support

Nếu gặp vấn đề không giải quyết được:

1. Check [GitHub Issues](https://github.com/FlowiseAI/Flowise/issues)
2. Join [Discord](https://discord.gg/jbaHfsRVBW)
3. Ask trong team channel

---

_Bài viết cập nhật lần cuối: 2025-01-22_
