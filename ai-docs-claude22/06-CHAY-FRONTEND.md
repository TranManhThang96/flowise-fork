# 06. Hướng Dẫn Chạy Frontend (UI)

## Tổng Quan

Frontend của Flowise được xây dựng với:
- **React 18**: UI framework
- **Vite**: Build tool và dev server
- **Material-UI (MUI)**: Component library
- **ReactFlow**: Flow editor cho drag-and-drop
- **Redux Toolkit**: State management

## Cách Chạy

### 1. Development Mode (Cùng với Backend)

```bash
# Từ thư mục root - chạy cả frontend và backend
pnpm dev
```

**Kết quả:**
- Frontend: http://localhost:8080
- Backend: http://localhost:3000
- Vite tự động proxy API calls từ 8080 → 3000

### 2. Chạy Riêng Frontend

```bash
cd packages/ui

# Development mode
pnpm dev
```

**Lưu ý:** Cần có backend đang chạy ở port 3000 để API hoạt động.

### 3. Build Production

```bash
cd packages/ui

# Build
pnpm build

# Output: packages/ui/build/
```

## Cấu Hình Frontend

### File .env

Tạo file `packages/ui/.env`:

```env
# Port cho dev server
VITE_PORT=8080

# API URL (optional - mặc định proxy qua Vite)
# VITE_API_BASE_URL=http://localhost:3000

# UI Base URL (optional)
# VITE_UI_BASE_URL=http://localhost:3000
```

### Vite Config

File `packages/ui/vite.config.js` đã được cấu hình:

```javascript
export default defineConfig({
  server: {
    port: process.env.VITE_PORT || 8080,
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
        changeOrigin: true
      },
      '/socket.io': {
        target: 'http://localhost:3000',
        ws: true
      }
    }
  }
})
```

## Cấu Trúc Code Frontend

```
packages/ui/src/
├── api/                    # API client
├── views/                  # Pages
│   ├── canvas/            # Flow editor ⭐
│   ├── chatflows/         # Chatflow management
│   └── ...
├── ui-component/          # Reusable components
├── store/                 # Redux store
├── routes/                # React Router
├── themes/                # MUI themes
└── App.jsx                # Root component
```

## Các Trang Chính

| Route | Component | Mô tả |
|-------|-----------|-------|
| `/` | Dashboard | Trang chủ |
| `/chatflows` | Chatflows | Danh sách chatflows |
| `/canvas/:id` | Canvas | Flow editor |
| `/agentflows` | Agentflows | Agent flows |
| `/credentials` | Credentials | Quản lý API keys |
| `/tools` | Tools | Custom tools |
| `/assistants` | Assistants | AI assistants |
| `/document-stores` | DocStore | Document management |
| `/apikey` | APIKey | API key management |

## Flow Editor (Canvas)

### Vị trí code
```
packages/ui/src/views/canvas/
├── index.jsx              # Main canvas component
├── CanvasHeader.jsx       # Header với save/deploy buttons
├── CanvasNode.jsx         # Custom node component
└── AddNodes.jsx           # Node picker sidebar
```

### Cách hoạt động
1. User kéo node từ sidebar vào canvas
2. ReactFlow render nodes và edges
3. User connect nodes bằng cách kéo từ output → input
4. Save button gửi flow JSON lên backend
5. Deploy button activate chatflow

### ReactFlow Concepts
- **Nodes**: Các khối xử lý (ChatModel, Memory, Tool...)
- **Edges**: Connections giữa nodes
- **Handles**: Input/Output ports trên nodes

## State Management

### Redux Store Structure
```javascript
{
  canvas: {
    nodes: [],           // ReactFlow nodes
    edges: [],           // ReactFlow edges
    isDirty: false       // Unsaved changes
  },
  dialog: {
    open: false,
    type: null
  },
  // ...
}
```

### Contexts
```
src/store/context/
├── ReactFlowContext.jsx   # ReactFlow instance
└── ...
```

## API Client

### Cấu trúc
```
src/api/
├── chatflows.js           # Chatflow CRUD
├── predictions.js         # Run predictions
├── credentials.js         # Credentials
├── nodes.js               # Get available nodes
└── ...
```

### Ví dụ sử dụng
```javascript
import chatflowsApi from '@/api/chatflows'

// Get all chatflows
const chatflows = await chatflowsApi.getAllChatflows()

// Create chatflow
const newFlow = await chatflowsApi.createNewChatflow({
  name: 'My Flow',
  flowData: JSON.stringify(flowData)
})

// Update chatflow
await chatflowsApi.updateChatflow(id, { name: 'Updated Name' })
```

## UI Components

### Reusable Components
```
src/ui-component/
├── button/
│   └── AnimateButton.jsx
├── cards/
│   ├── MainCard.jsx
│   └── SubCard.jsx
├── dialog/
│   ├── ConfirmDialog.jsx
│   └── ...
├── editor/
│   ├── CodeEditor.jsx     # Monaco/CodeMirror
│   └── JSONEditor.jsx
└── extended/
    ├── Chip.jsx
    └── ...
```

### Sử dụng
```jsx
import MainCard from '@/ui-component/cards/MainCard'
import { StyledButton } from '@/ui-component/button/StyledButton'

function MyComponent() {
  return (
    <MainCard title="My Card">
      <StyledButton variant="contained">
        Click me
      </StyledButton>
    </MainCard>
  )
}
```

## Theming

### Theme Configuration
```
src/themes/
├── index.js               # Theme provider
├── palette.js             # Color palette
├── typography.js          # Font settings
└── compStyleOverride.js   # Component overrides
```

### Sử dụng Theme
```jsx
import { useTheme } from '@mui/material/styles'

function MyComponent() {
  const theme = useTheme()

  return (
    <Box sx={{
      color: theme.palette.primary.main,
      bgcolor: theme.palette.background.paper
    }}>
      Content
    </Box>
  )
}
```

## Debug Frontend

### 1. React DevTools
- Cài extension React DevTools cho Chrome/Firefox
- Inspect component tree và state

### 2. Redux DevTools
- Cài extension Redux DevTools
- Xem state changes và actions

### 3. Network Tab
- Mở DevTools → Network
- Filter by "api" để xem API calls

### 4. Console Logs
```javascript
// Thêm logs trong code
console.log('Flow data:', flowData)
console.log('Nodes:', nodes)
```

## Xử Lý Lỗi Thường Gặp

### Lỗi: CORS error
```
Access to fetch at 'http://localhost:3000/api/...' has been blocked by CORS
```
**Giải pháp:** Đảm bảo backend đang chạy và Vite proxy đúng config.

### Lỗi: 404 API not found
**Giải pháp:**
- Kiểm tra backend đang chạy
- Kiểm tra port đúng (3000)

### Lỗi: Module not found
```bash
# Rebuild
cd packages/ui
pnpm clean
pnpm install
```

### Lỗi: White screen
- Mở DevTools Console xem error
- Thường do JavaScript error trong component

## Hot Reload

Vite hỗ trợ Hot Module Replacement (HMR):
- Thay đổi code → tự động refresh
- State được giữ nguyên (trong hầu hết trường hợp)
- Nếu HMR fail → manual refresh (F5)

## Build Production

```bash
cd packages/ui

# Build
pnpm build

# Output structure
build/
├── index.html
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── ...
└── ...
```

### Serve Production Build
```bash
# Sử dụng serve package
npx serve -s build -l 8080

# Hoặc copy vào backend static folder
# Backend sẽ serve UI từ /
```

## Tiếp Theo

Đọc [07-BIEN-MOI-TRUONG.md](./07-BIEN-MOI-TRUONG.md) để hiểu chi tiết các biến môi trường.
