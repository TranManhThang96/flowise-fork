# 06 - Hướng dẫn chạy Frontend (UI)

## Tổng quan

Frontend của Flowise là một React application sử dụng Vite làm build tool, Material-UI cho UI components, và ReactFlow cho visual flow editor.

**Location**: `packages/ui/`

## Các lệnh chạy Frontend

### Development Mode (Khuyến nghị)

```bash
# Từ thư mục root - chạy cả frontend và backend
pnpm dev
```

**Đặc điểm**:
- Hot Module Replacement (HMR)
- Vite dev server với proxy tới backend
- Source maps enabled
- Fast refresh

### Chỉ chạy Frontend

```bash
cd packages/ui
pnpm dev
```

**Lưu ý**: Cần có backend đang chạy ở `http://localhost:3000`

### Production Build

```bash
# Build frontend
pnpm build

# Files được output tới packages/ui/dist/
# Và được serve bởi Express server
```

## Cấu hình Environment Variables

### File: `packages/ui/.env`

```bash
# ============================================
# DEVELOPMENT SERVER
# ============================================

# Port cho Vite dev server
VITE_PORT=8080

# ============================================
# API CONFIGURATION (Optional)
# ============================================

# Override API base URL (mặc định proxy tới localhost:3000)
# VITE_API_BASE_URL=http://localhost:3000

# UI base URL
# VITE_UI_BASE_URL=http://localhost:8080

# ============================================
# FEATURE FLAGS (Optional)
# ============================================

# Enable/disable features
# VITE_SHOW_AGENTFLOWS=true
```

## Cấu trúc thư mục Frontend

```
packages/ui/
├── src/
│   ├── api/                   # API client functions
│   │   ├── chatflows.js      # Chatflow API calls
│   │   ├── predictions.js    # Prediction API calls
│   │   └── ...
│   │
│   ├── assets/                # Static assets
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── hooks/                 # Custom React hooks
│   │   ├── useApi.js
│   │   └── ...
│   │
│   ├── layout/                # Layout components
│   │   ├── MainLayout/
│   │   └── MinimalLayout/
│   │
│   ├── menu-items/            # Navigation menu config
│   │   └── index.js
│   │
│   ├── routes/                # React Router config
│   │   ├── index.jsx
│   │   └── MainRoutes.jsx
│   │
│   ├── store/                 # Redux store
│   │   ├── index.js          # Store configuration
│   │   ├── reducer.js        # Root reducer
│   │   └── slices/           # Redux slices
│   │       ├── canvas.js
│   │       └── ...
│   │
│   ├── themes/                # MUI theme
│   │   ├── index.js
│   │   ├── palette.js
│   │   └── typography.js
│   │
│   ├── ui-component/          # Reusable components
│   │   ├── button/
│   │   ├── cards/
│   │   ├── dialog/
│   │   └── ...
│   │
│   ├── utils/                 # Utility functions
│   │   ├── genericHelper.js
│   │   └── ...
│   │
│   ├── views/                 # Page components
│   │   ├── canvas/           # Flow builder
│   │   │   ├── index.jsx
│   │   │   ├── CanvasNode.jsx
│   │   │   └── ...
│   │   ├── chatflows/        # Chatflow list
│   │   ├── agentflows/       # Agent flows
│   │   ├── marketplaces/     # Templates
│   │   ├── tools/            # Tools management
│   │   ├── assistants/       # Assistants
│   │   ├── credentials/      # Credentials
│   │   └── ...
│   │
│   ├── App.jsx                # Root App component
│   └── index.jsx              # Entry point
│
├── public/                    # Public static files
├── index.html                 # HTML template
├── vite.config.js             # Vite configuration
├── .env                       # Environment config
└── package.json
```

## Entry Point chi tiết

### `src/index.jsx`

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { Provider } from 'react-redux'
import { BrowserRouter } from 'react-router-dom'
import App from './App'
import store from './store'

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </Provider>
)
```

### `src/App.jsx`

```jsx
import { ThemeProvider } from '@mui/material/styles'
import themes from './themes'
import Routes from './routes'

function App() {
  return (
    <ThemeProvider theme={themes()}>
      <Routes />
    </ThemeProvider>
  )
}
```

## Các trang chính

| Route | Component | Mô tả |
|-------|-----------|-------|
| `/` | Dashboard | Trang chủ |
| `/chatflows` | Chatflows | Danh sách chatflows |
| `/canvas/:id` | Canvas | Flow builder |
| `/agentflows` | AgentFlows | Agent flows |
| `/marketplaces` | Marketplaces | Templates |
| `/tools` | Tools | Custom tools |
| `/assistants` | Assistants | AI assistants |
| `/credentials` | Credentials | API credentials |
| `/apikey` | APIKey | API key management |
| `/document-stores` | DocumentStores | Document storage |

## ReactFlow Canvas

### Cấu trúc Canvas

```
Canvas (views/canvas/)
├── index.jsx              # Main canvas component
├── CanvasNode.jsx         # Custom node component
├── CanvasHeader.jsx       # Header với actions
├── AddNodes.jsx           # Node picker sidebar
└── NodeInputHandler.jsx   # Input handling
```

### Node Types

```jsx
// Các loại node trong ReactFlow
const nodeTypes = {
  customNode: CanvasNode,  // Custom node component
}

// Sử dụng trong ReactFlow
<ReactFlow
  nodes={nodes}
  edges={edges}
  nodeTypes={nodeTypes}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
  onConnect={onConnect}
/>
```

## Redux Store

### Store Structure

```javascript
// store/reducer.js
const reducer = combineReducers({
  canvas: canvasReducer,      // Canvas state
  dialog: dialogReducer,      // Dialog state
  notifier: notifierReducer,  // Notifications
  // ...
})
```

### Canvas Slice

```javascript
// store/slices/canvas.js
const canvasSlice = createSlice({
  name: 'canvas',
  initialState: {
    nodes: [],
    edges: [],
    isDirty: false,
  },
  reducers: {
    setNodes: (state, action) => { ... },
    setEdges: (state, action) => { ... },
    // ...
  }
})
```

## API Calls

### Sử dụng API client

```javascript
// api/chatflows.js
import client from './client'

export const getAllChatflows = () => client.get('/chatflows')
export const getChatflowById = (id) => client.get(`/chatflows/${id}`)
export const createChatflow = (data) => client.post('/chatflows', data)
export const updateChatflow = (id, data) => client.put(`/chatflows/${id}`, data)
export const deleteChatflow = (id) => client.delete(`/chatflows/${id}`)
```

### Sử dụng trong component

```jsx
import { getAllChatflows } from '@/api/chatflows'

function ChatflowList() {
  const [chatflows, setChatflows] = useState([])

  useEffect(() => {
    const fetchData = async () => {
      const response = await getAllChatflows()
      setChatflows(response.data)
    }
    fetchData()
  }, [])

  return (...)
}
```

## Theming

### Customize theme

```javascript
// themes/index.js
import { createTheme } from '@mui/material/styles'
import palette from './palette'
import typography from './typography'

export default function themes(customization) {
  return createTheme({
    palette: palette(customization),
    typography: typography(),
    // ...
  })
}
```

## Debug Frontend

### React DevTools

1. Cài đặt extension: [React Developer Tools](https://chrome.google.com/webstore/detail/react-developer-tools)
2. Mở DevTools > Components tab
3. Inspect component tree và state

### Redux DevTools

1. Cài đặt extension: [Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools)
2. Mở DevTools > Redux tab
3. Xem actions và state changes

### Vite Debug

```javascript
// Trong code
console.log('Debug:', data)

// Hoặc sử dụng debugger
debugger
```

### Network Tab

1. Mở DevTools > Network tab
2. Filter by XHR/Fetch
3. Xem API requests/responses

## Xử lý lỗi thường gặp

### Lỗi: CORS error

```bash
# Đảm bảo backend đang chạy
# Kiểm tra CORS_ORIGINS trong server .env
CORS_ORIGINS=http://localhost:8080
```

### Lỗi: API connection refused

```bash
# Kiểm tra backend đang chạy
curl http://localhost:3000/api/v1/ping

# Kiểm tra proxy config trong vite.config.js
```

### Lỗi: Module not found

```bash
# Clear cache và reinstall
rm -rf node_modules/.vite
pnpm install
pnpm dev
```

### Lỗi: Hot reload không hoạt động

```bash
# Restart dev server
# Ctrl+C để stop
pnpm dev

# Hoặc clear Vite cache
rm -rf node_modules/.vite
```

## Build Production

```bash
# Build
cd packages/ui
pnpm build

# Output
# packages/ui/dist/
# ├── index.html
# ├── assets/
# │   ├── index-[hash].js
# │   └── index-[hash].css
# └── ...
```

## Tiếp theo

Đọc [07-database.md](./07-database.md) để hiểu cấu trúc database.
