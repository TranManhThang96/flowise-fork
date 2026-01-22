# 04-FRONTEND-SETUP.md - Hướng Dẫn Chi Tiết Chạy Frontend

## Mục lục

- [Tổng quan Frontend](#tổng-quan-frontend)
- [Cấu trúc Frontend](#cấu-trúc-frontend)
- [Các cách chạy Frontend](#các-cách-chạy-frontend)
- [Development Mode](#development-mode)
- [Production Mode](#production-mode)
- [Cấu hình Vite](#cấu-hình-vite)
- [Cấu hình Proxy](#cấu-hình-proxy)
- [Debugging Frontend](#debugging-frontend)
- [React Component Structure](#react-component-structure)
- [Redux Store](#redux-store)
- [Vấn đề thường gặp](#vấn-đề-thường-gặp)
- [Tài liệu liên quan](#tài-liệu-liên-quan)

---

## Tổng quan Frontend

Frontend của Flowise là một **React application** xây dựng với:

- **React 18** - UI framework
- **Material-UI (MUI)** - Component library
- **Redux Toolkit** - State management
- **React Flow** - Flow chart/canvas builder
- **Vite** - Build tool
- **React Router** - Routing

### Frontend responsibilities

```
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND RESPONSIBILITIES                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  🎨 VISUAL BUILDER                                              │
│     • Drag & drop nodes trên canvas                             │
│     • Connect nodes với edges                                   │
│     • Node configuration panel                                  │
│     • Zoom, pan, và selection                                   │
│                                                                 │
│  💬 CHAT INTERFACE                                              │
│     • Chat message display                                      │
│     • Input field                                               │
│     • Streaming responses                                       │
│     • File attachments                                          │
│                                                                 │
│  📊 DASHBOARDS                                                  │
│     • Chatflow management                                       │
│     • Analytics & metrics                                       │
│     • User settings                                             │
│     • Credentials management                                    │
│                                                                 │
│  🔐 AUTHENTICATION                                              │
│     • Login/Register                                            │
│     • Session management                                        │
│     • Role-based access                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Cấu trúc Frontend

### Thư mục chính

```
packages/ui/
├── public/                         # Static assets
│   ├── favicon.ico
│   ├── manifest.json
│   └── robots.txt
│
├── src/                           # Source code
│   ├── api/                       # API client functions
│   │   ├── nodes.js              # Node API calls
│   │   ├── chatmessage.js        # Chat API calls
│   │   ├── credentials.js        # Credential API calls
│   │   ├── tools.js              # Tool API calls
│   │   ├── assistants.js         # Assistant API calls
│   │   ├── apikey.js             # API key API calls
│   │   └── client.js             # Axios instance
│   │
│   ├── ui-component/              # Reusable UI components
│   │   ├── input/                # Input components
│   │   │   ├── Input.jsx
│   │   │   ├── RichInput.jsx
│   │   │   └── SuggestionList.jsx
│   │   ├── slider/               # Slider components
│   │   │   └── InputSlider.jsx
│   │   ├── table/                # Table components
│   │   │   ├── Table.jsx
│   │   │   ├── FlowListTable.jsx
│   │   │   └── ...
│   │   ├── markdown/             # Markdown components
│   │   │   ├── CodeBlock.jsx
│   │   │   └── MemoizedReactMarkdown.jsx
│   │   ├── safe/                 # Safe HTML
│   │   │   └── SafeHTML.jsx
│   │   └── ...
│   │
│   ├── views/                     # Page components
│   │   ├── chatbot/              # Chat interface
│   │   │   ├── ChatInterface.jsx
│   │   │   ├── ChatMessage.jsx
│   │   │   └── ...
│   │   ├── canvas/               # Flow builder
│   │   │   ├── Canvas.jsx
│   │   │   ├── NodeSelector.jsx
│   │   │   ├── NodeInputs.jsx
│   │   │   ├── CanvasNode.jsx
│   │   │   ├── CanvasEdge.jsx
│   │   │   └── ...
│   │   ├── settings/             # Settings pages
│   │   │   ├── index.jsx
│   │   │   ├── AccountSettings.jsx
│   │   │   ├── ApiKeySettings.jsx
│   │   │   └── ...
│   │   ├── agent/                # Agent builder
│   │   ├── marketplace/          # Marketplace
│   │   ├── evaluation/           # Evaluation pages
│   │   └── ...
│   │
│   ├── layout/                    # Layout components
│   │   └── MainLayout/           # Main layout wrapper
│   │       ├── index.jsx
│   │       ├── Sidebar/
│   │       │   ├── index.jsx
│   │       │   ├── MenuList/
│   │       │   └── ...
│   │       ├── HeaderBar/
│   │       └── Footer/
│   │
│   ├── store/                     # Redux store
│   │   ├── reducers/             # Redux reducers
│   │   │   ├── canvasReducer.js
│   │   │   ├── authSlice.js
│   │   │   ├── notifierReducer.js
│   │   │   ├── customizationReducer.js
│   │   │   └── dialogReducer.js
│   │   ├── context/              # React contexts
│   │   │   ├── ReactFlowContext.jsx
│   │   │   ├── ErrorContext.jsx
│   │   │   ├── ConfigContext.jsx
│   │   │   └── ConfirmContext.jsx
│   │   ├── index.jsx             # Store configuration
│   │   ├── reducer.jsx           # Root reducer
│   │   └── constant.js           # Constants
│   │
│   ├── routes/                    # Route definitions
│   │   ├── index.jsx             # Route config
│   │   ├── MainRoutes.jsx        # Main routes
│   │   ├── CanvasRoutes.jsx      # Canvas routes
│   │   ├── ChatbotRoutes.jsx     # Chatbot routes
│   │   ├── ExecutionRoutes.jsx   # Execution routes
│   │   ├── AuthRoutes.jsx        # Auth routes
│   │   ├── RequireAuth.jsx       # Auth wrapper
│   │   └── DefaultRedirect.jsx   # Default redirect
│   │
│   ├── hooks/                     # Custom React hooks
│   │   ├── useAuth.jsx           # Authentication hook
│   │   ├── useConfirm.jsx        # Confirmation dialog hook
│   │   ├── useSearchShortcut.jsx # Search shortcut hook
│   │   ├── useScriptRef.jsx      # Script ref hook
│   │   └── useApi.jsx            # API hook
│   │
│   ├── utils/                     # Utility functions
│   │   ├── validation.js         # Validation functions
│   │   ├── customMention.js      # Custom mention
│   │   ├── useNotifier.js        # Notifier utility
│   │   ├── usePrompt.js          # Prompt utility
│   │   ├── authUtils.js          # Auth utilities
│   │   ├── genericHelper.js      # Generic helpers
│   │   ├── exportImport.js       # Export/Import utilities
│   │   └── errorHandler.js       # Error handler
│   │
│   ├── themes/                    # Material-UI themes
│   │   ├── index.js              # Theme configuration
│   │   ├── palette.js            # Color palette
│   │   ├── typography.js         # Typography
│   │   └── compStyleOverride.js  # Component style overrides
│   │
│   ├── menu-items/                # Sidebar menu items
│   │   ├── dashboard.js          # Dashboard menu
│   │   ├── settings.js           # Settings menu
│   │   ├── agentsettings.js      # Agent settings menu
│   │   ├── customassistant.js    # Custom assistant menu
│   │   └── index.js
│   │
│   ├── assets/                    # Static assets (images, icons)
│   ├── App.jsx                    # Root component
│   ├── index.jsx                  # Entry point
│   ├── ErrorBoundary.jsx          # Error boundary
│   ├── config.js                  # App configuration
│   └── serviceWorker.js           # Service worker (PWA)
│
├── .env                           # Environment config
├── .env.example                   # Environment example
├── package.json
├── vite.config.js                 # Vite configuration
├── tsconfig.json                  # TypeScript config
└── jest.config.js                 # Jest config
```

---

## Các cách chạy Frontend

| Mode            | Command                      | Mục đích                 |
| --------------- | ---------------------------- | ------------------------ |
| **Development** | `pnpm dev`                   | Dev với hot reload       |
| **Production**  | `pnpm build && pnpm preview` | Production build         |
| **Preview**     | `pnpm preview`               | Preview production build |

---

## Development Mode

### Chạy Development Mode

```bash
# Từ thư mục gốc
cd ~/projects/Flowise

# Chỉ chạy frontend
cd packages/ui
pnpm dev

# Hoặc chạy tất cả packages (backend + frontend)
cd ../..
pnpm dev
```

### Đặc điểm của Development Mode

```
┌─────────────────────────────────────────────────────────────┐
│                  DEVELOPMENT MODE                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Hot Module Replacement (HMR)                            │
│     → UI tự reload khi code thay đổi                       │
│     → Giữ nguyên state khi reload                          │
│                                                             │
│  ✅ Fast Refresh                                             │
│     → React components tự reload khi save                  │
│     → Không mất state                                      │
│                                                             │
│  ✅ Source Maps                                              │
│     → Debug dễ dàng trong DevTools                         │
│     → Hiển thị original source file                        │
│                                                             │
│  ✅ Fast Startup                                             │
│     → ~2-3 seconds để start                                │
│     → Incremental compilation                               │
│                                                             │
│  ✅ Verbose Error Messages                                   │
│     → Error boundaries hiển thị chi tiết                   │
│     → Stack traces rõ ràng                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Khi thành công, bạn sẽ thấy:

```
  VITE v5.x.x  ready in 200 ms

  ➜  Local:   http://localhost:8080/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### Truy cập Frontend

Mở trình duyệt và truy cập:

```
http://localhost:8080
```

**Bạn sẽ thấy:**

- Login page (nếu chưa đăng nhập)
- Dashboard (nếu đã đăng nhập)

### Vite Dev Server Options

```bash
# Custom port
pnpm dev --port 8081

# Custom host
pnpm dev --host 0.0.0.0

# Disable host check
pnpm dev --host --port 8080

# All options
pnpm dev --host 0.0.0.0 --port 8080
```

---

## Production Mode

### Build Production

```bash
# Build UI
cd ~/projects/Flowise
pnpm --filter ui build

# Hoặc build tất cả
pnpm build
```

### Build Options

```bash
# Custom output directory
pnpm build --outDir dist

# Custom base path
pnpm build --base /flowise/

# Analyze bundle
pnpm build --analyze
```

### Preview Production Build

```bash
# Preview với pnpm preview
cd packages/ui
pnpm preview

# Custom port
pnpm preview --port 4173

# Custom host
pnpm preview --host 0.0.0.0 --port 4173
```

### Đặc điểm của Production Mode

```
┌─────────────────────────────────────────────────────────────┐
│                  PRODUCTION MODE                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ✅ Optimized Bundle                                        │
│     → Minification                                          │
│     → Tree shaking                                          │
│     → Code splitting                                        │
│                                                             │
│  ✅ Performance                                             │
│     → Faster load time                                      │
│     → Smaller bundle size                                   │
│     → Gzip compression                                      │
│                                                             │
│  ⚠️  Không có HMR                                           │
│  ⚠️  Cần rebuild khi có thay đổi                           │
│  ⚠️  Harder to debug (nhưng có source maps)                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Deploy Production Build

**Chạy với nginx:**

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/Flowise/packages/ui/build;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

**Chạy với serve:**

```bash
# Cài đặt serve
npm install -g serve

# Chạy
serve -s build -l 4173
```

---

## Cấu hình Vite

### vite.config.js

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'
import dns from 'dns'

// Fix localhost cho Windows
dns.setDefaultResultOrder('verbatim')

export default defineConfig({
    plugins: [react()],

    // Base public path
    base: '/',

    // Build configuration
    build: {
        outDir: 'build',
        assetsDir: 'assets',
        sourcemap: true,
        minify: 'terser',
        terserOptions: {
            compress: {
                drop_console: true,
                drop_debugger: true
            }
        },
        rollupOptions: {
            output: {
                manualChunks: {
                    vendor: ['react', 'react-dom'],
                    mui: ['@mui/material', '@mui/icons-material'],
                    flow: ['reactflow']
                }
            }
        }
    },

    // Dev server configuration
    server: {
        port: 8080,
        host: 'localhost',
        proxy: {
            '/api': {
                target: 'http://localhost:3000',
                changeOrigin: true
            }
        }
    },

    // Resolve aliases
    resolve: {
        alias: {
            '@': path.resolve(__dirname, './src')
        }
    },

    // CSS configuration
    css: {
        preprocessorOptions: {
            scss: {
                additionalData: ''
            }
        }
    },

    // Optimization
    optimizeDeps: {
        include: ['react', 'react-dom', '@mui/material'],
        exclude: []
    }
})
```

### Environment Variables

**Tạo `.env` file:**

```bash
cd packages/ui
touch .env
```

**Cấu hình:**

```env
# Port cho dev server
VITE_PORT=8080

# Backend API URL
VITE_API_BASE_URL=http://localhost:3000

# Disable telemetry
# VITE_DISABLE_TELEMETRY=true

# Feature flags
# VITE_SHOW_COMMUNITY_NODES=true
```

**Sử dụng trong code:**

```javascript
// Import environment variable
const apiUrl = import.meta.env.VITE_API_BASE_URL
const port = import.meta.env.VITE_PORT

// Check if feature is enabled
if (import.meta.env.VITE_FEATURE_FLAG) {
    // do something
}
```

---

## Cấu hình Proxy

### Mục đích

Proxy configuration cho phép Frontend gọi API đến Backend mà không gặp CORS issues trong development.

### Cấu hình trong vite.config.js

```javascript
export default defineConfig({
    server: {
        proxy: {
            '/api': {
                target: 'http://localhost:3000',
                changeOrigin: true,
                secure: false
            },
            '/socket.io': {
                target: 'http://localhost:3000',
                ws: true
            }
        }
    }
})
```

### API Calls với Axios

**Axios client configuration (`src/api/client.js`):**

```javascript
import axios from 'axios'

const client = axios.create({
    baseURL: import.meta.env.VITE_API_BASE_URL || 'http://localhost:3000',
    headers: {
        'Content-Type': 'application/json'
    }
})

// Request interceptor
client.interceptors.request.use(
    (config) => {
        const token = localStorage.getItem('token')
        if (token) {
            config.headers.Authorization = `Bearer ${token}`
        }
        return config
    },
    (error) => {
        return Promise.reject(error)
    }
)

// Response interceptor
client.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response?.status === 401) {
            // Handle unauthorized
            localStorage.removeItem('token')
            window.location.href = '/login'
        }
        return Promise.reject(error)
    }
)

export default client
```

**Example API call:**

```javascript
// src/api/nodes.js
import client from './client'

export const getNodes = async () => {
    const response = await client.get('/api/v1/nodes')
    return response.data
}

export const getNodeConfig = async (nodeName) => {
    const response = await client.get(`/api/v1/nodes/${nodeName}`)
    return response.data
}

export const loadNodeOptions = async (nodeName, data) => {
    const response = await client.post(`/api/v1/nodes/load`, {
        nodeName,
        ...data
    })
    return response.data
}
```

---

## Debugging Frontend

### Browser DevTools

**Mở DevTools:**

- Windows/Linux: F12 hoặc Ctrl+Shift+I
- Mac: Cmd+Option+I

**Tabs hữu ích:**

```
┌─────────────────────────────────────────────────────────────┐
│                    DEVTOOLS TABS                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  📝 Console                                                 │
│     → View logs và errors                                   │
│     → Execute JavaScript                                    │
│     → Debug runtime issues                                  │
│                                                             │
│  🔍 Network                                                 │
│     → View all network requests                             │
│     → Inspect API responses                                 │
│     → Debug CORS issues                                     │
│                                                             │
│  📊 Performance                                             │
│     → Profile page load time                                │
│     → Identify bottlenecks                                  │
│     → Record user interactions                              │
│                                                             │
│  💾 Application                                             │
│     → View localStorage/sessionStorage                      │
│     → View cookies                                          │
│     → Inspect Service Workers                               │
│                                                             │
│  🎨 Elements                                                │
│     → Inspect DOM elements                                  │
│     → View computed styles                                  │
│     → Debug layout issues                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### React Developer Tools

**Cài đặt extension:**

- [Chrome React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox React DevTools](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

**Sử dụng:**

1. Mở DevTools
2. Tab "Components" hoặc "Profiler"
3. Inspect React component tree
4. View props và state của mỗi component
5. Profile performance

### Redux DevTools

**Cài đặt extension:**

- [Chrome Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
- [Firefox Redux DevTools](https://addons.mozilla.org/en-US/firefox/addon/redux_devtools/)

**Sử dụng:**

1. Mở DevTools
2. Tab "Redux"
3. View entire Redux state tree
4. Inspect dispatched actions
5. Time-travel debugging
6. Dispatch actions manually

### VS Code Debugging

**Tạo `.vscode/launch.json`:**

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
            "sourceMaps": true,
            "sourceMapPathOverrides": {
                "webpack://./src/*": "${webRoot}/*"
            }
        },
        {
            "type": "chrome",
            "request": "attach",
            "name": "Attach to Chrome",
            "url": "http://localhost:8080",
            "webRoot": "${workspaceFolder}/packages/ui/src",
            "sourceMaps": true
        }
    ]
}
```

### Console Logging Best Practices

```javascript
// ✅ Good - Descriptive logging
console.log('[ChatInterface] Sending message:', message)
console.warn('[API] Retry attempt:', attemptNumber)
console.error('[Chatflow] Failed to save:', error)

// ❌ Bad - Unclear logging
console.log('sending') // What is being sent?
console.log(data) // What is data?
```

### Breakpoint Debugging

```javascript
// Set breakpoint in DevTools Sources tab
// hoặc

// Programmatic breakpoint
function processMessage(message) {
    debugger // Execution sẽ dừng ở đây
    // Inspect variables
    return message
}
```

---

## React Component Structure

### Component Pattern

```jsx
// ✅ Good - Functional component với hooks
import { useState, useEffect, useCallback } from 'react'
import PropTypes from 'prop-types'
import { Box, Typography } from '@mui/material'

const MyComponent = ({ title, onClick }) => {
    // State
    const [count, setCount] = useState(0)

    // Effects
    useEffect(() => {
        document.title = title
    }, [title])

    // Callbacks
    const handleClick = useCallback(() => {
        setCount((prev) => prev + 1)
        onClick(count)
    }, [count, onClick])

    // Render
    return (
        <Box onClick={handleClick}>
            <Typography>{title}</Typography>
            <Typography>Count: {count}</Typography>
        </Box>
    )
}

MyComponent.propTypes = {
    title: PropTypes.string.isRequired,
    onClick: PropTypes.func
}

MyComponent.defaultProps = {
    onClick: () => {}
}

export default MyComponent
```

### Component Folder Structure

```
components/
└── MyComponent/
    ├── index.jsx           # Main component + exports
    ├── MyComponent.jsx     # Component logic
    ├── MyComponent.styles.jsx  # Styles (nếu cần)
    ├── MyComponent.test.jsx    # Tests
    └── MyComponent.stories.jsx # Storybook stories
```

### Custom Hooks

```javascript
// hooks/useAuth.js
import { useSelector, useDispatch } from 'react-redux'
import { login, logout } from '../store/reducers/authSlice'

export const useAuth = () => {
    const dispatch = useDispatch()
    const { user, isAuthenticated, loading, error } = useSelector((state) => state.auth)

    const loginUser = async (credentials) => {
        dispatch(login(credentials))
    }

    const logoutUser = () => {
        dispatch(logout())
    }

    return {
        user,
        isAuthenticated,
        loading,
        error,
        loginUser,
        logoutUser
    }
}
```

---

## Redux Store

### Store Configuration

```javascript
// store/index.jsx
import { configureStore } from '@reduxjs/toolkit'
import rootReducer from './reducer'

export const store = configureStore({
    reducer: rootReducer,
    middleware: (getDefaultMiddleware) =>
        getDefaultMiddleware({
            serializableCheck: {
                // Ignore these paths in the state
                ignoredActions: ['persist/PERSIST']
            }
        }),
    devTools: process.env.NODE_ENV !== 'production'
})
```

### Reducers

```javascript
// store/reducers/canvasReducer.js
import { createSlice } from '@reduxjs/toolkit'

const initialState = {
    nodes: [],
    edges: [],
    viewport: { x: 0, y: 0, zoom: 1 },
    selectedNode: null,
    chatflow: null,
    isDirty: false
}

const canvasSlice = createSlice({
    name: 'canvas',
    initialState,
    reducers: {
        setNodes: (state, action) => {
            state.nodes = action.payload
        },
        addNode: (state, action) => {
            state.nodes.push(action.payload)
            state.isDirty = true
        },
        updateNode: (state, action) => {
            const index = state.nodes.findIndex((n) => n.id === action.payload.id)
            if (index !== -1) {
                state.nodes[index] = action.payload
            }
            state.isDirty = true
        },
        deleteNode: (state, action) => {
            state.nodes = state.nodes.filter((n) => n.id !== action.payload)
            state.isDirty = true
        },
        setEdges: (state, action) => {
            state.edges = action.payload
        },
        addEdge: (state, action) => {
            state.edges.push(action.payload)
            state.isDirty = true
        },
        setSelectedNode: (state, action) => {
            state.selectedNode = action.payload
        },
        setViewport: (state, action) => {
            state.viewport = action.payload
        },
        setChatflow: (state, action) => {
            state.chatflow = action.payload
        },
        setDirty: (state, action) => {
            state.isDirty = action.payload
        },
        resetCanvas: () => initialState
    }
})

export const {
    setNodes,
    addNode,
    updateNode,
    deleteNode,
    setEdges,
    addEdge,
    setSelectedNode,
    setViewport,
    setChatflow,
    setDirty,
    resetCanvas
} = canvasSlice.actions

export default canvasSlice.reducer
```

### Using Redux in Components

```javascript
import { useSelector, useDispatch } from 'react-redux'
import { setNodes, addNode } from '../../store/reducers/canvasReducer'

const Canvas = () => {
    const dispatch = useDispatch()
    const { nodes, edges, selectedNode } = useSelector((state) => state.canvas)

    const handleAddNode = (node) => {
        dispatch(addNode(node))
    }

    return (
        <div>
            <ReactFlow nodes={nodes} edges={edges} />
        </div>
    )
}
```

---

## Vấn đề thường gặp

### Issue 1: Cannot connect to Backend API

**Lỗi:**

```
Network Error: Failed to fetch
```

**Giải pháp:**

```bash
# 1. Kiểm tra backend đang chạy
curl http://localhost:3000/api/v1/ping

# 2. Kiểm tra VITE_API_BASE_URL
cat packages/ui/.env

# 3. Kiểm tra CORS trong backend .env
cat packages/server/.env | grep CORS

# 4. Restart frontend
```

### Issue 2: HMR not working

**Lỗi:** Code thay đổi nhưng UI không reload

**Giải pháp:**

```bash
# Xóa Vite cache
rm -rf node_modules/.vite

# Restart dev server (Ctrl+C)
pnpm dev
```

### Issue 3: White screen / Blank page

**Lỗi:** Mở http://localhost:8080 nhưng chỉ thấy màn hình trắng

**Giải pháp:**

```bash
# 1. Check console errors (F12 > Console)
# 2. Check React DevTools errors
# 3. Clear browser cache
# 4. Hard reload (Ctrl+Shift+R hoặc Cmd+Shift+R)
# 5. Reinstall dependencies
rm -rf node_modules
pnpm install
pnpm dev
```

### Issue 4: Redux state not updating

**Lỗi:** Component không re-render khi state thay đổi

**Giải pháp:**

```javascript
// 1. Kiểm tra selector
const { nodes } = useSelector((state) => ({
    nodes: state.canvas.nodes
}))

// 2. Thay vì object, dùng function
const nodes = useSelector((state) => state.canvas.nodes)

// 3. Kiểm tra immer (Redux Toolkit đã include)
```

### Issue 5: Build errors

**Lỗi:**

```
Build failed with errors
```

**Giải pháp:**

```bash
# Check TypeScript errors
cd packages/ui
npx tsc --noEmit

# Run linter
pnpm lint

# Fix linting issues
pnpm lint-fix
```

### Issue 6: TypeScript errors

**Lỗi:**

```
TypeScript error: Property 'xxx' does not exist
```

**Giải pháp:**

```bash
# Check tsconfig.json
cat packages/ui/tsconfig.json

# Verify include paths
# "include": ["src"]

# Restart TypeScript server trong VS Code
# Ctrl+Shift+P > TypeScript: Restart TS server
```

### Issue 7: Memory issues

**Lỗi:** Dev server sử dụng quá nhiều RAM

**Giải pháp:**

```bash
# Giảm số processes
# Dùng single process thay vì parallel

# Tăng Node heap size
export NODE_OPTIONS="--max-old-space-size=2048"
pnpm dev
```

---

## Tài liệu liên quan

### Tài liệu trong ai-docs2s

| File                                         | Mô tả              |
| -------------------------------------------- | ------------------ |
| [01-OVERVIEW.md](./01-OVERVIEW.md)           | Tổng quan dự án    |
| [02-INSTALLATION.md](./02-INSTALLATION.md)   | Cài đặt môi trường |
| [03-BACKEND-SETUP.md](./03-BACKEND-SETUP.md) | Chạy Backend       |
| [05-ARCHITECTURE.md](./05-ARCHITECTURE.md)   | Kiến trúc chi tiết |
| [07-DEBUGGING.md](./07-DEBUGGING.md)         | Debugging guide    |

### Tài liệu bên ngoài

- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vitejs.dev/)
- [Material-UI Documentation](https://mui.com/)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [React Flow Documentation](https://reactflow.dev/)

---

## ✅ Checklist Frontend

- [ ] Frontend chạy thành công (`pnpm dev`)
- [ ] Truy cập được http://localhost:8080
- [ ] Backend API accessible (`curl http://localhost:3000/api/v1/ping`)
- [ ] Login/Register hoạt động
- [ ] Canvas hiển thị đúng
- [ ] Kéo thả nodes hoạt động
- [ ] Save/Load chatflow hoạt động
- [ ] Redux DevTools hiển thị state

---

## 🔜 Bước tiếp theo

Tiếp tục với tài liệu tiếp theo:

**[05-ARCHITECTURE.md](./05-ARCHITECTURE.md)** → Kiến trúc chi tiết của hệ thống

---

**Cập nhật lần cuối:** 2025-01-22
**Phiên bản:** 2.0
